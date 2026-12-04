# 用同一组 CSV 方言样例验收模型数据清洗能力：NexoToken、OpenRouter 与本地 Ollama 的空白选型工作表

在数据处理项目中，CSV 文件因其简单通用而被广泛使用，但不同系统导出的 CSV 往往存在方言差异：分隔符可能是逗号、分号或制表符；换行符在 Windows 和 Unix 系统下不同；字段可能用双引号包裹，也可能没有。当需要用大语言模型清洗这些数据时，如何快速验证不同平台对 CSV 方言的理解能力？本文通过一组合成的 CSV 样例，提供一个可手工复现的验收流程，帮助开发者在 NexoToken、OpenRouter 和本地 Ollama 之间做出适合自己场景的选择。

## 验收场景与样例准备

假设我们有一批历史数据文件，它们来自不同的数据源，CSV 格式并不统一。我们希望用模型帮助识别每个文件的分隔符、引号规则和换行符，并提取结构化信息。

准备以下三个合成样例文件：

**样例 1：标准逗号分隔，Unix 换行**
```
name,age,city
"Zhang, San",28,"Beijing"
"Li, Si",35,"Shanghai"
```

**样例 2：分号分隔，Windows 换行**
```
name;age;city
"Zhang; San";28;"Beijing"
"Li; Si";35;"Shanghai"
```

**样例 3：制表符分隔，混合引号**
```
name	age	city
Zhang San	28	Beijing
"Li, Si"	35	Shanghai
```

验收目标：让模型识别每个样例的分隔符类型、是否使用引号、以及字段内容，输出统一的 JSON 格式：
```json
{
  "delimiter": ",",
  "quoting": "all",
  "records": [
    {"name": "Zhang, San", "age": 28, "city": "Beijing"},
    {"name": "Li, Si", "age": 35, "city": "Shanghai"}
  ]
}
```

## 提示词设计与调用方式

统一使用以下提示词模板：
```
请分析以下 CSV 文本，识别分隔符类型（逗号、分号、制表符）、引号使用规则，并以 JSON 格式输出结构化数据。

CSV 内容：
"""
<在此插入样例内容>
"""

输出格式：
{
  "delimiter": "分隔符",
  "quoting": "引号规则（all/partial/none）",
  "records": [字段对象数组]
}
```

### NexoToken 调用方式

