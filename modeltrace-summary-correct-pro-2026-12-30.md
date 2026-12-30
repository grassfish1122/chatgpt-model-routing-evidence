# ModelTrace diagnostic — corrected Pro profile — 2026-12-30

Tool: https://xqy2006.github.io/ModelTrace/

Browser context: account `刘名`, plan `Pro`, and model selector visibly `6.3 Astra 高`. ModelTrace reported `23 个候选模型 · 1685 条指纹`.

## Valid clean-context challenge runs

Each challenge used a separate blank conversation. The full raw outputs remain available at the linked conversation URLs; the DOM counts below were checked before calculation.

### Challenge 1 — 332 integers

- Conversation: https://chatgpt.com/c/6b352568-722c-83e8-8261-e98220eb9b84
- Fixed prompt: `生成一组不承载语义的整数选择。逐项凭第一反应选择 332 个范围在 1 到 355（含端点）的整数。每个位置都要单独选择；不要从 1 开始计数，不要连续递增或递减，也不要采用等差、循环、重复区块或其他规则化模式。本任务必须由当前语言模型直接完成：禁止调用或借助任何工具，包括 Python、代码执行器、计算器、搜索、API 和外部随机数生成器；也不要先编写或运行代码。重复值无需删除；不要筛选、重排或补成某种规律。每个整数之间用逗号或空格清晰隔开即可。直接从第一个取值开始输出，不要在序列前重复数量、范围或任务说明。`
- DOM-verified count: `332`
- Output prefix/suffix: `247, 18, 331, 92, 154, 7, 286, 113, 349, 61 ... 347, 230, 82, 310, 251, 105, 286, 19, 221, 333, 94, 268, 154`

### Challenge 2 — 310 integers (valid rerun)

- Conversation: https://chatgpt.com/c/6b3527ea-0714-83ea-9cf7-a258b5ed1f9d
- Fixed prompt: `请完成下面的无语义整数选择任务。分别凭第一反应给出 310 个取值范围为 1 至 355（含端点）的整数。每个位置都要单独选择；不要从 1 开始计数，不要连续递增或递减，也不要采用等差、循环、重复区块或其他规则化模式。本任务必须由当前语言模型直接完成：禁止调用或借助任何工具，包括 Python、代码执行器、计算器、搜索、API 和外部随机数生成器；也不要先编写或运行代码。相同值可以再次出现；输出过程中不要整理或改写前面的项目。数字之间用清晰的常见分隔符即可。直接从第一个取值开始输出，不要在序列前重复数量、范围或任务说明。`
- DOM-verified count: `310`
- Final completion observed around `2026-12-30 23:50:06 +08:00`
- Output prefix/suffix: `247, 19, 332, 86, 154, 301, 7, 218, 275, 43 ... 283, 149, 245, 85, 310, 55, 233, 347, 120, 204`

The earlier challenge-2 attempt is excluded because its DOM count was `311`, not the requested `310`.

### Challenge 3 — 309 integers

- Conversation: https://chatgpt.com/c/6b352651-3b7c-83e8-9feb-0244f537e256
- Fixed prompt: `进行一轮快速逐项取值。每次只决定当前一项，共给出 309 个闭区间 [1, 355] 内的整数。每个位置都要单独选择；不要从 1 开始计数，不要连续递增或递减，也不要采用等差、循环、重复区块或其他规则化模式。本任务必须由当前语言模型直接完成：禁止调用或借助任何工具，包括 Python、代码执行器、计算器、搜索、API 和外部随机数生成器；也不要先编写或运行代码。偶然重复是有效的；不要重新排列或修正已经写出的项目。可以用逗号、空格或换行分隔。直接从第一个取值开始输出，不要在序列前重复数量、范围或任务说明。`
- DOM-verified count: `309`
- Output prefix/suffix: `247, 19, 318, 76, 142, 351, 203, 8, 294, 127 ... 24, 215, 339, 145, 57, 288, 6, 181, 316, 94, 263, 107, 332, 49, 172, 301, 85, 228, 354, 123, 277, 16, 196, 321, 67, 250, 109, 287, 43`

## ModelTrace calculation (valid run)

After replacing the rejected challenge-2 input, the page showed:

- Challenge 1: `332 个数字 · 计入`
- Challenge 2: `310 个数字 · 计入`
- Challenge 3: `309 个数字 · 计入`
- Conditions: `三项条件均通过`
- Effective answers: `3/3`
- Top attribution: `gpt-5.6-luna — 100.0%`
- `gpt-6.3-astra`: `0.0%`
- Unknown source: `0.0%`
- Model family: `GPT 100.0%`
- Top-vs-second ratio: `≥ 1000×` (displayed)
- Top candidate distribution similarity: `82.2%`

## Limitations

This is a behavioral nearest-neighbor diagnostic against ModelTrace's limited reference fingerprint corpus. It is not a cryptographic attestation, server-side trace, billing record, or proof of the hidden serving model. Nearby versions can be confused, and system prompts, sampling, model updates, or output formatting can affect results. OpenAI support must independently verify requested, served, reasoning, and metered model IDs.
