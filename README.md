# Yummybiu

我用 Python 和 PyTorch 做大模型压缩与多模态评测，也在开发能复核结果、从中断处继续运行的 AI 工具。

**Model compression · Multimodal evaluation · AI agents**

## 精选项目

| 项目 | 可以看到什么 | 从这里开始 |
|---|---|---|
| [**LiteForge**](https://github.com/Yummybiu/liteforge) | 比较三种规模的 Qwen2.5 在剪枝、4 位量化后的困惑度。每个结果都能追溯到原始记录。 | [核对 15 个结果](https://github.com/Yummybiu/liteforge/blob/main/scripts/check_results.py) |
| [**AiViber**](https://github.com/Yummybiu/aiviber) | 让执行者和复核者协作。证据不足时退回修正，遇到需要人工决定的步骤时暂停。 | [无需密钥的演示](https://github.com/Yummybiu/aiviber/blob/main/src/dual_ai_orchestrator/examples/autonomous_demo.py) |
| [**SpatialGraft**](https://github.com/Yummybiu/SpatialGraft) | 用 400 张图像的标注构造 1,070 道空间关系问题，在 CPU 上核对左右和上下关系。 | [几何评分](https://github.com/Yummybiu/SpatialGraft/blob/main/src/score_with_diffusion.py) |

## 另外三个小实验

- [**Micro-Action Fusion**](https://github.com/Yummybiu/micro-action-fusion)　最高分动作对应的身体部位，为什么可能和分组求和的结果不同？
- [**RLForge Tasks**](https://github.com/Yummybiu/rlforge-tasks)　算式结果正确却多用了一个数字，验证器能发现吗？
- [**NCUT Campus Watchdog**](https://github.com/Yummybiu/ncut-campus-watchdog)　连接连续失败时，Windows 客户端何时应该重试、何时应该等待？