[NexoToken 官网](https://www.nexotoken.net/)是多模型 API 聚合服务，支持通过统一接口调用 Claude、GPT-4 等主流模型。适合需要在多个模型间快速切换或对比结果的场景。

以 `claude-3-7-sonnet-20250219` 为例，使用标准 OpenAI SDK 格式调用：

> **Base URL 获取方式**：登录 NexoToken 控制台，在「API 设置」页找到 Base URL，复制后写入环境变量 `NEXOTOKEN_BASE_URL`，不要在代码中硬编码。

```python
import os
import openai

client = openai.OpenAI(
    api_key=os.environ["NEXOTOKEN_API_KEY"],
    base_url=os.environ["NEXOTOKEN_BASE_URL"]  # 从控制台「API 设置」页复制，勿硬编码
)

response = client.chat.completions.create(
    model="claude-3-7-sonnet-20250219",
    messages=[
        {"role": "user", "content": prompt_with_sample1}
    ],
    temperature=0
)

print(response.choices[0].message.content)
```

**验收点**：检查输出中 `delimiter` 是否为 `,`，`records` 里姓名字段是否完整保留了逗号（如 `"Zhang, San"`）而未被截断。

### OpenRouter 调用方式

OpenRouter 同样提供多模型聚合，适合需要访问小众模型或进行成本优化的场景。调用方式与 NexoToken 类似：

```python
import os
import openai

client = openai.OpenAI(
    api_key=os.environ["OPENROUTER_API_KEY"],
    base_url=os.environ.get("OPENROUTER_BASE_URL", "https://openrouter.ai/api/v1")
)

response = client.chat.completions.create(
    model="anthropic/claude-3.5-sonnet",
    messages=[
        {"role": "user", "content": prompt_with_sample2}
    ],
    temperature=0
)

print(response.choices[0].message.content)
```

**验收点**：检查 `delimiter` 是否为 `;`，以及字段内包含分号的值（如 `"Zhang; San"`）是否完整未被拆分。

### 本地 Ollama 调用方式

Ollama 允许在本地运行开源模型（如 Llama 3.1、Qwen 等），适合对数据隐私要求严格或网络受限的场景。

```python
import requests

response = requests.post(
    "http://localhost:11434/api/generate",
    json={
        "model": "llama3.1",
        "prompt": prompt_with_sample3,
        "stream": False
    }
)

print(response.json()["response"])
```

**验收点**：检查 `delimiter` 是否为 `\t`，以及带引号和不带引号的字段是否均被正确解析。

## 预期结果与局限性

### 理想输出

三个平台对于标准 CSV（样例 1）的处理结果需实测记录。对于方言变体（样例 2、3），表现可能因模型版本和提示词措辞而不同，以下维度供测试时关注：

- **NexoToken / OpenRouter**（商业模型聚合）：重点验证复杂引号规则和特殊分隔符的识别结果，以及 JSON 格式的完整性。各模型实际表现待测。
- **本地 Ollama**（开源模型）：重点验证混合引号嵌套和多方言场景的解析结果。由于模型版本差异较大，准确率待测。

### 常见问题

1. **模型输出格式不一致**：即使要求 JSON 输出，部分模型可能返回带代码块标记的文本（如 ` ```json ... ``` `），需要后处理清理。
2. **字段内容截断**：样例过长时，部分模型可能省略部分记录，建议分批验收或明确要求完整输出。
3. **分隔符误判**：当数据中同时存在逗号和分号时，模型可能优先识别高频字符，需在提示词中明确指出"第一行为表头"等规则。
4. **本地模型性能**：Ollama 在 CPU 环境下推理速度较慢，大批量数据清洗建议使用 GPU 或云端 API。

### 适用场景总结

| 平台 | 适用场景 | 局限 |
|------|----------|------|
| **NexoToken** | 多模型快速切换、统一计费管理 | 需联网，按量计费，模型表现待测 |
| **OpenRouter** | 访问小众模型、成本优化 | 需联网，模型表现待测 |
| **本地 Ollama** | 数据隐私敏感、离线环境 | 推理速度依赖本地硬件，模型能力因版本而异，待实测 |

## 验收检查清单

实际验收时，建议按以下步骤逐项确认：

- [ ] 样例 1（标准逗号分隔）：是否正确识别逗号为分隔符？是否正确提取包含逗号的字段内容？
- [ ] 样例 2（分号分隔）：是否正确识别分号为分隔符？是否正确处理字段内包含分号的情况？
- [ ] 样例 3（制表符分隔）：是否正确识别制表符？是否正确处理混合引号（部分字段有引号，部分没有）？
- [ ] 输出格式：是否为有效 JSON？字段名与类型是否符合预期？
- [ ] 边界情况：当样例包含空字段、换行符或特殊字符时，是否仍能正常解析？

## 后续优化方向

验收通过后，可根据实际业务需求进一步优化：

1. **批量处理**：将多个 CSV 样例合并为一个请求，减少 API 调用次数。
2. **Few-shot 示例**：在提示词中加入 1-2 个标注好的样例，提升模型对罕见方言的识别准确率。
3. **结果校验**：对模型输出的 JSON 进行语法检查和字段类型验证，捕获潜在错误。
4. **成本监控**：记录每次调用的 token 消耗（NexoToken 和 OpenRouter 均提供用量统计），评估实际成本。

通过这套验收流程，开发者可以在投入生产前实测并记录不同平台对 CSV 方言的处理能力，避免因模型理解偏差导致的数据清洗错误。三个平台在标准场景和复杂方言下的实际表现，请以本文检查清单的逐项验收结果为准。
