# Model Atlas · 全球 AI 大模型竞争格局

[在线体验 Model Atlas](https://luolifan-chuo.github.io/model-atlas/)。首次访问默认显示日语，可在右上角切换中文或英文。浏览器会记住上次选择的语言。

下载仓库并解压，用浏览器打开 `index.html` 即可离线浏览。所有图表与数据均已内嵌，无需安装依赖。

本页收录 11 家厂商的 54 款模型，发布日期从 2025 年 11 月至 2026 年 10 月。2026 年 12 月 26 日的快照中，Claude Fable 5.1 的七项平均分为 83.41，GPT-6 Astra 为 82.16。按 100 万输入和 25 万计费输出 Token 计算，两款模型的标准文本调用费用均为 22.50 美元。

![模型发展、七维评测、调用费用与厂商对比](visuals/01_model_atlas.png)

*数据来源　[LiveBench v1 任务成绩](https://livebench.ai/v1/table_2026_06_25.csv)、[任务分组](https://livebench.ai/v1/categories_2026_06_25.json)、[ModelPriceWatch 模型库与价格记录](https://github.com/romanshumy/llm-prices-data)（CC BY 4.0）。品牌图标来自 [Lobe Icons](https://github.com/lobehub/lobe-icons)。*

七项得分按同版题集中的任务分组取平均，再等权计算综合分。模型的推理配置可能不同。厂商比较仅涉及样本内表现和费用，不代表市场份额。价格历史从 2026 年 6 月 25 日起按可用观测记录展示，已退役型号仅保留退役前的记录。

## 交互功能

- 按厂商、发布时间、输入价格和模型状态筛选，或输入关键词搜索。
- 在时间轴切换各厂商新高与全部模型，点击节点查看配置、成绩和报价。
- 选择最多三款模型，对比七项能力和历史价格。
- 调整输入与输出 Token 数量，估算推理费用，并查看厂商排名。
- 导出当前筛选结果为 CSV。

模型信息与价格均为固定快照。实际费用以各厂商的最新计费规则为准。

[Lobe Icons 许可](visuals/LOBE-ICONS-LICENSE.txt)