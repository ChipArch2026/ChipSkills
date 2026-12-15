# ChipSkills · AI 电路设计工作流

芯构工具箱 05 ｜ 在浏览器里把 Skill、SPICE 仿真和复测连到一起。

[芯构官网](https://chiparch.com.cn/chipskills.html)　·　**[下载 ChipSkills 1.0.1 读者包（ZIP）](https://github.com/ChipArch2026/ChipSkills/releases/download/v1.0.1/ChipSkills-1.0.1-Reader.zip)**　·　[查看版本与校验值](https://github.com/ChipArch2026/ChipSkills/releases/tag/v1.0.1)

用同一套测试台和工况比较两版设计。你可以自己给出参数，也可以让 Skill 根据基线仿真结果在允许值里选参，复测后再逐项核对预测和裕量。

![ChipSkills 工作流画布](docs/workflow.png)

## 第一次使用

1. 将读者包下载到电脑，完整解压后，用桌面 Chrome 或 Edge 打开 **先读我.html**。在微信里看到本页，可复制链接到电脑浏览器。
2. 选「先看复测报告」，切换负载、对照指标、展开网表和日志。查看报告无需仿真组件。
3. 选「打开工作台」，点「运行工作流」。首次仿真可按提示从 npm 获取组件，或手动选择[原始 tgz 文件](https://registry.npmjs.org/@o.z/ngspice-wasm/-/ngspice-wasm-0.0.0.tgz)。校验后在浏览器里运行。
4. 在「复测对照」里选 16 pF，再打开「Skill 交接」，对比复测前的预测与两轮读数。默认示例回放六次 AI 回复，重新执行十二次 ngspice 分析，无需模型账号。

## 用自己的电路

- 在「＋ 对照实验」里选择 RC 示例。设置变量、工况和验收门限，导入参数化网表。测试计划支持交流、直流和瞬态分析，采用内联模型。
- 离线模式按指定值复测。实时模式可手动把请求交给自己的 AI 助手，或连接兼容的本机接口。导入的脚本只用作文本参考。
- 「对照报告」供同事查看结果，「导出记录」保留测量和日志。「封装为 Skill」生成方法说明与工作流 ZIP，可在另一台电脑上导入。

## 包内文件

| 文件 | 用途 |
| --- | --- |
| 先读我.html | 使用指南和入口 |
| ChipSkills-Reader.html | 含内置工作流的工作台 |
| Reader-blank.html | 空白画布 |
| comparison.html | 可独立浏览的运放复测报告 |
| examples/ | RC 网表、CSV、工作流和示例 Skill |
| SHA256SUMS.txt | 读者包文件校验值 |

## 数据与适用范围

分享前检查网表、模型、附件和历史回复。请只把工程数据交给已获授权的助手。教学示例采用 MOS1 模型，结论仅适用于随包测试条件。实际项目仍需独立的工艺库、EDA 环境和签核流程。

读者版不内嵌 ngspice 二进制文件。所用组件信息及许可见工作台的「组件与许可」。
