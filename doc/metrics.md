# 指标字典与评分 V1.0

[返回方案](original.md) · [Skill 数据约定](agent-design.md)

每个字段使用稳定 ID。下表同一行的多个 ID 按顺序对应各项。多选项描述能力范围，不按勾选数量直接判断优劣。第一版为评审字典，正式开发时由同一份机器可读字典驱动网页、Skill 和导出。

## 1. 填写规则

- 支持枚举：supported 完整、limited 受限、alternative 替代方式、unsupported 明确不支持、unknown 未知、na 不适用。受限需说明限制，不适用需说明理由。
- 多选允许“其他 + 厂商原名”。未选不等于不支持；区分未调查和确认无此功能。
- 数值记录单位、精度与统计口径；缺失不填零。评分仅用于人工体验项，1～5 星。
- 每项可关联文档、SDK、Docker、单板等多种来源。审核状态与证据类型分开。实测仅证明对应版本、输入和配置。
- 通用资料字段 resources：类型、名称、链接或附件、适用版本、权限、更新时间。notes 和 screenshots 为选填。

## 2. 芯片独立字段

| ID | 指标与填写方式 |
|---|---|
| chip.vendor / chip.model / chip.revision | 厂商下拉、型号、硬件修订 |
| chip.compute | 重复数值组：TOPS、精度、稠密/稀疏、频率及来源 |
| chip.precision | 多选 INT4、INT8、INT16、FP16、BF16、FP32 |
| chip.arch / chip.cores / chip.clock | NPU 架构、核数、MHz |

## 3. 工具链独立字段

| ID | 指标与候选选项 |
|---|---|
| tool.name / tool.version / tool.host | 名称、版本、宿主系统及架构 |
| tool.install | 安装包、pip、Docker、免安装 |
| framework.inputs | 按框架重复：ONNX、PyTorch、TF、TFLite、Caffe、Paddle 等；版本或 Opset、原生/中转、限制 |
| converter.interface / converter.config | CLI、GUI、Python、C++、Web；命令行、JSON、YAML、INI、脚本 |
| converter.precheck | 模型合法性、算子、参数、Shape、版本、数据类型 |
| converter.optimize | 常量折叠、融合、布局优化、自动切图、指定输入输出 |
| converter.batch / converter.outputs | 批量转换支持枚举；离线模型、IR、报告、计算图、资源估算 |
| converter.errors | 错误码、原始节点、具体原因、修改建议 |
| quant.mode / quant.algorithm | PTQ、QAT、混合精度；MinMax、KL、MSE、Percentile |
| quant.granularity / quant.control | Tensor、Channel、Group；对称、非对称、逐层配置、敏感层分析、自动精度恢复 |
| ir.graph / ir.language | 直接构图支持枚举；C++、Python |
| ir.operations | Tensor 创建、内部算子创建和连接、属性、权重、输入输出、Shape 推导、检查、编译、序列化 |
| custom.dev | CPU/NPU/DSP 目标、语言、模板、注册、编译、单测、仿真 |
| sim.mode / sim.board_required | 功能、精度、性能仿真；依赖单板是/否/部分 |
| tune.mode / tune.target | 自动、手动、半自动；性能、精度、内存、功耗 |
| debug.dump / debug.compare | 逐层、指定 Tensor、全量；原始/量化/仿真/板端比对、节点映射、异常定位 |
| profile.metrics | 模型/子图/算子耗时、时间线、利用率、带宽、热点、内存 |
| visual.graph | 原始图、优化图、量化图、编译图、搜索定位、性能或精度叠加 |
| eco.open / eco.ai | 开源示例、工具、模型库、社区；文档问答、代码生成、错误分析、调优建议 |
| ux.install / ux.convert / ux.debug | 安装、转换、定位问题分别由实际操作者评 1～5 星 |

IR 指通过 C++ 或 Python 直接指定内部算子构图。仅有 ONNX 导入、IR 文件查看或转换 API 不计为直接构图。

## 4. 芯片与工具链组合字段

| ID | 指标与填写方式 |
|---|---|
| model.dynamic / model.io | Batch、分辨率、其他维度分别记录支持枚举；多输入、多输出、布局、精度 |
| ops.total / ops.native / ops.list | 支持总数、原生 NPU 数、算子明细附件。保留厂商统计口径、别名、版本、限制、执行单元 |
| aipp.hardware / aipp.ops | 模型前处理硬化支持枚举；静态/动态、CSC、裁剪、缩放、Padding、归一化、通道交换 |
| waipp.hardware / waipp.ops | 模型后处理图像算子硬化支持枚举；按厂商清单逐项记录名称、数量、参数限制、硬件执行依据 |
| ir.deploy / custom.deploy | IR 构图产物部署、自定义算子部署分别记录支持枚举 |
| runtime.size | 驱动、固件、运行库、依赖、最小部署包分别记录字节数和包含范围 |
| runtime.inference | 同步、异步、回调、并发、共享内存、零拷贝 |
| runtime.priority / runtime.preemption | 优先级数；抢占支持枚举、粒度、时延及测量方法 |
| runtime.proc / runtime.log | 进程、模型、任务、内存、利用率、耗时；日志等级、错误码、节点、原因、建议 |
| benchmark.model | 模型库 ID 或用户文件摘要、版本、输入尺寸、Batch、精度、校准集及评测集标识 |
| benchmark.result | 转换状态及耗时、加载耗时、FPS、时延、精度、内存、模型大小、原始记录链接 |

WAIPP 不等同于通用 NMS、Decode 或 CPU 图像处理。只有软件结果没有硬件执行证据时，硬化状态保持未知。优先级排队不等同于正在运行的任务被抢占。

模型库优先关联已有记录，未对接时支持文件导入。性能必须记录预热、次数、频率、并发、是否含前后处理和传输；无参考输出或评测集时不推断精度。

## 5. 单对象雷达图（建议权重，待评审）

| 工具链维度 | 权重 | 指定组合维度 | 权重 |
|---|---:|---|---:|
| 模型兼容性 | 15% | 模型性能 | 15% |
| 转换能力 | 15% | 算子覆盖 | 15% |
| 量化能力 | 15% | 模型转换 | 15% |
| 分析调优 | 15% | 量化及精度 | 15% |
| IR 及算子开放 | 10% | 工具完整性 | 10% |
| 仿真调试 | 10% | Runtime | 10% |
| 开发易用性 | 10% | 易用性 | 10% |
| 开源生态 | 10% | 开发生态 | 10% |

- 支持枚举按完整 100、受限 60、替代 30、不支持 0。体验星级乘 20；1 星为需要大量干预，3 星为按文档可完成，5 星为自动化充分且问题提示清晰。
- 多选只按预定义检查点计分。例如转换错误提示：错误码 10、节点 20、原因 30、建议 40。没有适用检查表或性能目标值时只展示事实，不给分。
- 维度内按已确认适用项加权平均，默认等权。未知、冲突不计分但计入覆盖率分母，不适用从分母排除。实测覆盖率单列。
- 缺维度显示空缺，不画成零分。首版建议全部维度有分且各维度覆盖率至少 80% 时才显示综合加权分；规则版本随报告归档。不做厂商间相对评分。
