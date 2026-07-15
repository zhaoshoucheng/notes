# Prompt Cache 用法笔记（Anthropic / OpenAI / Gemini）

面向多轮、长上下文 Agent 的 prompt 缓存实践，附三家实测请求对照。

## 一条主线：缓存控制力光谱

三家的差别本质上是「你能控制多少」：

```
控制力强 ────────────────────────────────► 控制力弱
Anthropic            OpenAI                 Gemini
全手动               半自动                  全自动
自己打断点     自动前缀缓存 + 可选断点        纯服务端自动
```

- **Anthropic**：没有自动缓存，想缓存哪就得自己打断点（含会话尾部滚动）。
- **OpenAI**：底座是服务端自动前缀缓存，再给两个「旋钮」+ 新家族的可选断点。
- **Gemini**：完全交给服务端，请求侧无任何控制项。

## 三家总览

| 维度 | Anthropic | OpenAI | Gemini |
|---|---|---|---|
| 自动缓存（无需配置） | ❌ 无 | ✅ 有（底座） | ✅ 唯一方式 |
| 显式断点 | ✅ `cache_control` | ✅ 仅新家族（如 5.6） | ❌ |
| 控制粒度 | 最强：手动断点，含滚动 | 中：断点钉静态前缀 | 无 |
| 会话路由键 | 会话标识（元数据） | `prompt_cache_key` | `session_id`（仅标签） |
| 存活控制 | ephemeral ~5 分钟，命中刷新 | `retention:"24h"`（旧家族） | 不可控 |
| 客户端缓存标记 | 开关关时剥离 | 转断点 / 不支持则丢弃 | 无条件剥离 |
| 前缀顺序 | tools → system → messages | system → 历史 | systemInstruction → contents |

> 通用前提：三家缓存都是**前缀式**——命中要求从头逐字节一致，靠前的任何改动都会让后面全部失效。

---

## 二、Anthropic（cache_control: ephemeral）

一句话：**没有自动缓存，全靠自己打断点**；最多 4 个，够用。

推荐用法：**静态大前缀放固定断点 + 会话尾部最后两轮放滚动断点接力。**

### 断点放哪里
```
┌ tools（工具定义，全程不变）
│                              ← 断点1：缓存 tools + system（静态大前缀）
├ system（人设/规则，全程不变）
├ messages[...历史...]
│              ...最后第二轮    ← 断点2：命中「上一轮结尾写入」的缓存
├ messages 最后一轮（当前）      ← 断点3：写入本轮新缓存，供下一轮命中
```
- **静态断点**：钉在 system 末尾，缓存工具 + 系统提示这块全程恒定、又很大的前缀。工具定义即使不单独打断点，也会因前缀包含而被一起缓存。
- **滚动断点**：钉在最后两轮，随对话向后移动，缓存不断增长的历史。

### 为什么放"最后两轮"（一读一写接力）
- 倒数第二个断点：命中**上一轮结尾写入**的缓存 → 整段历史走低价读取。
- 最后一个断点：**写入**本轮的新前缀 → 供下一轮命中。

### 最小示例
```jsonc
{
  "system": [
    { "type": "text", "text": "<固定的系统提示>",
      "cache_control": { "type": "ephemeral" } }   // 静态断点
  ],
  "messages": [
    /* ...历史... */
    { "role": "user", "content": [
        { "type": "tool_result", "tool_use_id": "...", "content": [/*...*/],
          "cache_control": { "type": "ephemeral" } } // 滚动断点：倒数第二轮（读）
    ]},
    { "role": "assistant", "content": [ /* ... */ ] },
    { "role": "user", "content": [
        { "type": "tool_result", "tool_use_id": "...", "content": [/*...*/],
          "cache_control": { "type": "ephemeral" } } // 滚动断点：最新一轮（写）
    ]}
  ]
}
```

### 易踩的坑
- 断点别放在**靠前会频繁变动**的内容上，否则整段前缀失效、后面全部重算。
- 断点最多 4 个，优先给「又大又稳」的前缀。
- 间隔超过存活时间（默认约 5 分钟）没有请求，缓存会过期。

---

## 三、OpenAI（GPT）

一句话：**服务端自动前缀缓存打底**，再叠加旋钮和可选断点。分两种模式。

### 模式 A：implicit（较旧家族，如 GPT-5.1）
只有两个旋钮，**没有断点**；客户端缓存标记被静默丢弃。走 Chat Completions。

```jsonc
{
  "model": "gpt-5.1",
  "prompt_cache_key": "<会话派生的固定键>",    // 空间维度：分桶/路由
  "prompt_cache_retention": "24h",            // 时间维度：延长存活
  "stream_options": { "include_usage": true } // 流式下才能回读命中用量
}
```
- `prompt_cache_key`：把「同一会话、相同前缀」的请求稳定路由到同一缓存 → 提高命中率。同一会话每次用同一个键；它只是路由提示，不是缓存内容。
- `prompt_cache_retention:"24h"`：把存活时间从默认（空闲几分钟~1 小时被回收）延长到 24 小时 → 有间隔的长会话仍能命中。
- 缓存**边界不可控**：由服务端从开头自动切分。

