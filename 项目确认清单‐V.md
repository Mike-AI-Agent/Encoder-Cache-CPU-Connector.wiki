# EC CPU Connector 多模态缓存 —— 讨论文档（第一次）

## 1. 背景

- 场景：多模态（图像/图文）LLM 推理
- 组件：EC（Encoder Cache）连接器
- 现状：已有两级，**SSD 层缺失**，且现有策略只覆盖 NPU ↔ DRAM。具体到实现：
  - **NPU HBM**：vLLM 的 `encoder_cache`，由 `EncoderCacheManager`（`vllm/v1/core/encoder_cache_manager.py:19`）管理分配与释放；昇腾侧策略为 `ScoreEncoderCacheManager`（`vllm_ascend/ec_manager/score_ec_manager.py:83`），负责 CPU→NPU 晋升、NPU 满时按低分淘汰
  - **主机 DRAM**：`ECSharedRegion`（`vllm/distributed/ec_transfer/ec_connector/cpu/ec_shared_region.py:68`）在 `/dev/shm/vllm_ec_{engine_id}.mmap` 上的 pinned mmap；调度侧为 `ECCPUScheduler`（`cpu/scheduler/__init__.py:50`）+ `EmbeddingCache`（`cpu/scheduler/embedding_cache.py:48`，FIFO 淘汰）；Worker 侧为 `ECCPUWorker`（`cpu/worker/__init__.py:92`），批量 D2H/H2D
  - **昇腾实现**：`AscendECCPUConnector`（`vllm-ascend/vllm_ascend/distributed/ec_transfer/ec_connector/cpu/connector.py:14`）继承上游 `ECCPUConnector`（`vllm/.../ec_connector/cpu/connector.py:34`）；`AscendECCPUWorker`（`.../cpu/worker.py:46`）通过 `register_pinned_host_mmap` 完成 pinned 注册
  - **SSD**：无实现。DRAM 模块内没有任何磁盘路径；且 `ECSharedRegion.cleanup` 在退出时 `unlink` 文件（`ec_shared_region.py:163-174`），重启后缓存必然全空
  - 说明：`AscendECMooncakeConnector`、`ECMemcacheConnector` 属远端/共享存储路径，不是本地 SSD 分层

## 2. 目标

> 在多模态推理中，以**图像（encoder 输出）**为缓存单元，建立 **NPU HBM → 主机 DRAM → SSD** 的三级缓存；在给定 DRAM/SSD 配额下，最大化跨请求、跨重启的缓存命中率，降低重复图像的 TTFT，且不劣化 P99。

成功判定（数值待本次讨论确定）：

| 指标 | 含义 | 目标 |
|---|---|---|
| 缓存命中率 | 请求中图像命中比例 | 待定 |
| TTFT P99 | 首 token 延迟尾部分位 | 待定 |
| 有效容量倍数 | 同配额下可服务图像数提升 | 待定 |
| 重启恢复时间 | 服务重启后恢复到可命中状态所需时间 | 待定 |
| SSD 写放大 | 实际写入 / 逻辑写入 | 待定 |

## 3. 范围

**做**

- 图像 encoder 输出的三级缓存（HBM / DRAM / SSD）
- 准入、下沉、晋升、淘汰策略
- 持久化、索引、校验与失败降级

**不做（除非本次讨论另行确认）**

- LLM KV cache 的分层
- 跨节点 / 跨实例共享
- 视频场景
- 多租户隔离与落盘加密
- 重写数据通路（在现有 `ECCPUConnector` 上扩展）

## 4. 本次要定的 8 个问题

按目标定义的维度划分，每个维度只定一个问题，具体参数留到方案设计阶段。

| 编号 | 维度 | 要定什么 | 选项 | 建议 | 备注 |
|---|---|---|---|---|---|
| D1 | 对象 | 缓存什么 | 仅 encoder cache / 含 LLM KV / 两者 | 仅 encoder cache | |
| D2 | 边界 | 系统边界与持久化范围 | 跨请求 / 跨进程 / 跨重启 / 跨模型版本 | 跨重启；跨版本显式失效 | |
| D3 | 语义 | 什么算命中 | 图像字节哈希 / 解码像素哈希 / 预处理后张量哈希 | 预处理张量 + 模型与配置版本 | |
| D4 | 分级 | 三层各自负责什么、迁移由谁触发 | 各层自治 / 统一管理器 | 统一元数据 + 分层执行 | 具体阈值（如二次访问才写 SSD）设计阶段定 |
| D5 | 质量 | 失败的语义 | 当 miss 并继续 / 报错 / 重试 | 当 miss + 校验 + 删除损坏条目 | |
| D6 | 度量 | 用什么判定成败 | 命中率 / TTFT / 容量倍数 / 恢复时间 / 写放大 | 命中率 + TTFT P99 + 恢复时间 | |
| D7 | 耦合 | 与引擎的集成深度 | 独立服务 / 连接器后端 / 连接器+策略 / 连接器+策略+调度 | 连接器 + 策略 | |
| D8 | 范围外 | 明确不做什么 | 单机、单版本、无视频、无多租户、不重写数据通路 | 全部接受 | |