### 模式 B：explicit（较新家族，如 GPT-5.6）
在自动缓存之上，用**显式断点**钉死可复用前缀。走 Responses API。

```jsonc
{
  "model": "gpt-5.6-sol",
  "prompt_cache_key": "<会话派生的固定键>",    // 仍保留
  // 注意：没有 prompt_cache_retention —— 该家族已废弃，由服务端自动管理
  "input": [
    { "role": "system", "content": [
        { "type": "input_text", "text": "<基础系统提示>",
          "prompt_cache_breakpoint": { "mode": "explicit" } },   // 断点1
        { "type": "input_text", "text": "<环境/规则>",
          "prompt_cache_breakpoint": { "mode": "explicit" } }    // 断点2
    ]},
    { "role": "user", "content": [ { "type": "input_text", "text": "..." } ] },
    { "type": "function_call",        "name": "...", "call_id": "..." },
    { "type": "function_call_output", "call_id": "...", "output": "..." }
    /* ...工具结果均为纯字符串 output，无法承载断点... */
  ]
}
```

**关键限制：断点只能挂在 text / image / file 内容块上。**
- 工具结果是 `function_call_output`，其 `output` 是纯字符串，挂不了断点。
- 所以客户端在会话尾部打的滚动标记，在 GPT 路径会被丢弃。
- 实测：一份 26 条消息的请求，最终只剩 **2 个断点，都在 system 两个块上**。
- 结果是**混合缓存**：断点固定 system 大前缀 + 增长的历史仍靠服务端自动前缀缓存兜底。

### implicit vs explicit（同一段对话、同一会话键）
| 项 | GPT-5.1（implicit） | GPT-5.6（explicit） |
|---|---|---|
| API | Chat Completions | Responses |
| `prompt_cache_breakpoint` | ❌ 无 | ✅ 有（仅落 system 文本块） |
| `prompt_cache_retention` | ✅ `"24h"` | ❌ 不发（家族已废弃） |
| `prompt_cache_key` | ✅ 会话键 | ✅ 会话键（与 5.1 相同） |
| 缓存边界 | 全自动，不可控 | 静态前缀钉死 + 其余自动 |

### 实践要点
- **稳定前缀**：system / 工具定义放最前且全程不变，这是自动缓存能命中的前提（两种模式通用）。
- **会话键**：每个会话传一个稳定的 `prompt_cache_key`，命中率明显更好；缺了它只能靠默认前缀哈希，命中不稳。
- **implicit 家族**：可加 `retention` 延长存活；缓存位置交给服务端。
- **explicit 家族**：给「又大又稳」的静态前缀打断点即可；不用给工具结果打标记（挂不上）；`retention` 不用发。
- 命中用量在响应里回读（流式需 `include_usage:true`）。

---

## 四、Gemini

一句话：**零显式缓存，纯服务端自动，请求侧连旋钮都没有。**

```jsonc
{
  "systemInstruction": { "role": "...", "parts": [
      { "text": "<基础系统提示>" }, { "text": "<环境/规则>" } ] },
  "contents": [ /* user / model 交替的历史，工具往返都在这里 */ ],
  "session_id": "<原始会话标识>",    // 仅是会话标签，不是缓存键
  "generationConfig": { /* ... */ }
  // 没有 cachedContent，没有 cache_control，没有任何 prompt_cache* 字段
}
```
- **无任何显式缓存字段**：没有 `cachedContent`（显式上下文缓存），也没有断点 / 存活时长 / 缓存键。
- **客户端缓存标记被无条件丢弃**：不像 Anthropic 有开关、也不像 OpenAI 会转断点，直接剥掉。
- **`session_id` 只是标签**：原始值进请求体，**不等价于** OpenAI 的 `prompt_cache_key`，不控制分桶。
- **纯自动缓存**：完全依赖服务端对相同前缀的自动复用，无法指定位置或延长存活。

实践：唯一能做的就是**保持前缀稳定**（systemInstruction / 工具定义放最前且不变），命中率交给服务端。

---

## 五、共同心法
1. **前缀稳定压倒一切**：不变的大块（工具、系统提示）放最前，靠前的任何改动都会让后面全部失效。
2. **同一会话用同一路由键**：OpenAI 靠 `prompt_cache_key`（提升命中率）；Anthropic 用会话标识做元数据；Gemini 的 `session_id` 只是标签。
3. **量力而为**：Anthropic 值得精心设计断点布局；OpenAI 主要保证前缀稳定 + 传会话键（新家族再钉个静态断点）；Gemini 除了稳前缀无事可做。
