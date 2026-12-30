---
title: 2026 大厂前端 AI 面试题｜图片解析与参考答案
date: 2026-12-29
source: 微信公众号「前端壹一」《11月跑了9家AI前端岗无一例外都过了》
url: https://mp.weixin.qq.com/s/AeGvb9allJ938ZBHPjo3WQ
tags:
  - AI前端
  - 面试题
  - TypeScript
  - 流式处理
  - 状态管理
  - 性能优化
  - 架构设计
  - 工程化
  - 大模型集成
---

# 2026 大厂前端 AI 面试题：图片解析与参考答案

> 本文为对微信文章《11月跑了9家AI前端岗无一例外都过了》（前端壹一，2026-11-30）中**嵌入图片**的完整解析：还原图片里的技术题目，并为每道题给出可直接用于面试作答的参考答案、实现要点与关键代码。

## 一、文章与图片解析

### 1.1 文章信息

| 项 | 内容 |
| --- | --- |
| 标题 | 11月跑了9家AI前端岗无一例外都过了 |
| 公众号 | 前端壹一 |
| 发布时间 | 2026-11-30 18:34（河北） |
| 原文链接 | https://mp.weixin.qq.com/s/AeGvb9allJ938ZBHPjo3WQ |
| 正文形态 | 纯图片长图（正文文本层为空），共 11 张内容图 + 1 张二维码/头像图 |

### 1.2 图片清单与内容判定

图片原始分辨率为 1242×1656（`/0?wx_fmt=jpeg`），正文引用的是 640 宽压缩版（`/640?wx_fmt=jpeg`）。按出现顺序：

| 序 | 内容判定 | 用途 |
| --- | --- | --- |
| 1 | 目录页：8 大章节及各章题数 | 题库结构 |
| 2 | 一、TypeScript与类型系统（20题）：题目清单 + 第1、2题示例答案（含 TS 代码） | 题目 + 答案范例 |
| 3 | 二、流式处理与实时通信（25题）：题目清单 + 第1、2题示例答案（含 SSE 客户端代码） | 题目 + 答案范例 |
| 4 | 三、前端状态管理与数据流（21题）：题目清单 + 第1题示例答案 | 题目 + 答案范例 |
| 5 | 四、性能优化与渲染（20题）：题目清单 + 第1、2题示例答案 | 题目 + 答案范例 |
| 6 | 五、前端AI架构设计（19题）+ 六、AI特性与前端工程实践（14题）：题目清单 + 示例答案 | 题目 + 答案范例 |
| 7 | 七、AI工程化与前端工具链（18题）+ 八、大模型前端集成（7题）：题目清单 + 示例答案 | 题目 + 答案范例 |
| 8 | 「前端AI面试题大纲」表格：序号 722–751 TypeScript 篇（题目/难度/参考答案要点） | 经典题速查 |
| 9 | 大纲表格：序号 918–945 前端工程化篇 | 经典题速查 |
| 10 | 大纲表格：序号 768–796 性能优化、前端安全篇 | 经典题速查 |
| 11 | 大纲表格：序号 525–555 Vue 篇 | 经典题速查 |
| 12 | 二维码/头像（PNG） | 引流，无技术内容 |

**图片解析的两个客观限制**（已在下文标注）：
1. 各章题目清单采用「左侧题目 + 右侧答案示例层叠」的排版，部分行右端文字被答案卡片遮挡；
2. 每章题目列表在图片底部被裁切，因此并非 144 题全部可见。本文收录**图片中可辨识的 106 道题**，被遮挡/截断处按上下文语意补全并以 `（据上下文补全）` 标注。

### 1.3 题库结构与考点分布

| 章节 | 标称题数 | 图片可见 | 能力主线 |
| --- | --- | --- | --- |
| 一、TypeScript与类型系统 | 20 | 1–16 | 用类型系统约束不确定的模型输出 |
| 二、流式处理与实时通信 | 25 | 1–18 | SSE/WebSocket 链路的可靠性与增量渲染 |
| 三、前端状态管理与数据流 | 21 | 1–18 | 流式高频更新下的一致性、并发与可回放 |
| 四、性能优化与渲染 | 20 | 1–19 | 长会话与高频 token 的渲染预算 |
| 五、前端AI架构设计 | 19 | 1–12 | 多模型适配、BFF、RAG、可观测与降级 |
| 六、AI特性与前端工程实践 | 14 | 1–6 | AI 特有交互与内容安全 |
| 七、AI工程化与前端工具链 | 18 | 1–10 | 规范、CI/CD、监控、构建优化 |
| 八、大模型前端集成 | 7 | 1–7 | Function Calling、LangChain.js、成本与吞吐 |
| **合计** | **144** | **106** | 前端 + AI 工程化复合能力 |

> 面试答题通用骨架：**场景边界 → 核心方案 → 实现要点 → 关键代码 → 权衡/降级**。图片中的示例答案也正是「场景 / 核心答案 / 实现要点 / 代码示例 / 设计要点」五段式，建议沿用。

---

## 二、逐题解析与参考答案

### 第一章 TypeScript 与类型系统（20 题，图片可见 1–16）

#### 1. 在定义 AI 接口返回的嵌套数据结构（如多轮对话、工具调用结果）时，如何用泛型与条件类型实现灵活的类型推导？

**考点**：泛型参数化 + 条件类型分发，统一多供应商响应结构（图片中本题附有完整示例答案）。

**参考答案**：把**供应商**抽象成字面量联合的类型参数 `P`，把**消息内容/工具调用**抽象成第二个类型参数 `C`，再用条件类型 `P extends 'openai' ? A : P extends 'anthropic' ? B : never` 分发到各自的响应结构，末分支用 `never` 保证穷尽。业务扩展字段（如计费、课程 ID）以统一前缀（`_inke`）嵌入各类型，实现「商业逻辑与供应商协议解耦」。

```ts
type InkeProvider = 'openai' | 'anthropic' | 'moonshot' | 'inke-internal';
type InkeMessageRole = 'student' | 'tutor' | 'system' | 'tool';

interface InkeMessageContent<C = string, ToolCall = any> {
  id: `msg_${string}`;        // 模板字面量约束 ID 格式
  sessionId: string;
  role: InkeMessageRole;
  content: C;
  createdAt: number;
  metadata?: { courseId?: string; confidence?: number };
}

type InkeAPIResponse<P extends InkeProvider, T = any> =
  P extends 'openai' ? { id: string; object: 'chat.completion';
      choices: Array<{ index: number; message: InkeMessage; finish_reason: string }>;
      usage: { prompt_tokens: number; completion_tokens: number; total_tokens: number };
      _inke: { cost: number; model: string } }
  : P extends 'anthropic' ? { id: string; type: 'message'; role: 'assistant';
      content: Array<{ type: 'text'; text: string }>; stop_reason: string | null;
      _inke: { provider: 'anthropic'; coursewareCompat: boolean } }
  : P extends 'inke-internal' ? { _internalId: string; processedBy: string }
  : never;

async function handleInkeResponse<P extends InkeProvider>(r: InkeAPIResponse<P>) {
  if ('object' in r && r.object === 'chat.completion') {
    console.log(r.usage.total_tokens);   // TS 已收窄为 openai 分支
  }
}
```

**要点**：① 泛型让「供应商」在使用时才确定，函数签名无需重载；② 条件类型配合 `in`/字面量判断做类型守卫，收窄后字段补全才安全；③ `never` 分支是编译期穷尽检查；④ 业务扩展字段统一命名，避免在各分支里散落。

#### 2. 当 AI 接口返回的字段可能因模型版本不同而动态变化时，如何设计类型守卫与类型收缩策略？

**考点**：`unknown` 入口 + 运行时校验 + 类型谓词，抵御模型版本漂移。

**参考答案**：外部数据一律先当 `unknown`，禁止 `as` 硬断言；定义 `is` 类型谓词或引入 Zod/Valibot 的 `safeParse` 做**运行时 schema 校验**，校验通过后才收窄为业务类型；对「可选/新增/废弃」字段用「基础契约（稳定字段）+ 索引签名或 `Record<string, unknown>`（扩展字段）+ 版本号判别联合」三层结构。

```ts
type V1 = { version: '2025-01'; content: string };
type V2 = { version: '2026-01'; content: Array<{ type: 'text'; text: string }> };
type Resp = V1 | V2 | { version: string; [k: string]: unknown }; // 兜底

function isV2(x: unknown): x is V2 {
  return typeof x === 'object' && x !== null && 'version' in x &&
    (x as any).version === '2026-01' && Array.isArray((x as any).content);
}
const text = (r: Resp) => isV2(r) ? r.content.map(c => c.text).join('')
           : typeof r.content === 'string' ? r.content : '';
```

**要点**：区分「编译期收窄」与「运行时校验」，二者缺一不可；未知版本走兜底渲染并上报埋点，不要让新字段导致白屏；把 schema 集中维护，随模型版本发布同步升级。

#### 3. 如何用模板字面量类型约束 AI Prompt 中动态变量的占位符格式（如 `{{variable}}`）？

**考点**：模板字面量类型 + `infer` 提取 + 类型级字符串处理。

```ts
type VarName = 'user_name' | 'course' | 'level';
type Placeholder = `{{${VarName}}}`;
type ExtractVars<S extends string> =
  S extends `${string}{{${infer V}}}${infer Rest}` ? V | ExtractVars<Rest> : never;

type Vars = ExtractVars<'你好 {{user_name}}，学习 {{course}}'>; // 'user_name'|'course'
function render<S extends string>(tpl: S, vars: Record<ExtractVars<S>, string>): string {
  return tpl.replace(/\{\{(\w+)\}\}/g, (_, k) => vars[k as ExtractVars<S>] ?? '');
}
```

**要点**：把「Prompt 变量名」变成编译期约束，漏传/拼错变量直接编译报错；配合运行时 `replace` 与转义（防止模板注入）；变量较多时用 `keyof Config` 生成联合，避免手写枚举漂移。

#### 4. 在实现 Function Calling 的 Schema 映射时，如何用映射类型自动生成工具参数类型？

**考点**：`as` 键重映射 + 条件类型把 JSON Schema 的 `type` 映射成 TS 类型。

```ts
type Schema = { type: 'string' | 'number' | 'boolean' | 'array' | 'object';
                enum?: readonly string[]; required?: readonly string[]; properties?: Record<string, Schema> };
type Scalar<S extends Schema> =
  S['type'] extends 'string' ? (S['enum'] extends readonly (infer E)[] ? E : string)
  : S['type'] extends 'number' ? number : S['type'] extends 'boolean' ? boolean : unknown;
type Args<S extends { properties: Record<string, Schema>; required?: readonly string[] }> = {
  [K in keyof S['properties'] as K extends (S['required'][number] ?? never) ? K : never]: Scalar<S['properties'][K]>
} & {
  [K in keyof S['properties'] as K extends (S['required'][number] ?? never) ? never : K]?: Scalar<S['properties'][K]>
};
```

**要点**：Schema 用 `as const` 保留字面量，工具定义即类型来源（single source of truth）；`required` 决定可选性；工具执行函数用 `Args<typeof schema>` 约束入参，前端回传 `tool_call.arguments` 前再做一次 Zod 校验（模型生成的 JSON 不可信）。

#### 5. 描述 AI Agent 执行过程中的状态机模型，如何用可辨识联合（Discriminated Union）建模状态转换？

**考点**：`status` 判别字段 + 每状态独占字段 + 穷尽 `switch`。

```ts
type AgentState =
  | { status: 'idle' }
  | { status: 'planning'; goal: string }
  | { status: 'tool_calling'; tool: string; args: unknown; callId: string }
  | { status: 'streaming'; text: string; tokens: number }
  | { status: 'reflecting'; feedback: string }
  | { status: 'done'; answer: string; usage: Usage }
  | { status: 'error'; error: { code: string; retryable: boolean } };

function transition(s: AgentState, e: Event): AgentState { /* 显式声明合法迁移 */ }
function render(s: AgentState) {
  switch (s.status) {
    case 'tool_calling': return s.tool;   // 仅此分支可访问 tool
    case 'streaming': return s.text;
    // ...
    default: const _exhaustive: never = s; return _exhaustive;
  }
}
```

**要点**：消灭「`loading` + `error` + `data` 三个布尔量组合出 8 种非法态」的问题；非法迁移在编译期暴露；`never` 穷尽检查让新增状态时所有渲染分支强制更新；与 XState 配合可生成可视化状态图。

#### 6. 在流式响应场景中，如何用泛型区分不同 chunk 类型并保证类型安全？

**考点**：协议帧的可辨识联合 + 泛型流包装。

```ts
type Chunk =
  | { type: 'delta'; text: string; index: number }
  | { type: 'tool_call'; id: string; name: string; args: string } // args 可能逐块到达
  | { type: 'usage'; prompt: number; completion: number }
  | { type: 'done'; finishReason: 'stop' | 'length' | 'tool_calls' }
  | { type: 'error'; code: number; message: string };

async function* stream<T extends Chunk['type']>(src: ReadableStream<Uint8Array>, kinds: T[])
  : AsyncGenerator<Extract<Chunk, { type: T }>> { /* 解析 SSE 帧并 yield */ }
```

**要点**：帧类型以 `type` 判别；`Extract<Chunk, {type: T}>` 让订阅者只拿到关心的帧；`tool_call.args` 是不完整 JSON，必须按字符串累加而非逐块 `JSON.parse`；`done` 分支携带 `finish_reason` 决定是否需要继续发起工具调用轮次。

#### 7. 当 AI 返回的 JSON 内容不确定时，如何用 `unknown` 与类型守卫实现安全的解析与校验？

**参考答案**：`JSON.parse` 的返回类型标注为 `unknown`（TS 默认 `any`，需用包装函数覆盖）；先 `try/catch` 处理语法错误（模型常输出三反引号 json 围栏或未闭合 JSON，需先剥离 code fence、尝试修复截断），再用 Zod `safeParse` 按 schema 校验，失败时把原文 + 错误路径上报并走「纯文本降级」展示。

```ts
const parseModelJSON = <S extends z.ZodTypeAny>(raw: string, schema: S): z.infer<S> | null => {
  const cleaned = raw.replace(/^\x60{3}(?:json)?|\x60{3}$/g, '').trim();
  try { const r = schema.safeParse(JSON.parse(cleaned) as unknown);
        return r.success ? r.data : (report(r.error), null); }
  catch { return null; }  // 截断/非法 JSON → 降级
};
```

**要点**：`unknown` 强制显式校验，杜绝 `any` 穿透；区分「解析失败」与「校验失败」两类可观测事件；对结构化输出优先使用供应商的 `response_format: json_schema`/`structured outputs`，前端仍保留校验。

#### 8. 如何用 `satisfies` 操作符（TS 4.9+）在保留字面量类型推断的同时校验 AI 配置对象？

```ts
type ModelConfig = Record<string, { temperature?: number; maxTokens?: number; stream?: boolean }>;
const CONFIG = {
  gpt: { temperature: 0.7, stream: true },
  claude: { temperature: 0.2 },
} satisfies ModelConfig;   // 校验结构，但不把字面量拓宽
CONFIG.gpt.stream;          // true（字面量类型保留）
type Keys = keyof typeof CONFIG; // 'gpt' | 'claude'
```

**要点**：`: ModelConfig` 注解会抹掉具体键与字面量；`satisfies` 只做约束校验，保留最窄推断；适合模型配置、工具注册表、Prompt 模板表等「既要类型检查又要精确 keyof」的场景；配合 `as const` 可得只读字面量。

#### 9. 请设计一个支持插件扩展的 AI SDK 类型系统，如何用泛型约束与声明合并实现插件方法的类型注入？

**参考答案**：核心 `AIClient<Plugins extends Record<string, Plugin>>`，插件通过 `declare module` 扩展接口（声明合并）或返回 `& PluginMethods<P>` 的交集类型注入方法；`registerPlugin` 用泛型累积插件集合并返回**新类型**的 client。

```ts
interface PluginRegistry {}  // 供声明合并
declare module './sdk' { interface PluginRegistry { vision: VisionPlugin } }

type Methods<P> = { [K in keyof P]: P[K] extends { methods: infer M } ? M : never };
declare class AIClient<P extends Record<string, any> = {}> {
  use<N extends string, M>(name: N, p: { methods: M }): AIClient<P & Record<N, { methods: M }>>;
  readonly plugins: { [K in keyof P]: P[K] extends { methods: infer M } ? M : never };
}
```

**要点**：声明合并适合「全局安装即生效」的插件，泛型累积适合「按实例链式 use」；用 `keyof` 约束插件名防冲突；插件方法的入参/返回也应受核心消息类型约束，避免插件绕过统一鉴权与埋点。

#### 10. 处理多模态输入（文本/图像/音频）时，如何用联合类型与类型谓词设计统一消息接口？

```ts
type ContentPart =
  | { type: 'text'; text: string }
  | { type: 'image_url'; image_url: { url: string; detail?: 'low' | 'high' } }
  | { type: 'input_audio'; input_audio: { data: string; format: 'wav' | 'mp3' } };
interface Message { role: 'user' | 'assistant' | 'tool'; content: string | ContentPart[] }
const isImage = (p: ContentPart): p is Extract<ContentPart, {type:'image_url'}> => p.type === 'image_url';
```

**要点**：OpenAI 风格 content 是 `string | Part[]`，上游统一成 `Part[]` 更利于渲染与校验；图片走 URL 或 base64 需按大小/隐私选择（大文件先上传取 URL）；音频/文件类型都要限制 MIME 与体积；渲染层用判别联合穷尽分支，新增模态时编译期报错提醒。

#### 11. 如何用 `infer` 从 AI 客户端的泛型方法签名中提取并复用返回值类型？

```ts
type Unwrap<T> = T extends Promise<infer R> ? R : T;
type ReplyOf<F> = F extends (...a: any[]) => Promise<infer R> ? R : never;
type Reply = ReplyOf<typeof client.chat>;       // 无需手工维护响应类型
type DeltaOf<F> = F extends (...a: any[]) => AsyncIterable<infer C> ? C : never;
```

**要点**：`infer` 只能用于条件类型的 `extends` 右侧；配合 `Awaited`/`ReturnType`/`Parameters` 组成类型工具层；当 SDK 升级时类型自动跟随，避免「响应类型复制一份」导致的漂移；对分发式联合用 `[T] extends [U]` 抑制分发。

#### 12. 在前端实现 AI 响应缓存层时，如何用类型工具推导缓存值类型？

```ts
type ValueOf<F extends (...a: any) => any> = Awaited<ReturnType<F>>;
class Cache<F extends (...a: any) => any> {
  constructor(private fetcher: F, private ttl = 60_000) {}
  async get(...args: Parameters<F>): Promise<ValueOf<F>> { /* LRU + TTL + 单飞 */ }
}
const cache = new Cache(client.chat);   // get 的入参与返回值与 chat 完全一致
```

**要点**：`Parameters` 复用参数元组做缓存 key 的序列化输入；`Awaited<ReturnType<...>>` 得到解包后的值；流式场景缓存的是「拼接后的完整文本 + usage」，不是每个 chunk；对 `AsyncGenerator` 用 `AsyncGenerator<infer C>` 提取；缓存 key 必须包含模型、temperature、system prompt 版本与业务租户。

#### 13. 描述 AI 应用中的「部分结果」模式，如何用 `Partial`/`Required` 与条件类型表达渐进数据？

```ts
interface CompleteAnswer { text: string; usage: Usage; citations: string[]; finishReason: string }
type Growing<A, Done extends keyof A = never> =
  { status: 'streaming'; data: Partial<A> & Pick<A, 'text'> } |
  { status: 'done'; data: Required<A> };
type OrComplete<T> = T extends { status: 'done' } ? Required<T['data']> : Partial<T['data']>;
```

**要点**：生成中只保证 `text` 存在，其余字段 `?` 且渲染层做空值分支；`done` 时用 `Required<A>` 强制完整；避免用「全字段可选」一个大接口，那会让渲染层到处 `?.` 且无法区分「尚未生成」与「确实没有」；`usage`/`citations` 常在末帧到达，适合用状态联合而非 `Partial` 一把梭。

#### 14. 当 AI 模型支持工具流式调用时，如何定义递归类型描述嵌套的工具调用链？

```ts
type CallNode = {
  id: string; name: string; args: Record<string, unknown>;
  children?: CallNode[];         // 工具内部再触发模型 → 子调用
  result?: { ok: boolean; data?: unknown; error?: string };
};
type Chain = { root: CallNode; depth: number };  // depth 上限在运行时兜底
```

**要点**：递归接口 + 可选 `children` 描述树形调用链；类型层面无法限制深度，须在运行时设 `maxDepth`/`maxCalls`/超时，防止 Agent 死循环；每节点带 `id`（对应 `tool_call_id`）用于结果回填；渲染成可折叠树，方便调试「模型 → 工具 → 模型」的多轮轨迹。

#### 15. 如何用 branding（名义类型/Opaque Type）避免 Token、SessionId、MessageId 等字符串 ID 混用？

```ts
declare const brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [brand]: B };
type SessionId = Brand<string, 'session'>;
type MessageId = Brand<`msg_${string}`, 'message'>;
type Token = Brand<string, 'token'>;
const asSessionId = (s: string) => s as SessionId;   // 只在边界转换
function send(sid: SessionId, msg: MessageId) {}
// send(asToken, asMsg)  // 编译报错
```

**要点**：TS 是结构化类型系统，纯 `string` 别名无法防混用；`unique symbol` 品牌字段只在类型层存在，运行时零开销；在 IO 边界（解析响应、读取 URL）集中做转换，内部逻辑全程使用品牌类型；可与模板字面量结合约束 ID 前缀。

#### 16. 在大型 AI 前端项目中，如何用 Project References 与类型裁剪优化 TS 编译性能？（据上下文补全）

**参考答案**：按「types / sdk / shared / features / app」拆分 tsconfig，`composite: true` + `references` 声明依赖，`tsc -b` 增量构建并复用 `.tsbuildinfo`；把模型 SDK 类型与业务类型隔离，避免单个巨型 `.d.ts` 被所有模块引用；开启 `skipLibCheck`、`incremental`、`isolatedModules`（配合 esbuild/SWC 转译、tsc 只做类型检查），用 `import type` 消除运行时依赖；路径别名与 `include` 精确限定；`tsc --generateTrace` 定位类型展开热点（条件类型/递归类型过深是 AI 项目常见编译炸弹）。

**要点**：AI SDK 的递归/条件类型极易拖慢类型检查，必要时把复杂推导收敛到少数边界文件；CI 缓存 `.tsbuildinfo`；Monorepo 用 `tsc -b --watch` 或 Turborepo 任务缓存。

### 第二章 流式处理与实时通信（25 题，图片可见 1–18）

#### 1. 设计一个支持「断线重连 + 消息去重」的 SSE 客户端，并处理 AI 长文本生成的网络抖动问题（图片附完整示例答案）

**考点**：`EventSource` 的 `lastEventId` 机制、指数退避、心跳检测。

**参考答案**：封装原生 `EventSource`：① 服务端为每个事件分配递增 `id:`；② 客户端持久化 `lastEventId`，重连时通过 `EventSourceInit.lastEventId`（或 URL 参数 `?last_event_id=`）告知服务端续传；③ 监听 `onerror` 关闭连接并按 `retryDelay *= 2` 指数退避重连，收到消息后重置计数与退避；④ 长时间无消息主动发心跳探测/重建连接；⑤ 客户端按 `lastEventId` 丢弃重复帧。

```ts
class InkeSSEClient {
  private eventSource: EventSource | null = null;
  private lastEventId = '';
  private retryCount = 0;
  private maxRetries = 5;
  private retryDelay = 1000;

  connect(url: string) {
    const init: EventSourceInit = {};
    if (this.lastEventId) init.lastEventId = this.lastEventId;
    this.eventSource = new EventSource(url, init);
    this.eventSource.onmessage = (event) => {
      this.retryCount = 0;
      this.retryDelay = 1000;
      if (event.lastEventId) {
        if (event.lastEventId <= this.lastEventId) return; // 去重
        this.lastEventId = event.lastEventId;
      }
      this.onDelta(JSON.parse(event.data));
    };
    this.eventSource.onerror = () => {
      this.eventSource?.close();
      if (this.retryCount < this.maxRetries) {
        setTimeout(() => { this.retryCount++; this.retryDelay *= 2; this.connect(url); }, this.retryDelay);
      }
    };
  }
}
```

**要点**：`EventSource` 原生自带重连与 `Last-Event-ID` 请求头，但不能传自定义 header/POST Body，且无法读取 HTTP 状态码；需要鉴权头或 POST 时改用 `fetch + ReadableStream` 自行实现 SSE；重连续传要求服务端缓存未确认的事件（Redis/内存 ring buffer）；退避要加随机抖动避免雪崩。

#### 2. 如何在前端实现「流式 Markdown 解析器」，在 AI 逐字输出过程中实时渲染标题、列表、代码块，并避免标签截断？（图片附示例答案）

**参考答案**：采用**增量解析 + 状态保持**：维护一个解析器状态（当前块类型、围栏代码块（三反引号）的开关、未闭合的行内标记），每次只把新增 delta 追加到缓冲区，按「完整行」提交给块级解析器，行尾残留的不完整片段留在缓冲区；未闭合的代码块/加粗标记先按纯文本或带 `incomplete` 样式渲染，避免生成半截 HTML 标签。

```ts
class IncrementalMarkdown {
  private buffer = '';
  private fenceOpen = false;
  push(delta: string): string {          // 返回可安全提交的完整行
    this.buffer += delta;
    const lines = this.buffer.split('\n');
    this.buffer = lines.pop() ?? '';     // 最后一行可能不完整
    return lines.map(l => this.renderLine(l)).join('\n');
  }
  private renderLine(line: string) {
    const FENCE = '\x60'.repeat(3);
    if (line.startsWith(FENCE)) { this.fenceOpen = !this.fenceOpen; return this.fenceOpen ? '<pre><code>' : '</code></pre>'; }
    if (this.fenceOpen) return escapeHtml(line);
    return renderInline(line);           // 行内标记只允许在已闭合片段上生效
  }
}
```

**要点**：绝不把原始流式文本直接 `innerHTML`（XSS + 标签截断）；用 marked/markdown-it 时也要按块喂入并缓存 token 状态；渲染前统一 `DOMPurify.sanitize`；代码块语法高亮只在块闭合或节流窗口后执行；DOM 更新合并到 `requestAnimationFrame`。

#### 3. 描述 SSE、WebSocket 与 HTTP 长轮询在 AI 对话场景下的适用边界与性能差异

| 维度 | SSE | WebSocket | 长轮询 |
| --- | --- | --- | --- |
| 方向 | 服务端→客户端单向 | 全双工 | 伪双向 |
| 协议 | HTTP/1.1+ `text/event-stream` | WS/WSS 升级 | 普通 HTTP |
| 断线恢复 | 原生 `Last-Event-ID` | 需自建序号/重放 | 天然幂等 |
| 代理/网关 | 可能被缓冲，需 `X-Accel-Buffering: no` | 部分企业网关不支持 | 兼容最好 |
| 开销 | 1 连接、无帧头开销 | 1 连接、帧头小 | 多次请求头开销 |

**参考答案**：**一问一答的 token 流**首选 SSE（简单、自动重连、可走现有 HTTP 鉴权与 CDN）；需要**客户端主动推送**（工具执行结果、中断信号、语音流上行、多人协同）用 WebSocket；仅在代理阻断前两者时用长轮询兜底。HTTP/2 下 SSE 无连接数瓶颈，HTTP/1.1 需注意同域 6 连接限制。

#### 4. AI 流式返回中途异常（如模型超时）时，如何设计前端降级与重试保证已生成内容不丢失？

**参考答案**：把「已生成文本」视为**已提交状态**，每次 delta 追加到本地 store（内存 + IndexedDB 草稿）；异常分为可续传与不可续传：可续传时携带 `lastEventId`/已接收 token 数请求续写（`continue` 语义或让模型基于已生成文本续写），不可续传时保留草稿并提供「继续生成」按钮，由用户显式触发，避免自动重试产生重复计费与内容拼接错乱。重试统一走指数退避 + 幂等键（`requestId`），并在 UI 上标注「网络中断，已恢复/已保留 N 字」。降级链：主模型 → 备用模型 → 缓存相似答案 → 静态提示。

#### 5. 如何用 `ReadableStream` 与 `TextDecoder` 手动解析 OpenAI 兼容的 SSE 数据帧？

```ts
async function* parseSSE(res: Response) {
  const reader = res.body!.getReader();
  const decoder = new TextDecoder('utf-8');   // 必须 stream: true 处理跨块多字节
  let buf = '';
  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buf += decoder.decode(value, { stream: true });
      let i: number;
      while ((i = buf.indexOf('\n\n')) >= 0) {
        const frame = buf.slice(0, i); buf = buf.slice(i + 2);
        const data = frame.split('\n').filter(l => l.startsWith('data:')).map(l => l.slice(5).trim()).join('\n');
        if (data && data !== '[DONE]') yield JSON.parse(data);
        else if (data === '[DONE]') return;
      }
    }
  } finally { reader.releaseLock(); }
}
```

**要点**：帧以空行分隔，可能含多行 `data:`、`event:`、`id:`；`TextDecoder({stream:true})` 解决中文/emoji 被 TCP 分包切断；`finally` 里 `reader.cancel()` 配合 `AbortController`；注意代理把 `\n\n` 改为 `\r\n\r\n` 的兼容。

#### 6. 流式输出中如何实现「打字机效果」与渲染帧率的平衡，避免高频 DOM 更新导致掉帧？

**参考答案**：模型 token 到达速率可能 50–150 token/s，逐 token `setState` 必然掉帧。做法：网络层只往**字符串缓冲区**追加（不触发渲染），渲染层用 `requestAnimationFrame` 每帧最多取一次缓冲并按「时间预算」消费（如每帧最多追加 N 个字符，或按 `elapsed × 目标字速` 计算），空闲时用 `setTimeout` 补齐；DOM 只更新最后一个文本节点（`textContent += chunk`）而非重渲染整棵消息树；高亮/复杂 Markdown 用节流（100–200ms）单独调度。核心是**把到达速率与渲染速率解耦**，并在结束时 flush 全部缓冲防止残字。

#### 7. 请用 `AbortController` 设计一个可随时中断 AI 生成、并清理所有相关资源的方案

```ts
const ac = new AbortController();
const stop = () => ac.abort(new DOMException('user stopped', 'AbortError'));
try {
  const res = await fetch('/api/chat', { method: 'POST', body, signal: ac.signal });
  for await (const chunk of parseSSE(res)) {
    if (ac.signal.aborted) break;
    append(chunk);
  }
} catch (e) {
  if (!(e instanceof DOMException && e.name === 'AbortError')) report(e);
} finally {
  reader?.cancel(); clearInterval(timer); unsubscribe(); markMessage('stopped');
}
```

**要点**：`signal` 传给 `fetch` 才能真正在网络上取消（否则只是停止读取，服务端仍在烧 token）；服务端需监听断开并中止模型调用；同一会话的重连定时器、Worker、订阅、事件监听统一在 `finally` 清理；中断后把消息标为 `stopped` 并持久化已生成部分，同时上报 `stop_reason=user_abort` 用于成本核算。

#### 8. 当 SSE 连接被企业网关/代理缓冲时，前端可以做哪些检测与规避？

**参考答案**：检测——首字节时间（TTFB）显著大于服务端生成时间、或数据成批到达（一次收到几十行 `data:`）即为缓冲征兆，用 `performance` 埋点 + 服务端 `X-Generate-Start` 头对比。规避：① 服务端设置 `Content-Type: text/event-stream`、`Cache-Control: no-cache, no-transform`、`X-Accel-Buffering: no`（Nginx）、关闭 gzip/压缩中间件；② 首帧立即发送注释心跳 `: connected\n\n` 冲开缓冲；③ 定期发 `: ping\n\n` 注释帧；④ 必要时改用 WebSocket 或 `fetch` 流；⑤ 客户端对成批到达的帧按时间戳平滑投递，恢复打字机观感。

#### 9. 如何实现 AI 流式响应的「背压（Backpressure）」控制，避免网络快、渲染慢时内存暴涨？

**参考答案**：优先用 `ReadableStream` 的**拉取式**消费（`reader.read()` 由渲染循环驱动，天然背压：`await` 未返回时底层不会无限预取）；自建缓冲区时设置 `highWaterMark`，超过阈值暂停读取（`reader.read()` 挂起）、低于 `lowWaterMark` 恢复；Worker 与主线程之间用 `MessageChannel` + 确认序号做流控；最坏情况丢弃中间态（只保留字符串累积 + 关键信息），并监控 `performance.memory.usedJSHeapSize`。不要用 `onmessage` 无脑 push 到数组再 `Promise.all` 处理。

#### 10. 描述 `EventSource` 的 `lastEventId` 机制与服务端续传协议如何配合设计

**参考答案**：服务端每帧输出 `id: <单调递增序号/游标>\n` + `data: ...\n\n`；浏览器重连时自动带 `Last-Event-ID` 请求头，也可在 URL 显式带 `last_event_id`（`EventSourceInit.lastEventId` 用于自定义实现）；服务端按 `sessionId + lastEventId` 从短期缓存（Redis list / 环形缓冲，TTL 与最长生成时间匹配）重放未接收事件，然后继续推送实时帧；客户端仍需按 id 去重（网络层可能重复交付）。若续传窗口已过期，返回明确事件 `event: expired` 让前端走「重新生成/保留草稿」，而不是静默从中间开始导致文本错乱。

#### 11. 多标签页场景下如何避免同一 AI 会话被重复建立多条 SSE 连接？

**参考答案**：三选一或组合：① **Web Locks API** `navigator.locks.request('sse:'+sessionId, ...)` 让只有一个标签持锁建立连接，其余标签通过 **BroadcastChannel** 接收 delta 广播；② **SharedWorker** 中集中维护连接，所有标签页 `port` 订阅；③ `localStorage` 租约 + 心跳做降级。要点：广播消息带 `messageId + seq` 做去重与顺序校正；持锁标签崩溃时锁自动释放，其他标签竞争接管并重连；UI 状态仍各标签独立，只有网络层共享。

#### 12. 如何用 WebSocket 实现 AI 工具调用的双向交互？

**参考答案**：定义帧协议 `{type, sessionId, seq, payload}`，类型含 `user_message` / `delta` / `tool_request` / `tool_result` / `interrupt` / `ping`。客户端收到 `tool_request` 后在前端沙箱/受控白名单内执行工具（或调用业务 API），再发 `tool_result{ callId, result }`，服务端驱动模型继续生成并回推 `delta`。要点：`callId` 关联请求与结果、超时与重试、工具白名单与参数校验（模型输出不可信）、断线时按 `seq` 补齐、心跳 + 应用层 ACK；敏感工具必须服务端执行，前端只做展示型工具。

#### 13. AI 返回内容包含结构化事件（thinking / tool_call / answer）时，如何设计前端的事件分帧与分发机制？

**参考答案**：协议层统一事件信封 `{event, id, data, seq}`，解析层把 SSE `event:` 字段或 JSON `type` 映射为枚举；用一个 **EventBus / reducer** 按 `event` 分发到不同处理通道：`thinking` → 可折叠思考区、`tool_call` → 工具状态机、`answer.delta` → 文本缓冲、`usage` → 成本面板、`error` → 降级。要点：每类事件独立节流策略（thinking 可低频、answer 需高频）；跨事件的顺序用 `seq` 校验；新增事件类型默认忽略并上报，保证向前兼容；UI 状态由事件流驱动，天然支持事件溯源与回放。

#### 14. 请设计一个流式响应的「增量 diff」渲染方案，只更新变化的 DOM 节点

**参考答案**：把消息拆成**稳定 key 的块列表**（段落/代码块/列表项），增量解析产生 `blocks: {id, type, content}[]`；仅在块尾追加时 `textContent += delta`（O(1)，不触碰虚拟 DOM），块类型变化时才做一次 keyed diff 增删/替换节点；代码块内容用 `<code>` 文本节点增量写，闭合后再触发高亮。虚拟列表场景下只渲染可视区块，配合 `ResizeObserver` 更新高度缓存。要点：以「块 id + 块内偏移」作为最小更新单位，避免每 token 做整棵 Markdown AST diff；`requestAnimationFrame` 合并同一帧内的多次更新。

#### 15. 如何处理 SSE 数据帧中多字节 UTF-8 字符被切断的问题？

**参考答案**：`TextDecoder` 必须以**流模式**解码：`decoder.decode(chunk, { stream: true })`，它会保留末尾不完整的字节序列到下次调用；结束时 `decoder.decode()` 冲刷。禁止对每个 chunk 单独 `new TextDecoder().decode(chunk)`（中文会变 ` replacement char`）；若自行按行切帧，要先在**字节层**累积再按 `\n\n` 切，切完的字符串才交给 JSON.parse；对 emoji/组合字符的显示截断（渲染层）用 `Intl.Segmenter` 按 grapheme 切分，避免半个 emoji。

#### 16. 移动端弱网下如何自适应调整 AI 流式输出的缓冲策略与心跳间隔？

**参考答案**：用 `navigator.connection.effectiveType`/`downlink`/`rtt` 与实时测得的 token 到达速率做分级：弱网下增大缓冲窗口（降低渲染频率，如 8→16 帧一批）、延长心跳/超时阈值（避免误判断线）、放宽指数退避上限、优先纯文本渲染（关闭代码高亮与动画）；切后台时用 `visibilitychange` 暂停 UI 消费但继续缓冲/由服务端续传，回前台一次性 flush；同时上报 `network_quality` 与中断率作为调优依据。

#### 17. 如何用 Web Workers 将流式数据的解析/解码移出主线程并保持 UI 流畅？

**参考答案**：Worker 内完成 `fetch`（或接收主线程 transfer 的 `ReadableStream`）、`TextDecoder` 解码、SSE 分帧、JSON.parse、Markdown 分块；通过 `postMessage` 以**节流批次**把结构化块发给主线程，或直接 `postMessage(..., [buffer])` 转移 ArrayBuffer 避免拷贝；主线程只做 DOM 更新。要点：`AbortController` 信号不能直接传 Worker，用消息 `stop` + Worker 内 controller；背压由主线程回 `ack(seq)` 控制；Worker 中不能访问 DOM/localStorage，日志与错误需回传；小项目优先 `requestIdleCallback` 分片，避免 Worker 通信开销反而更大。

#### 18. 描述一次完整的 AI 流式请求从发起到结束的生命周期，以及各阶段可观测指标（据上下文补全）

**参考答案**：`组装上下文 → 发起请求 → TTFB/首帧 → 逐帧解码分派 → 渲染提交 → done/usage → 状态落库与资源清理`，异常路径分叉为 `重连续传 / 用户中断 / 模型错误 / 降级`。指标：**TTFB**（首字节延迟，反映排队与冷启动）、**首 token 时间 TTFT**、**token/s 与帧到达间隔 P95**、**端到端完成时长**、**渲染帧率/长任务数**、**重连次数与续传成功率**、**中断率/错误码分布**、**prompt/completion token 与成本**。用同一 `traceId` 贯穿前端埋点、BFF 与模型网关，才能定位「慢在模型还是慢在前端渲染」。

### 第三章 前端状态管理与数据流（21 题，图片可见 1–18）

#### 1. 复杂 AI 对话应用如何设计状态分层，并选择 Pinia / Zustand / React Query？（图片附示例答案）

**参考答案**：分三层——**服务端状态**（会话列表、历史消息、模型配置）交给请求库（TanStack Query / VueQuery / SWR），负责缓存、失效、分页、重试；**会话领域状态**（当前消息流、生成状态、工具调用状态）交给轻量 store（Zustand/Pinia）用 reducer/状态机管理；**纯 UI 状态**（输入框、面板开合、滚动位置）就近组件内或原子化状态。核心原则：一份数据只有一个 owner，流式 delta 是「对服务端状态的增量补丁」，不能同时写两份。

**要点**：以 `messageId` 为主键做归一化存储（entities + id 列表），避免嵌套数组深拷贝；跨层通过 selector/订阅连接，禁止把整个 store 塞进 props；生成中的消息是「本地乐观态」，`done`/`usage` 帧到达后与服务端快照对账。

#### 2. 「乐观更新（Optimistic UI）」在 AI 消息发送中的实现与回滚策略

**参考答案**：发送前生成 `clientMessageId`（UUID），立即插入一条 `status: 'pending'` 的用户消息与 `status: 'streaming'` 的占位回复，滚动到底并禁用重复提交；请求成功后用服务端 `messageId` 替换临时 id（reconciliation）；失败/中断时按错误类型处理：网络失败保留草稿并提供「重试」，参数/鉴权失败回滚（移除占位消息并恢复输入框内容），用户中断则把占位消息标为 `stopped` 保留已生成文本。

**要点**：所有后续操作用 `clientMessageId` 关联，避免 id 替换后事件错配；重试必须带幂等键，防止服务端重复创建消息与重复计费；回滚要同时清理计时器、订阅与 IndexedDB 草稿，防止「幽灵消息」。

#### 3. 多个 AI Agent 并行输出时，如何避免并发写入同一会话状态导致的数据竞态？

**参考答案**：写操作统一走**单一 reducer/事务队列**，每条 delta 带 `{agentId, messageId, seq}`，reducer 幂等且按 seq 去重/排序；不同 Agent 写入不同消息实体（按 `messageId` 分片），最后在渲染层按时间线合并；用 `Web Locks`/store 内串行队列把并发写串行化；禁止 `setState(prev => ({...prev, text: prev.text + delta}))` 这类基于闭包旧值的散落写入（React 批处理下会丢更新）。

**要点**：把「并发」建模为事件流而非共享可变对象；`structuredClone`/Immer 保证不可变；必要时用事件溯源重建最终态；对共享资源（滚动位置、焦点）显式定义优先级。

#### 4. 如何用有限状态机（XState / 自建 FSM）管理 AI 对话生命周期？

**参考答案**：状态 `idle → submitting → streaming → tool_executing → reflecting? → done | error | stopped`，事件 `SUBMIT / FIRST_TOKEN / DELTA / TOOL_REQUEST / TOOL_RESULT / DONE / ERROR / ABORT / RETRY`，用显式迁移表约束合法转换；每状态绑定副作用（进入 `streaming` 建立连接，退出时 abort；`tool_executing` 启动超时守护），`done`/`error` 为终态。XState 的 `invoke`/`after`/`guard` 可直接表达超时重试与守卫条件。

**要点**：杜绝 `isLoading/isStreaming/hasError` 多布尔量组合出的非法态；状态可序列化，便于回放调试与埋点；「停止后再生成」「工具调用后继续流式」这类复杂流程用分层/并行状态表达。

#### 5. 流式更新中如何设计不可变状态结构以避免整棵组件树重渲染？

**参考答案**：归一化 + 细粒度订阅：消息存 `byId` 字典 + `order` id 数组，组件按 `id` 用 selector 订阅单条消息；delta 只替换对应实体的 `text`（Immer 结构共享，未变实体引用不变）；配合 `React.memo`/`v-memo`、`useSyncExternalStore` 或信号（signal）机制；把高频文本节点移出框架渲染（ref + `textContent`）可彻底绕开 diff。要点：不要在根 store 里存「当前完整会话文本」并在根组件订阅；滚动容器与消息列表分离订阅。

#### 6. 请设计一个支持「撤销/重做」的 AI Prompt 编辑器状态模型

**参考答案**：用命令模式/事件溯源：维护 `past: Snapshot[]`、`present`、`future: Snapshot[]`，每次编辑产生一个 patch（而非整份文本快照，长文本用 Immer `produceWithPatches` 的 patches/inversePatches），合并 300–500ms 内的连续输入为一个撤销单元；`undo = apply(inversePatches)`、`redo = apply(patches)`；栈设上限并持久化到 IndexedDB。要点：变量占位符、附件、模型参数也应纳入快照；「AI 帮你改写 Prompt」作为一条可撤销命令；编辑与发送/生成状态解耦，避免撤销误回滚会话消息。

#### 7. 如何用 selector 与结构共享优化大体积消息列表的订阅粒度？

**参考答案**：selector 只返回渲染所需的最小派生值（如 `state.byId[id].text`），配合 `useSyncExternalStore(subscribe, getSnapshot)` 或 reselect 的 memoized selector 保证**引用稳定**；集合类 selector 返回 id 数组并用结构共享（未变元素保持旧引用），避免 `map/filter` 每帧生成新数组触发重渲染；对 `tokenCount`、`cost` 等派生量做 memo 缓存，只在 `usage`/`text` 变化时失效。要点：selector 内不做昂贵计算、不返回新对象字面量；`shallowEqual`/自定义 equality 明确比较策略。

#### 8. AI 响应需跨页面/跨标签页共享时，如何设计持久化与同步方案？

**参考答案**：**IndexedDB** 存消息实体与草稿（容量大、结构化、可索引 `sessionId + seq`），内存 store 作为工作集；跨标签用 **BroadcastChannel** 广播增量事件（带 `seq`/`origin` 去重），或 **SharedWorker** 集中持有连接与写入；`storage` 事件作降级。要点：单一写入者（Web Locks）避免双写冲突；`seq` 单调递增 + 幂等 apply 保证乱序/重复广播下最终一致；敏感内容加密或设置 TTL 清理；页面加载时先从 IDB 恢复快照再订阅增量。

#### 9. 描述 SSR/SSG 场景下 AI 会话状态的水合（hydration）陷阱与规避

**参考答案**：陷阱——服务端渲染的历史消息与客户端本地草稿不一致导致 hydration mismatch；把 `Date.now()`/`Math.random()`、模型流式内容放进首屏 HTML；在服务端组件里访问 `localStorage`/`window`；hydration 期间建立 SSE 造成重复请求。规避：服务端只输出**确定性快照**（带服务端时间戳与版本号），客户端水合后再从 IDB 合并草稿与订阅流；动态内容用 `client-only`/`onMounted` 边界隔离；用 `useSyncExternalStore` 的 `getServerSnapshot` 提供一致初值；配合流式 HTML（React `renderToPipeableStream`/Nuxt）时把首屏文本与后续 token 明确分段。

#### 10. 如何用「事件溯源（Event Sourcing）」重建 AI 对话历史并支持回放调试？

**参考答案**：把一切变化记为不可变事件（`MessageAdded`、`DeltaAppended`、`ToolRequested`、`ToolResultReceived`、`UsageReported`、`Aborted`），`reduce(events)` 得到当前视图；定期做 snapshot 加速重建；按 `seq`/时间戳可回放任意时刻状态，配合 devtools 时间旅行定位「哪一帧导致 Markdown 渲染错乱/消息重复」。要点：事件需幂等且带 `traceId`；`DeltaAppended` 高频，落库时批量合并为 `TextCommitted`；回放时禁用副作用（不再发请求），只重放状态；与埋点体系共用事件格式可同时得到可观测性。

#### 11. Pinia/Vuex 中如何为流式 token 更新设计批量提交与节流策略？

**参考答案**：网络层写入字符串缓冲，用 `requestAnimationFrame` 或 `setTimeout(16–50ms)` 合并为一次 `store.$patch`/commit；对超长文本只更新 `text` 字段，配合 `shallowRef`/`markRaw` 避免深层响应式代理开销（Vue 中尤其重要，大字符串被响应式包装会显著变慢）；`done` 时强制 flush 并提交 `usage`。要点：节流间隔按设备能力自适应；用户「停止」时先 flush 再提交终态；避免每个 token 触发 devtools 录制与持久化写入（IDB 写入按 1s 或块粒度）。

#### 12. 如何处理「取消/中断」状态与副作用清理？

**参考答案**：中断是**一等状态**（`stopped`），而不是简单 `loading=false`。统一 `AbortController` 注册中心：请求、SSE/WS、Web Worker、定时器、订阅、重连退避都在 `onAbort` 中清理；状态机从 `streaming` 迁移到 `stopped` 时执行 `exit` 副作用；保留已生成文本与部分 usage，标注中断位置；服务端通过连接断开/`abort` 接口停止模型推理以省钱。要点：防止「取消后旧流 delta 仍到达」——连接层丢弃 `aborted` 之后的帧，或用 `generation` 版本号校验事件归属。

#### 13. 请设计一个前端侧的消息缓存与分页加载（虚拟列表 + 增量拉取）方案

**参考答案**：按 `sessionId` 分页（`cursor = beforeSeq`，倒序拉历史，每页 20–50 条），IDB 持久化已拉取页与游标；虚拟列表以**测量高度缓存 + 预估高度**处理不定高消息，滚动到顶部阈值触发下一页并在插入后补偿 `scrollTop`（anchored scrolling）；流式新增时若用户贴底则自动跟随，否则显示「有新内容」提示。要点：分页与实时流共用同一归一化 store；高度缓存随窗口 resize/内容变化失效；避免一次性 `slice` 生成巨型数组。

#### 14. 如何建模「工具调用中」这类中间态，使 UI 与后端协议保持一致？

**参考答案**：消息内嵌 `steps: ToolStep[]`，每步 `{callId, name, args(渐进解析), status: 'parsing'|'running'|'success'|'failed', startedAt, result}`，与 `tool_call` / `tool_result` 帧一一映射；消息级状态由 steps 派生（有 running → `tool_executing`）。要点：`args` 在流式期间是不完整 JSON，展示为「正在解析参数」而非报错；超时与失败是独立终态并支持单步重试；协议新增字段走 `unknown` + 兜底渲染；UI 用可折叠时间线展示，与后端 trace 用同一 `callId`。

#### 15. 描述派生状态（token 计数、成本估算）的计算策略与缓存

**参考答案**：token 计数用近似估算（中文约 1–1.5 字/token，英文 ~4 字符/token）或本地 tokenizer（tiktoken WASM，按需懒加载）；成本 = `promptTokens × 单价 + completionTokens × 单价`，价目表按模型版本配置化；只在 `text` 块提交/`usage` 帧到达时重算，用 `computed`/`useMemo`/reselect 缓存，避免每 token 全量统计。要点：估算值标注「约」，最终以服务端 `usage` 为准并对账；价目表带生效日期，模型切换时重算；把成本作为可观测指标上报。

#### 16. 如何避免 AI 配置（模型、温度、system prompt）与会话状态耦合导致的状态污染？

**参考答案**：配置放独立 `configStore`（或按 `sessionId` 快照），**发送消息时把配置快照冻结进请求**（`configSnapshot`），之后配置修改不影响进行中的生成与新消息的展示；会话状态只保存「这条消息用了哪个配置版本」，而不是引用可变配置对象；多会话各自持有配置覆盖层（defaults → workspace → session）。要点：防止「生成到一半用户切模型 → 已生成内容被错误归属」；配置变更用显式事件与迁移函数；敏感 system prompt 不落本地持久化。

#### 17. 多模型切换时如何设计状态迁移与不兼容数据的规范化？

**参考答案**：定义 `schemaVersion` 与 `normalize(raw, version)` 迁移链（v1 只文本 → v2 parts 数组 → v3 增加 tool_calls），在数据**读边界**统一规范化；消息实体记录 `model` 与 `provider`，切换时新建生成轮次而非复用旧消息；不兼容字段（如某供应商独有 `thinking` 块）放 `extensions` 并由渲染层按能力协商降级。要点：迁移纯函数、可测试、幂等；旧数据不回写破坏历史；能力表（supportsTools/streaming/vision）驱动 UI 可用项，而非硬编码模型名。

#### 18. 请给出一套 AI 前端状态的可观测与调试方案（据上下文补全）

**参考答案**：① 事件流即日志：所有 store 变更记录 `{seq, event, payload, traceId, t}`，可导出 JSON 回放；② devtools 集成（Redux DevTools / Vue DevTools / XState Inspector）实现时间旅行；③ 关键不变量断言（seq 单调、无重复 messageId、状态机合法迁移）在开发环境报警；④ 与 Sentry breadcrumbs 打通，异常时附带最近 N 条状态事件（脱敏后）；⑤ 面板展示当前状态机、缓冲长度、重连次数、token/s。要点：日志默认采样 + 脱敏，避免把用户输入/Prompt 全量上报。

### 第四章 性能优化与渲染（20 题，图片可见 1–19）

#### 1. AI 对话界面在长会话（上千条消息）下卡顿，请给出完整渲染性能优化方案（图片附示例答案）

**参考答案**：按「数据 → 订阅 → 渲染 → 内存」四层治理：① 数据归一化 + 分页/窗口化，只保留可视区附近实体在活跃 store；② 细粒度 selector/信号订阅，delta 只改单条实体的文本，避免根组件重渲染；③ **虚拟列表**只渲染可见节点，配合高度缓存与锚定滚动；④ 高频 token 合并到 `requestAnimationFrame`，Markdown 分块增量解析，代码块闭合后才高亮；⑤ 卸载不可见消息的监听器、取消图片/高亮等异步任务，控制 IDB 写入频率；⑥ 用 `content-visibility: auto` / `contain` 隔离布局与绘制，Performance 面板 + Long Task API 建立基线。

**要点**：先量化（LCP/INP/CLS、长任务、堆内存）再优化；典型瓶颈顺序是「全量 re-render > 全量 Markdown 解析/高亮 > DOM 节点数 > 布局偏移」；优化后需回归验证打字机观感与滚动跟随不被破坏。

#### 2. 如何用虚拟列表处理不定高、且流式增长的消息节点？

**参考答案**：维护 `heights: Map<id, number>` + 前缀和/树状数组定位偏移，`ResizeObserver` 实测后回填高度并修正总高度；未测量项用「按字数/类型的预估高度」，测量后增量补偿；流式增长时最后一条高度持续变化，用「锚定到末端 + 只在用户贴底时自动滚动」避免抖动；插入历史页时在头部补偿 `scrollTop`。可用 `react-virtuoso`/`vue-virtual-scroller` 的 `followOutput` 与 `increaseViewportBy` 能力。

**要点**：不定高的关键是「实测 + 预估 + 偏移补偿」三件套；避免在滚动回调里同步读取 `offsetTop`（强制布局）；图片/代码块异步加载完成也要触发高度重测。

#### 3. 流式 token 高频到达时如何合并更新避免频繁重排？

**参考答案**：网络层写字符串缓冲，渲染层以 `requestAnimationFrame`（≈16.7ms）为周期最多提交一次；同一帧内多次 delta 合并成一次 `textContent += chunk`；读写分离，禁止在更新循环里读取 `offsetHeight`/`getBoundingClientRect`（layout thrashing）；滚动跟随放到 `rAF` 的写阶段统一处理；长任务用 `scheduler.postTask`/`requestIdleCallback` 拆片。要点：把「每帧最多一次 DOM 写」作为硬约束；结束时 flush 缓冲；用 `performance.mark` 验证每帧耗时。

#### 4. 请设计 Markdown / 代码高亮的增量渲染方案，避免每次 token 全量解析

**参考答案**：按**块**增量解析（见第二章 2 题），只解析新增的完整行，已闭合块缓存渲染结果 (HTML/VDOM)；行内标记仅作用于已闭合片段；代码围栏内不做 Markdown 解析，闭合或节流 150ms 后调用 Shiki/Prism 高亮一次，高亮结果缓存到块 id；高亮计算放 Worker 或 `requestIdleCallback`。要点：避免把整段累积文本反复喂给 `marked.parse()`（O(n²)）；对 `innerHTML` 结果统一 DOMPurify；块 id 用「消息 id + 块序号」保持稳定，防止 key 变化导致重建。

#### 5. 大体积 AI 响应文本下，如何用 Web Worker + 分片渲染减轻主线程压力？

**参考答案**：Worker 负责解码、SSE 分帧、JSON.parse、Markdown 分块、token 统计甚至 Shiki 高亮（结果以 token 数组回传）；主线程按 `requestIdleCallback`/时间片（每片 ≤ 4–8ms）逐个挂载块，保证 INP；`OffscreenCanvas` 适用于把图表/可视化绘制移出主线程（AI 生成图表场景），普通文本不必用 Canvas。要点：传输用 `Transferable`/结构化批次，带 seq 做顺序校正；Worker 不可操作 DOM，安全净化仍在主线程入库前执行；监控主线程长任务数验证收益。

#### 6. 如何度量并优化 AI 应用的 INP / LCP / CLS，尤其是流式内容导致的布局偏移？

**参考答案**：用 `web-vitals` 采集真实用户指标（RUM）并与实验室 Lighthouse/Performance 面板互补。LCP：首屏骨架与历史消息优先、AI SDK/字体懒加载、`fetchpriority`；INP：减少长任务、事件回调内不做同步解析/高亮、批处理 delta；CLS：给消息容器/代码块/图片预留 `min-height`/`aspect-ratio`，流式新增内容**追加到容器底部**且自动滚动只改变 `scrollTop`（不改变布局），用 `overflow-anchor` 或显式滚动锚定，字体 `font-display: swap` + 尺寸兜底。要点：把「打字机导致的持续布局变化」与 CLS 区分——容器尺寸稳定时追加文本不计入 CLS，但会触发重排，仍须用 rAF 批处理。

#### 7. `content-visibility`、`contain` 在长消息列表中的应用与坑

**参考答案**：`content-visibility: auto` + `contain-intrinsic-size: auto 120px` 让视口外消息跳过布局/绘制，显著提升长列表首次渲染；`contain: layout paint style` 隔离单条消息的重排影响范围。坑：`contain-intrinsic-size` 估值不准会导致滚动条跳动/虚拟列表高度错算；视口外内容不参与 `Ctrl+F`/可访问性树的部分实现；与依赖实际高度的测量逻辑、`position: sticky`、`IntersectionObserver` 交互需验证；展开/折叠代码块后要触发重新测量。要点：与虚拟列表二选一或谨慎叠加，先实测收益。

#### 8. 如何为 AI 生成的代码块设计按需高亮与懒加载？

**参考答案**：语法高亮词库/语言包按 `import()` 动态加载（按代码块语言去重后再加载一次），首屏不强依赖；高亮调度在代码块闭合或空闲时执行，结果按 `language + hash(content)` 缓存；超长代码（> N 行）只高亮可视区或降级为纯文本 + 折叠；Shiki/WASM 放 Worker 或 CDN 缓存。要点：高亮是 AI 对话界面最常见的长任务来源；避免每 token 重跑高亮；加载失败降级为 `<pre><code>` 不影响主流程。

#### 9. 首屏加载 AI 应用时的资源优先级与代码分割策略

**参考答案**：首屏关键路径只含框架运行时 + 会话壳 + 输入区 + 已有历史消息；Markdown 解析器、语法高亮词库、模型 SDK（若纯前端调用）、图表库、编辑器、多模态预览按路由/交互 `import()` 懒加载并用 `<link rel="modulepreload">`/`prefetch` 在空闲或 hover 时预热；配置 `manualChunks` 把高频变动的业务代码与稳定 vendor 分离，配合内容哈希长效缓存；字体、图标子集化。要点：用 RUM 的 LCP 元素反推优先级，而非凭直觉；懒加载要有 skeleton 与失败兜底，避免交互时白屏。

#### 10. 如何用缓存（HTTP 缓存、IndexedDB、内存 LRU）避免重复模型请求与解析开销？

**参考答案**：三级缓存——内存 LRU（当前会话的解析结果/高亮结果/消息实体）、IndexedDB（历史消息、草稿、稳定问答）、HTTP/CDN 缓存（静态资源与可缓存的配置/价目表）。**模型请求缓存需谨慎**：key 必须包含 `prompt hash + model + temperature + tools + system prompt 版本 + 租户`，且只对确定性/低温度与幂等场景启用，设置 TTL 与「不缓存」开关；解析/高亮结果缓存用 `hash(content)`。要点：缓存命中需上报节省的 token/成本；用户主动「重新生成」必须绕过缓存；敏感内容不落持久化缓存或加密 + TTL。

#### 11. AI 返回大量图表/表格数据时如何做数据分片与渐进式可视化渲染？

**参考答案**：把结构化数据解析放 Worker，按 `requestIdleCallback` 分批（如每批 500 行）提交到 store，先渲染表头 + 首批数据让首帧可见，后续批次追加；图表用抽样/聚合（LTTB 降采样）后再绘制，超过阈值切换 Canvas/WebGL 而非 SVG；`OffscreenCanvas` 或图表库 worker 模式移出主线程；提供「加载中/已加载 N 行」与取消。要点：避免一次性 JSON.parse 巨型数组造成长任务；大数据不做全量响应式代理（`markRaw`/`shallowRef`）；分页/虚拟表格与数据分片配合。

#### 12. 请给出避免流式渲染中强制同步布局（layout thrashing）的具体做法

**参考答案**：严格「先读后写、读写分离」：一轮 `rAF` 中先集中读取需要的几何信息（或直接用缓存的高度值），再统一写 DOM；用 `ResizeObserver` 替代轮询读取 `offsetHeight`；把滚动跟随改为 `scrollTop = scrollHeight` 的纯写操作（不先读 `clientHeight` 时用缓存值）；用 CSS transform/opacity 做动画（不触发布局）；`FastDom` 式队列或框架的批处理机制统一调度；用 Performance 面板的「Layout」紫色条与 `Forced reflow` 警告验证。

#### 13. 如何在低性能设备上做自适应降级？

**参考答案**：按 `navigator.hardwareConcurrency`、`deviceMemory`、实时帧率/长任务数分级：低档设备关闭打字机动画（改为整块追加）、降低渲染批次频率、关闭语法高亮/用纯文本、禁用阴影与模糊、减少虚拟列表缓冲区、降低图片 `detail`；提供手动「省电/流畅模式」开关。要点：降级策略应是**能力协商表**而非散落 if；降级不影响数据正确性与可复制性；上报降级命中率评估体验损失。

#### 14. 描述 AI 前端中内存泄漏的常见来源与排查方法

**参考答案**：常见来源——未关闭的 `EventSource`/WebSocket 与未 `abort` 的 `fetch`、残留 `setTimeout`/重连退避、未 `removeEventListener`/未断开 `BroadcastChannel`、Worker 与 `MessagePort` 未 `terminate`、无上限的消息/事件数组与单调递增的缓存 Map、闭包持有大字符串、Detached DOM 节点、Blob URL 未 `revokeObjectURL`。排查：Chrome DevTools Memory → Heap snapshot 对比（生成前后三次）、Allocation instrumentation 看增长对象、`performance.memory` 趋势、`queryObjects`/retaining path 找引用链。要点：所有订阅/连接统一注册到 `AbortSignal` 或 `Disposable` 并在 `finally`/组件卸载清理；缓存设 TTL 与容量上限。

#### 15. 如何用 Performance API / Long Task API 建立流式渲染的性能基线？

**参考答案**：`PerformanceObserver({entryTypes:['longtask','layout-shift','event','largest-contentful-paint','long-animation-frame']})` 采集长任务时长、LoAF（可归因到具体脚本）、CLS、INP；`performance.mark/measure` 埋点关键阶段（首帧、每批 delta 处理、Markdown 解析、高亮）；自定义指标 TTFT、token/s、每帧 DOM 写次数、缓冲长度、堆内存；按设备档位与会话长度分桶看 P50/P95，设回归阈值接入 CI（Lighthouse CI / 自动化 trace）。要点：基线要区分「空闲」与「生成中」，并在真实长会话（>500 条消息）场景下测量。

#### 16. 请设计一个「渲染预算」机制，在保证打字机观感的前提下控制每秒 DOM 操作次数

**参考答案**：定义预算（如每帧 ≤1 次 DOM 写、每帧 JS ≤ 8ms、每秒 ≤ 60 次提交），调度器按预算从缓冲消费字符：缓冲积压时提高单批字符数（追赶），缓冲空时按目标字速匀速投放；连续超预算则自动降级（关闭高亮/动画、加大批大小）；`done` 时 flush 全部并校正内容一致性。要点：预算与「背压」联动，积压上限防止内存膨胀；用 `scheduler.postTask({priority})` 区分关键渲染与非关键后处理；以 INP/长任务指标闭环调参。

#### 17. 图片/文件等多模态输入的预览与上传如何避免阻塞主线程？

**参考答案**：`URL.createObjectURL` 生成预览（用完 `revokeObjectURL`），缩略图用 `createImageBitmap(blob, {resizeWidth})` 在 Worker + `OffscreenCanvas` 生成；上传用分片 + `fetch`/XHR 进度回调，或 Web Worker 内上传；大文件先 `File.slice()` 分块并计算 hash 做秒传/断点续传；`accept`/MIME/尺寸校验在选文件后立即执行。要点：禁止 `FileReader.readAsDataURL` 读大文件到主线程字符串（内存翻倍）；预览列表虚拟化；上传与生成请求解耦，允许边传边输入。

#### 18. SSR + 流式 HTML（React Streaming / Nuxt）在 AI 内容场景的取舍

**参考答案**：收益：历史消息随 HTML 到达，LCP/FCP 更好，SEO 与首屏骨架更稳；代价：流式 HTML 与 SSE token 流形成两条通道，需要处理 hydration 边界与顺序、服务端渲染不能访问浏览器态、长连接占用服务端资源、缓存与个性化冲突。实践：SSR 只输出**静态历史 + 壳**，AI 生成内容一律客户端经 SSE 接入；用 `<Suspense>`/`Nuxt` 的 `client-only` 划分边界；服务端携带 `snapshotVersion`，客户端水合后按 `seq` 对齐增量。

#### 19. 如何用 `requestIdleCallback` 调度非关键的 AI 后处理（被答案层遮挡，据上下文补全）

**参考答案**：把 token 统计、成本估算、引用解析、日志落盘、高亮预热、缓存写入等**非关键**任务放进 `requestIdleCallback(cb, {timeout: 2000})`，回调内检查 `deadline.timeRemaining()` 分片执行，避免饿死；关键路径（delta 渲染、滚动、中断响应）保持同步/rAF 优先级，或用 `scheduler.postTask({priority:'user-blocking'})`。要点：空闲回调中不做 DOM 写导致布局、不假设一定会执行（后台标签页可能不触发，需 timeout 兜底）；React 可用 `startTransition`/`useDeferredValue` 达到类似效果。

### 第五章 前端 AI 架构设计（19 题，图片可见 1–12）

#### 1. 设计一个支持多模型供应商的前端适配层，并说明能力协商与降级（图片附示例答案）

**参考答案**：定义统一领域协议（消息、工具、流事件、usage），`ModelAdapter` 接口含 `chat(messages, options): AsyncIterable<Chunk>`、`capabilities`（streaming/tools/vision/json_mode/contextWindow）、`estimateCost`；各供应商实现 OpenAI/Anthropic/本地模型适配器，负责请求格式与响应帧归一化；前端只依赖统一协议。能力协商：按 `capabilities` 过滤可用功能并选路；降级链：主模型 → 同能力备用模型 → 关闭工具/结构化输出的简化模式 → 缓存答案/静态回复。

**要点**：**密钥与模型调用放 BFF/网关，前端不直连供应商**；适配器层同时注入 traceId、埋点、超时与重试；用 `satisfies` 维护能力表（见第一章 8 题）；新增供应商只需实现一个 adapter + 契约测试。

#### 2. 如何在浏览器侧实现可插拔的 AI Agent 运行时（规划、工具、记忆、反思）？

**参考答案**：分层为 `Planner`（把目标拆成步骤，通常由模型生成计划）、`ToolRegistry`（白名单工具 + schema + 执行器）、`Memory`（短期会话窗口 + 长期向量/摘要，本地 IDB 或服务端检索）、`Executor`（状态机循环：plan → tool_call → observe → 继续/反思）、`Reflector`（结果校验与重试）。插件以注册表注入工具与提示片段，运行时统一做超时、最大步数、成本上限与人工确认（human-in-the-loop）。

**要点**：浏览器侧只做编排与展示，**敏感工具必须服务端执行**；循环必须有 `maxSteps`/`maxTokens`/超时熔断，防 Agent 失控；每步事件可回放，便于调试与审计；记忆做窗口裁剪与摘要，避免上下文超长。

#### 3. 描述 BFF 在 AI 应用中的职责边界

**参考答案**：BFF 承担：保管模型密钥与鉴权、组装上下文（历史、RAG 片段、system prompt 版本）、限流/配额/成本护栏、工具调用的安全执行、SSE 流的转发与续传缓存、日志/审计/trace 注入、脱敏与权限校验、多模型路由与降级。前端负责交互、流式渲染、本地状态与体验。要点：前端**永不**持有长期密钥；BFF 不应承担重模型推理或复杂业务编排（那属模型网关/Agent 服务）；SSE 经 BFF 时要关闭缓冲并透传事件 id；BFF 是「用户体验 API」而非通用后端代理。

#### 4. 请设计一个前端 RAG 的交互架构

**参考答案**：流程 `上传/选择文档 → 前端校验与分片上传 → BFF 解析/切块/向量化 → 检索（topK + 重排）→ 与问题一起组装上下文 → 模型生成 → 引用溯源展示`。前端要点：上传进度与解析状态机、文档列表与权限、检索参数（topK、阈值、范围）、引用脚注与原文高亮/跳转、命中片段预览、无命中时的明确提示与「不使用知识库回答」开关。要点：引用必须带 `docId + chunkId + 页码/偏移`，可核验；引用展示与模型输出分离渲染，防止模型伪造引用；大文件上传走分片与秒传。

#### 5. 多租户/多业务线复用 AI 能力时，如何设计 SDK 分层与扩展点？

**参考答案**：`core`（协议、流解析、状态机、缓存、埋点，零业务）→ `adapters`（供应商/网关）→ `runtime`（会话、工具、RAG、权限钩子）→ `presets`（各业务线的默认配置、Prompt 模板、UI 组件主题）→ `app`。扩展点：`hooks`（beforeRequest/afterChunk/onError/onToolCall）、插件注册表、能力协商表、主题与文案注入。要点：核心层不 import 业务代码；配置用「默认值 + 租户覆盖 + 会话覆盖」三层合并并冻结发送快照；SDK 版本与契约测试保证多业务线升级不互相破坏。

#### 6. 如何设计 AI 能力的 Feature Flag / 灰度与 A/B 实验框架？

**参考答案**：实验维度包括模型版本、Prompt 版本、temperature、工具集、RAG 参数、UI 交互；前端在会话创建时拉取一次实验分配（`assign(experimentKey, userId)`），把 `experimentId + variant` 随请求上送并冻结到消息快照，保证同一会话内不漂移；指标含首 token 时延、完成率、中断率、点赞/点踩、复制率、token 成本；支持按租户/用户分桶、渐进放量、快速回滚（配置热更新）。要点：埋点与实验分组绑定才能归因；避免用户在一次对话中跨变体；灰度开关也应覆盖降级链。

#### 7. 请说明「本地小模型（WebGPU / WASM）」与云端模型混合推理的前端架构

**参考答案**：路由层按任务类型与能力决策：意图分类、敏感文本改写、离线补全、embedding 等轻任务走本地（WebGPU 优先，WASM 兜底；Transformers.js / ONNX Runtime Web / WebLLM）；复杂推理、长上下文、多模态走云端。要点：模型权重按需下载 + IDB/Cache API 缓存 + 版本与哈希校验；首次加载显示进度与体积提示；用 `navigator.gpu`/设备内存做能力探测与降级；本地推理放 Worker 避免卡主线程；统一成同一个 `ModelAdapter` 接口，云端不可用时本地兜底（能力受限需明示）。

#### 8. 如何设计前端侧的权限与数据脱敏，避免敏感上下文进入模型请求？

**参考答案**：出站前统一 `sanitizePipeline`：按字段/正则识别 PII（手机号、身份证、邮箱、密钥）、对用户勾选的敏感片段打码或替换成占位符、限制可携带的文档范围与历史窗口、按租户权限过滤 RAG 检索结果；在 UI 上展示「本次将发送的上下文」预览并支持用户在发送前剔除；`Content-Security-Policy` 限制外联域名；上报/日志同样脱敏。要点：**前端脱敏只是体验与纵深防御，服务端必须再做一次强制校验**；不要把密钥、token 放进 Prompt 或 URL；对「上传到第三方模型」给出明确提示与审计记录。

#### 9. 描述 AI 应用的可观测体系：trace id、token/成本埋点、质量反馈闭环

**参考答案**：以 `traceId → sessionId → messageId → chunk seq` 四级关联，贯穿前端、BFF、模型网关；采集 TTFT、token/s、总时长、token 与成本（单价表版本化）、重连/中断/错误码、降级命中、模型与 Prompt 版本；质量侧采集点赞/点踩、重新生成率、复制率、人工评测样本与 badcase 回放；用看板按模型/版本/租户分桶看 P95 与成本趋势，异常告警联动 Feature Flag 回滚。要点：埋点不含原始 Prompt/回答（或脱敏采样）；成本以服务端 `usage` 为准；反馈数据回流到 Prompt/检索优化，形成闭环。

#### 10. 请设计一个支持离线/弱网的 AI 前端架构

**参考答案**：本地持久化会话与草稿（IDB）、请求队列（失败自动暂存，联网后按幂等键重放）、历史与常见问答/配置缓存可离线浏览、UI 明确区分「离线草稿 / 已发送 / 待重放」；Service Worker 缓存应用壳与静态资源；恢复后按 `lastEventId` 续传或重新生成，冲突时以服务端为准并保留本地副本。要点：离线不做「假装生成」，避免误导；队列设容量与过期，重放需用户确认敏感内容；用 `navigator.onLine` + 真实探测双判断（onLine 不可靠）。

#### 11. 如何为 AI 功能设计容灾与降级链？

**参考答案**：分层降级：① 供应商/模型故障 → 备用模型或备用区域；② 能力不足 → 关闭 tools/json_mode、缩短上下文；③ 流式失败 → 非流式一次性返回（用户可感知但可用）；④ 完全不可用 → 语义缓存/FAQ 命中、本地小模型、静态引导文案与工单入口；⑤ 前端自身异常 → 错误边界 + 保留输入草稿。要点：每级降级都要有明确 UI 标识与埋点；用熔断（连续错误率阈值 + 半开探测）避免反复打故障节点；降级配置热更新，可一键切回。

#### 12. 描述微前端架构下多个子应用共享 AI 会话与凭据的方案（据上下文补全）

**参考答案**：AI 能力收敛到**主应用/共享 SDK 单例**（或通过 Module Federation 共享 `ai-core` 为 singleton），由宿主持有会话状态、SSE 连接与短期凭据，子应用通过事件总线/自定义 hooks 订阅增量而非各自建连；跨应用用 `BroadcastChannel`/SharedWorker 同步，凭据走 `httpOnly` cookie 或 BFF 会话，禁止在 `window` 全局明文传递；子应用卸载时注销订阅。要点：避免多份 SDK 版本导致协议/类型不一致；隔离 CSS 与全局副作用；用 `traceId` 与来源标识区分不同子应用的调用。

### 第六章 AI 特性与前端工程实践（14 题，图片可见 1–6）

#### 1. 如何实现 AI 生成内容的「流式可复制/可选择」与无障碍（a11y）支持？（图片附示例答案）

**参考答案**：流式文本用真实文本节点（而非 Canvas/逐字符 span）渲染，保证浏览器原生选区与 `Ctrl+C`；复制按钮读取**规范化后的最终文本**（去除光标、思考态、未闭合围栏），用 `navigator.clipboard.writeText` 并提供降级 `execCommand`；a11y：`aria-live="polite"` 只用于「生成中/已完成」等状态播报，不对每个 token 播报（否则刷屏），`aria-busy` 标记生成中，代码块/引用有语义标签与可聚焦控件，键盘可操作，提供「停止生成」按钮与减少动画（`prefers-reduced-motion`）适配。

**要点**：选区在流式中途可能被 DOM 更新打断，复制时以 store 中的文本为准而非 `window.getSelection()`；`aria-live` 节流为块级播报；思考过程区可折叠并标注非最终答案。

#### 2. 请设计一个 AI 回答的「引用溯源」UI（脚注、原文高亮、跳转）（图片附示例答案）

**参考答案**：模型输出中带结构化引用标记（如 `[^doc:chunk]` 或独立 `citations` 事件），渲染层把标记替换为可点击上标/脚注，映射表 `{id, docId, title, page/offset, snippet}` 由服务端检索结果提供（**不从模型自由文本里猜**）；点击后侧栏/浮层展示原文片段并高亮命中句，支持跳转到文档对应位置并滚动定位；底部列出来源清单。

**要点**：引用与回答分通道渲染，防止 Prompt 注入伪造脚注；无引用/引用失效时明确降级提示；`rel`/URL 白名单防止恶意跳转；埋点记录引用点击率与「无引用回答」比例作为质量指标。

#### 3. 如何在前端实现 Prompt 模板的版本管理与变量校验？

**参考答案**：模板表 `{id, version, body, variables: {name, type, required, default}, modelHints}`，用模板字面量类型在编译期校验变量键（见第一章 3 题），运行时用 Zod 校验取值与转义；发送消息时把 `templateId + version + 变量快照` 记入消息元数据，便于回放与实验归因；模板从配置服务下发并带版本号，支持灰度与回滚；UI 提供变量表单、预览（渲染后文本）与 Diff。要点：禁止把用户输入直接拼进 system prompt（模板注入）；变量值转义花括号与换行；模板版本与模型/Prompt 实验联动。

#### 4. 描述 AI 输出的富组件渲染（图表/表单/可交互卡片）协议设计与安全边界

**参考答案**：模型输出**结构化声明**（如 `{type:'chart', spec:{...}}` 或 JSON Schema 约束的 UI 协议），前端用注册表把 `type` 映射到受控组件；未注册类型降级为代码块/纯文本；所有字段按 schema 校验后才渲染，禁止 `dangerouslySetInnerHTML`/`v-html`、禁止执行模型生成的代码（`eval`/`new Function`）、限制 URL scheme 与外链域名，交互动作走白名单命令（如 `submit_form`）并由业务层执行。

**要点**：把模型当作不可信输入，遵循「声明式数据 + 受控组件」而非「模型输出 UI 代码」；组件内部做错误边界与超时；协议版本化并向前兼容；敏感操作必须二次确认。

#### 5. 如何实现「重新生成 / 编辑后重问 / 分支对话」的交互与数据结构？

**参考答案**：把会话建模为**消息树**而非线性数组：每个节点 `{id, parentId, role, content, variants: []}`，当前展示路径由 `path: id[]`（或 `leafId` 向上回溯）决定；「重新生成」为同一 `parentId` 追加一个兄弟 variant 并可左右切换（1/3）；「编辑后重问」在编辑节点处截断并派生新分支；分支切换只改变 `leafId`，历史节点全部保留可随时回退。要点：上下文组装按当前 path 截取，避免把其它分支内容发给模型；variant 各自带 usage/成本与模型版本；持久化用扁平 `byId + parentId` 便于查询。

#### 6. 请给出 AI 应用的国际化与本地化方案（据上下文补全）

**参考答案**：UI 文案用 i18n 资源包（含 RTL 布局与 `dir` 属性），Prompt/系统提示按语言版本配置并纳入实验；数字/日期/货币（成本展示）用 `Intl.NumberFormat`/`DateTimeFormat`；token 计数与分句按语言区分（中文按字/词、英文按 BPE、`Intl.Segmenter` 按 grapheme 切分避免流式截断）；字体与行高适配 CJK，代码块保持 LTR；时间戳统一 UTC 存储、本地时区展示；语言标签随请求上送用于模型选择与质量分析。要点：流式渲染的「打字机字速」需按语言调整；RTL 下虚拟列表/滚动锚定与复制按钮布局要单独验证。

### 第七章 AI 工程化与前端工具链（18 题，图片可见 1–10）

#### 1. 如何设计 AI 前端项目的标准化目录结构，兼顾业务功能、共享组件、工具函数与类型定义？（图片附示例答案）

```
src/
  app/            # 入口、路由、 Providers、全局样式
  features/       # 按业务域：chat/ knowledge/ agent/ settings/
    chat/{ui, model, api, hooks, __tests__}
  shared/         # ui 组件、lib(工具函数)、hooks、assets
  ai/             # core(协议/状态机)、adapters(供应商)、runtime(工具/RAG)、presets
  types/          # 领域类型、工具类型、*.d.ts、generated(契约生成)
  config/         # 模型价目表、能力表、实验开关
tests/ e2e/ scripts/ .github/workflows/
```

**参考答案**：按**业务域纵向切分 + 共享层横向复用**；`ai/` 独立成层，零业务依赖；`types/` 集中放领域类型与由 OpenAPI/JSON Schema 生成的类型；路径别名固定（`@/features/*` 等），用 ESLint `import/no-restricted-paths` 或 dependency-cruiser 守住分层依赖方向。

**要点**：类型定义跟着「契约」走而非跟着组件走；生成代码与手写代码分离目录；`index.ts` 统一导出形成清晰公共 API，禁止跨 feature 深路径 import。

#### 2. 设计一套 AI 前端代码规范（ESLint、Prettier、Commitlint）并集成 Git Hooks 自动检查

**参考答案**：ESLint（`@typescript-eslint` + `eslint-plugin-import` + 框架规则 + `no-floating-promises`/`no-explicit-any` 等类型感知规则，AI 项目重点禁止 `any` 穿透模型响应）、Prettier 统一格式（与 ESLint 用 `eslint-config-prettier` 避免冲突）、Commitlint + Conventional Commits（`feat(ai): ...`）、`.editorconfig` + `lint-staged` 只检查暂存文件、Husky 挂 `pre-commit`（lint/type-check）与 `commit-msg`（commitlint）。要点：类型检查放 CI 全量、pre-commit 增量；规则分层（core/业务包）并提供可审计的豁免注释；规范以配置包形式在多仓库复用。

#### 3. 如何用 Husky、lint-staged、Commitizen 打造自动化提交与代码质量流水线？

**参考答案**：`husky init` 生成 `.husky/pre-commit` → `npx lint-staged`（`*.{ts,tsx,vue}: eslint --fix --max-warnings=0 && prettier --write`，`*.md/json: prettier`）；`.husky/commit-msg` → `commitlint --edit $1`；Commitizen（`cz-git` + `czg`）提供交互式规范提交并可按团队定制 scope（ai-core/adapters/ui/e2e）；CI 再做一次全量 `tsc --noEmit` + 单测 + 构建，防止本地绕过 hooks。要点：`--fix` 后需重新 `git add`（lint-staged 自动处理）；hooks 应轻量（<10s），重活放 CI；提供 `HUSKY=0` 的应急逃生口并留审计。

#### 4. 设计 AI 前端项目的 CI/CD 流水线（代码检查、单测、E2E、构建优化、自动部署）

**参考答案**：阶段化——`install(缓存 pnpm store)` → 并行 `lint / typecheck / unit(Vitest + coverage)` → `build(产物哈希、SBOM)` → `e2e(Playwright，mock 模型流以保证确定性)` → `预览环境部署 + 冒烟` → `灰度发布 + 指标看门狗自动回滚`。要点：AI 应用 E2E 必须用**可控的 mock SSE 流**（断线、异常、工具调用、超长文本）覆盖状态机分支，不能依赖真实模型；构建缓存 `node_modules`、`.tsbuildinfo`、Vite 缓存；密钥仅在部署阶段注入；把 Lighthouse/包体积阈值作为质量门禁；回滚同时覆盖前端版本与 Prompt/实验配置。

#### 5. 如何用 Docker 容器化 AI 前端应用，实现开发/测试/生产环境一致性？

**参考答案**：多阶段构建：`deps`（锁文件 `pnpm install --frozen-lockfile`）→ `builder`（`pnpm build` 产出静态文件）→ `runtime`（nginx/alpine 仅拷贝 `dist` 与 nginx 配置）；开发用 `docker compose` 起前端 + BFF + mock 模型服务；注入运行时配置用 `env.js` + 启动脚本而非构建期 `ARG`（同一镜像多环境复用）；nginx 需关闭 SSE 缓冲（`proxy_buffering off`、`proxy_cache off`、`proxy_read_timeout` 调大）。要点：`.dockerignore` 排除 node_modules/缓存；非 root 用户运行；镜像锁定版本并可复现；注意 CSP/HTTPS 与静态资源缓存策略在容器内一致。

#### 6. 设计 AI 前端性能监控方案，收集 FP/FCP/LCP/CLS 并关联 AI 特定指标（图片附示例答案）

**参考答案**：`web-vitals`/`PerformanceObserver` 采集 FP、FCP、LCP、CLS、INP、长任务，自定义埋点 TTFT、token/s、完成时长、每帧 DOM 写、重连/中断率、降级命中、token 消耗与成本；所有指标挂同一 `traceId/sessionId/model/experiment` 维度，上报用 `sendBeacon` 批量采样，接入看板按 P50/P95 与会话长度分桶，配置告警阈值。要点：区分「页面加载指标」与「生成过程体验指标」，后者才是 AI 应用核心；成本/usage 以服务端为准；上报脱敏、可关闭，遵守隐私合规。

#### 7. 如何用 Sentry/Bugsnag 监控 AI 前端异常，自动捕获错误上下文？

**参考答案**：全局接入 `Sentry.init` + 错误边界（React ErrorBoundary / Vue `onErrorCaptured`）+ `beforeSend` 脱敏；用 `Sentry.setContext('ai', {model, promptVersion, sessionId, messageId, seq, streamPhase, network})` 与 `addBreadcrumb` 记录最近 N 个流事件、状态迁移、重连与工具调用；`traceId` 与后端打通实现全链路追踪；对 `AbortError`、网络中断等预期异常降噪（不计为 crash）。要点：**用户输入与 Prompt 默认不上传**或做哈希/脱敏采样；上下文体积设上限；release 与健康检查关联，异常率超阈值自动回滚。

#### 8. 设计 AI 前端日志系统，结构化记录用户操作、AI 请求、响应时间与错误信息

**参考答案**：定义统一事件 schema `{ts, level, traceId, sessionId, event, payload, durationMs, seq, appVersion, model}`，事件类型覆盖 `user_action / request_start / first_token / delta_batch / tool_call / usage / error / abort / retry`；前端内存环形缓冲 + 批量上报（`sendBeacon`/`fetch keepalive`），IDB 暂存失败批次，支持按 `traceId` 导出回放；服务端落日志平台并可检索。要点：高频 delta 只记批次摘要而非逐 token；敏感字段白名单化；日志与事件溯源共用格式，便于 badcase 复现；设置采样率与容量上限防自爆。

#### 9. 如何用 Webpack 或 Vite 优化构建性能，实现代码分割、Tree Shaking、预加载与持久缓存？

**参考答案**：Vite 用 `manualChunks` 拆分 `vendor` 与 AI SDK/高亮词库等大依赖，`import()` 按路由与交互懒加载，`modulePreload` polyfill + `<link rel="modulepreload">` 预热关键 chunk，产物 `[name]-[hash].js` + 长效 `Cache-Control: immutable`；确保依赖 ESM 化开启 Tree Shaking（`sideEffects: false`、避免 `import *` 与顶层副作用）；构建侧开 `build.sourcemap` 按需、`esbuild`/SWC 转译、缓存 `.vite`；Webpack 对应 `splitChunks`、`/* webpackPrefetch: true */`、`contenthash`、`持久化 cache`。要点：用 `rollup-plugin-visualizer`/`vite-bundle-visualizer` 找体积大头；分割粒度避免过多小 chunk 造成请求瀑布；用 bundle size 与 LCP 指标验证收益。

#### 10. 设计 AI 前端依赖管理策略，定期更新模型 SDK、工具库并评估兼容性与性能影响

**参考答案**：锁文件 + pnpm workspace/Catalog 统一版本；Renovate/Dependabot 按风险分级自动提 PR（patch 自动合、minor 需 E2E、major 人工评审）；模型 SDK 升级重点检查**流式帧格式、工具调用协议、usage 字段、类型定义**变化的契约测试；`npm audit`/SBOM 做安全扫描；评估性能用 bundle 体积、构建耗时、运行时基准与 LCP 对比；灰度发布 + 快速回滚。要点：把供应商协议封装在 adapter 内，SDK 升级影响面收敛到单文件；维护「协议契约测试」固化的样本响应；禁止在业务代码里直接 import SDK 类型。

### 第八章 大模型前端集成（7 题，图片可见 1–7）

#### 1. 如何用 OpenAI Function Calling / Tools 在前端实现 AI 工具调用？（图片附示例答案）

**参考答案**：定义工具 schema（name/description/parameters JSON Schema）随请求上送；模型返回 `tool_calls`（含 `id`、`name`、`arguments` 字符串，流式时可能逐块到达，需累积后 parse）；前端通过 `ToolRegistry` 白名单匹配执行器，Zod 校验参数后执行（敏感工具走 BFF），把结果以 `role: 'tool'`、`tool_call_id` 追加到消息再次请求模型，形成「模型 → 工具 → 模型」循环；UI 展示工具状态时间线并支持人工确认。

```ts
while (steps++ < MAX_STEPS) {
  const res = await chat(messages, { tools, stream: true });
  const calls = await collectToolCalls(res);           // 流式累积 arguments
  if (!calls.length) break;
  for (const c of calls) {
    const args = toolArgsSchema[c.name].safeParse(JSON.parse(c.arguments));
    const result = args.success ? await registry[c.name](args.data) : { error: 'invalid args' };
    messages.push({ role: 'tool', tool_call_id: c.id, content: JSON.stringify(result) });
  }
}
```

**要点**：`tool_choice`/`parallel_tool_calls` 的行为差异；参数校验与执行白名单是安全底线；设置 `MAX_STEPS`、超时与成本上限；每轮 `usage` 累加计费。

#### 2. 请设计一个模型性能监控面板，实时展示响应时间、成功率、Token 消耗与成本

**参考答案**：数据源为服务端聚合的调用日志（前端埋点补充 TTFT、渲染时延），按 `model/version/tenant/experiment` 维度计算：请求量、成功率/错误码分布、TTFT 与总时长 P50/P95、token/s、prompt/completion token、按价目表换算成本与每次会话均价；实时性用 SSE/轮询（10–30s）更新，图表用降采样 + Canvas 渲染大数据量；支持下钻到 `traceId` 查看单次调用时间线与 badcase 回放。要点：成本价目表版本化；面板本身要限流与缓存，避免监控请求冲击主链路；异常阈值联动告警与 Feature Flag 回滚。

#### 3. 如何用 LangChain.js 在前端构建 AI 链（Chain），串联多个 Prompt、模型调用与工具执行？

**参考答案**：用 `PromptTemplate | ChatModel | OutputParser | Tool` 的 LCEL 管道（`RunnableSequence`）串起「改写问题 → 检索 → 生成 → 结构化解析」，用 `RunnableWithMessageHistory` 管理会话，`.stream()` 输出增量事件；前端侧只编排**非敏感**逻辑，密钥与真实模型调用经 BFF 代理（`ChatOpenAI` 指向自建网关 baseURL）。要点：浏览器打包体积与 Node 依赖兼容性需验证（优先按需导入）；`callbacks` 采集 token 与阶段耗时用于可观测；复杂/敏感链放服务端，前端链过长会增加首包与调试成本。

#### 4. 如何实现模型调用的「请求合并」，将多个用户的相似问题批量发送以提升吞吐并降低成本？

**参考答案**：BFF 侧开一个 **batching 窗口**（如 20–50ms）收集请求，按 `model + prompt hash/语义相似 + 参数` 分组；相同问题合并为一次上游调用，结果广播给所有等待者（Promise 组）；相似但不完全相同的问题可走「共享上下文缓存/prefix caching」或批量 API（Batch 接口，异步返回）。要点：必须保留各请求的 `traceId`、鉴权与配额边界，防止跨租户数据泄露；窗口大小是「延迟 vs 吞吐」权衡，交互式流式对话通常**不适合**合并（会牺牲 TTFT），更适合离线/异步场景；流式结果不可简单复用给多用户（个性化上下文不同）。

#### 5. 如何用 WebSocket 实现双向流式通信，支持模型主动推送进度、中断信号与工具调用请求？

**参考答案**：定义帧协议并建立「请求—响应—事件」多路复用：客户端 `start/cancel/tool_result/ping`，服务端 `delta/progress/tool_request/interrupt/usage/done/error`，每帧带 `sessionId + messageId + seq`；服务端可主动推 `progress`（检索完成、开始生成等阶段）与 `tool_request`；客户端 `cancel` 帧触发服务端中止推理；心跳 + ACK + `seq` 补齐保证可靠。要点：比 SSE 更适合需要上行与服务端主动事件的 Agent 场景；但需自建重连/续传（无 `Last-Event-ID`）、处理网关兼容与连接数成本；`interrupt` 与本地 `AbortController` 语义要一致。

#### 6. 如何用 Server-Sent Events 实现模型输出的「进度条」与「部分结果预览」？

**参考答案**：用 `event:` 字段区分通道：`event: progress` 携带 `{stage, percent, detail}`（如「检索完成 30% → 上下文组装 60% → 生成中 90%」），`event: delta` 携带文本增量，`event: usage/done` 收尾；前端 `addEventListener('progress', ...)` 更新阶段进度条，部分结果区按节流展示前 N 字或摘要，`done` 后隐藏进度条、显示完整结果。要点：进度百分比应基于**真实阶段**而非伪造的匀速动画；进度与文本两条通道独立节流；重连后按 `lastEventId` 恢复进度与已生成文本，避免进度条倒退。

#### 7. 如何用 Web Workers 并行调用多个模型，实现「模型对比/投票与结果融合」（题目末尾被裁切，据上下文补全）

**参考答案**：为每个模型建一个 Worker（或用 Worker 池），各自 `fetch` 对应 BFF 端点并解析流式帧，通过 `postMessage` 统一回传归一化 chunk；主线程按 `modelId + seq` 汇合，做并排对比、投票（多数表决/加权）、或把多份结果交给裁判模型融合；任一 Worker 失败/超时不影响其他模型，支持单独取消与整体 `terminate()`。要点：共享同一 `AbortController` 语义（广播 stop 消息）；限制并发数与总 token 成本；对比实验要固定 Prompt 与参数版本才能归因；UI 标注各模型的 TTFT、成本与差异，避免只看最终文本。

---

## 三、图片中「示例答案」的答题骨架复原

图片右侧为每章前 1–2 题给出的示范答案，其固定结构是：`场景 → 核心答案（一句话） → 实现要点（3–4 条） → 代码示例（带行号） → 设计要点（升华）`。复原要点如下（细节见第二、五、六、七、八章对应题）：

| 章节 | 示例题 | 原文答案骨架 |
| --- | --- | --- |
| 一 | 泛型与条件类型推导嵌套 AI 响应 | 以 `InkeProvider` 联合为类型参数 → `InkeAPIResponse<P>` 条件类型按供应商分发 → `never` 穷尽 → `handleInkeResponse<P>` 用 `'object' in r` 收窄 → `_inke` 扩展字段解耦商业逻辑 |
| 一 | 模型版本字段动态变化的守卫与收缩 | 运行时校验 + `is` 类型谓词 + 未知版本兜底，保证类型安全与向前兼容 |
| 二 | 断线重连 + 消息去重的 SSE 客户端 | `EventSource` 封装 → `lastEventId` 续传 → `onerror` 指数退避重连 → 心跳检测；代码见第二章 1 题 |
| 二 | 流式 Markdown 解析器 | 增量解析策略、维护解析状态、只解析新增部分，避免标签中途截断导致 HTML 破损 |
| 三 | 复杂 AI 对话的状态分层 | 按「服务端缓存状态 / 会话领域状态 / 纯 UI 状态」分层并各选其主，单一数据源 |
| 四 | 长会话卡顿的完整优化方案 | 虚拟列表 + 增量渲染 + 批量更新 + 内存治理 + 指标量化 |
| 四 | 流式 token 的渲染帧率平衡 | 缓冲区 + rAF 合并 + 文本节点追加，解耦到达速率与渲染速率 |
| 五 | 多模型供应商适配层 | 统一协议 + 能力表 + 降级链，密钥在 BFF |
| 六 | 流式可复制/可选择与 a11y | 真实文本节点 + 规范化复制 + `aria-live` 节流播报 |
| 六 | 引用溯源 UI | 结构化引用标记 → 脚注/原文高亮/跳转，引用与回答分通道 |
| 七 | 标准化目录结构 | 按业务域纵向切分 + 共享层横向复用，`ai/` 与 `types/` 独立成层 |
| 七 | 性能监控（FP/FCP/LCP/CLS + Token/s） | web-vitals + 自定义 AI 指标 + 同 traceId 维度关联 |
| 八 | Function Calling 前端工具调用 | schema → `tool_calls` → 白名单执行 → `role:'tool'` 回填 → 再请求模型 |

> **可复用答题模板**：先界定场景与约束（流式？多供应商？弱网？）→ 给出一句话核心方案 → 拆 3–4 条实现要点 → 上关键代码/协议 → 补权衡、降级与可观测指标。AI 前端岗位的评分点几乎都在「**可靠性（重连/去重/中断）＋ 性能（渲染预算）＋ 安全（不可信模型输出）＋ 成本（token/降级）**」四件事上。

---

## 四、大纲表格经典题速查（题目 → 参考答案要点）

图片 8–11 为「前端AI面试题大纲」表格，含 `序号 / 分类 / 题目 / 难度 / 参考答案要点` 五列（要点列被水印与裁切部分遮挡，此处按通行标准答案补全）。

### 4.1 TypeScript（722–751）

| # | 题目 | 参考答案要点 |
| --- | --- | --- |
| 722 | TypeScript 是什么？有什么优缺点？ | JS 超集、静态类型检查；优点是提前发现错误、补全与重构友好，缺点是有编译/学习成本、类型体操复杂 |
| 723 | 类型断言有哪几种写法？ | `as T` 与尖括号 `<T>`（JSX 不可用），另有 `!` 非空断言、`as const` 常量断言；断言不做运行时校验 |
| 724 | `interface` 和 `type` 区别？ | interface 可声明合并、适合对象结构与 `implements`；type 可定义联合/交叉/元组/条件类型，不能用 implements 之外的合并 |
| 725 | `any`、`unknown`、`never`、`void` 区别？ | any 放弃检查；unknown 安全但用前需收窄；never 表示不可能类型/穷尽检查；void 表示无返回值 |
| 726 | 泛型怎么用？有什么好处？ | `<T>` 占位类型，让函数/类型在使用时确定，复用逻辑且保持类型安全 |
| 727 | `extends` 泛型约束有什么用？ | 限制泛型必须满足某结构或联合，使内部可安全访问属性（如 `{id:number}`） |
| 728 | `keyof` 的作用？ | 取类型的键联合，常用于约束参数必须是对象已有键 |
| 729 | `typeof` 在类型位置怎么用？ | 取变量/值的类型，配合 `as const` 可从数据推导出字面量联合 |
| 730 | 索引访问类型怎么用？ | `T['key']` 取属性类型，配合 `keyof T` 做动态取类型 |
| 731 | 映射类型是什么？ | `[K in keyof T]` 遍历键批量生成新类型，可配合 `as` 重映射与 `?`/`readonly` 修饰 |
| 732 | 条件类型怎么用？ | `T extends U ? X : Y`，配合分发特性可对联合类型逐个判断，是类型工具基础 |
| 733 | `infer` 有什么作用？ | 在条件类型中推断并声明类型变量，如 `ReturnType`、`Awaited`、`Parameters` 的实现 |
| 734 | 联合类型和交叉类型区别？ | 联合表示「或」（满足其一），交叉表示「且」（同时具备，对象属性合并、基础类型可能得 never） |
| 735 | 类型收窄（narrowing）是什么？ | 通过控制流分析把宽类型变窄，避免断言与运行时错误 |
| 736 | 类型守卫有哪些方式？ | `typeof`/`instanceof`/`in`、字面量判断、可辨识联合、自定义 `is` 谓词、断言函数 |
| 737 | `is` 关键字的类型谓词？ | `function isFish(x): x is Fish`，返回布尔并声明参数的真实类型，供调用处收窄 |
| 738 | 枚举和 const 枚举区别？ | 普通枚举编译成对象有运行时开销；const 枚举内联、无运行时产物，但不支持动态计算且在 `isolatedModules` 下受限 |
| 739 | 枚举有什么问题？为什么有人不建议用？ | 运行时产物、数字枚举可反向映射、与联合类型不等价、影响 Tree-shaking；推荐 `as const` 对象 + 联合类型 |
| 740 | 元组类型是什么？ | 固定长度且各位置类型确定的数组，如 `[string, number]`，支持可选/剩余元素与 readonly |
| 741 | `readonly` 和 `Readonly` 区别？ | `readonly` 修饰属性或数组元素（不可赋值）；`Readonly<T>` 是映射类型工具，批量把属性设为只读 |
| 742 | `Partial`、`Pick`、`Omit`、`Record`？ | 全部变可选、挑选部分属性、排除部分属性、构造 `Record<K,V>` 键值类型 |
| 743 | `ReturnType`、`Parameters` 等工具类型？ | 取函数返回类型/参数元组，配合 `typeof fn` 使用，避免手工复制类型 |
| 744 | `Exclude`、`Extract`、`NonNullable` 区别？ | 排除可赋值给某类型的成员、保留可赋值成员、去掉 `null`/`undefined` |
| 745 | 声明文件 `.d.ts` 有什么用？ | 为 JS 库提供类型描述，让 TS 项目获得补全与检查，常由 `@types` 包提供 |
| 746 | `declare` 关键字有什么用？ | 声明外部已存在的变量、函数、模块或全局类型，不产生运行时代码 |
| 747 | 如何为第三方模块写模块声明？ | `declare module 'xxx' { ... }`，或建 `types` 目录并在 tsconfig 的 `typeRoots`/`include` 中引用 |
| 748 | 装饰器是什么？现在能用吗？ | 类与成员的元编程语法；TS 5.0 支持标准 stage-3 装饰器，旧版需 `experimentalDecorators`，两代语义不同 |
| 749 | 类的访问修饰符？ | `public`（默认）、`protected`（子类可见）、`private`（仅本类）、`#` 私有字段（运行时真私有） |
| 750 | `abstract` 类有什么用？ | 定义抽象基类，不能实例化，子类必须实现抽象成员，用于固定骨架 |
| 751 | `implements` 和 `extends` 区别？ | extends 继承实现与类型（单继承），implements 只约束必须满足接口结构（可多个） |

### 4.2 Vue（525–555）

| # | 题目 | 参考答案要点 |
| --- | --- | --- |
| 525 | Vue 是什么？怎么理解 MVVM？ | 渐进式 MVVM 框架：Model 数据、View 视图、ViewModel 响应式绑定与指令，数据变化自动驱动视图 |
| 526 | Vue2 和 Vue3 区别？ | Proxy 替代 `defineProperty`、Composition API、Fragment/Teleport/Suspense、更好的 TS 支持与 Tree-shaking、性能提升 |
| 527 | Vue 的响应式原理？ | Vue3 用 Proxy 拦截 get/set，get 时 track 收集依赖、set 时 trigger 派发；Vue2 用 `Object.defineProperty` + Dep/Watcher |
| 528 | 依赖收集和派发更新怎么实现？ | 全局 activeEffect + `targetMap(target→key→effects)`；读取时 track 存入 effect，写入时 trigger 取出执行 |
| 529 | 模板编译过程？ | parse 生成 AST → transform 优化/打静态标记与补丁标志 → generate 生成 render 函数（编译期可做静态提升） |
| 530 | Vue 的 diff 算法？ | 同层双端比较 + key 复用；Vue3 增加最长递增子序列优化乱序移动、静态标记跳过静态节点 |
| 531 | 生命周期有哪些？ | setup → beforeCreate/created(Vue2) → onBeforeMount/onMounted → onBeforeUpdate/onUpdated → onBeforeUnmount/onUnmounted，另有 activated/errorCaptured |
| 532 | computed 和 watch 区别？ | computed 有缓存、惰性求值、派生值；watch 监听变化执行副作用，可异步、可拿新旧值 |
| 533 | computed 缓存原理？ | 内部 effect 带 `dirty` 标志与 scheduler，依赖不变时直接返回缓存 value |
| 534 | watch 的 deep 和 immediate？ | deep 递归 traverse 收集深层依赖；immediate 创建时立即执行一次回调 |
| 535 | v-if 和 v-show 区别？ | v-if 条件渲染、销毁/重建组件，切换开销大；v-show 只切 `display`，初始一定渲染，适合频繁切换 |
| 536 | v-for 和 v-if 一起用的问题？ | Vue2 v-for 优先级更高导致无谓遍历，Vue3 v-if 优先导致拿不到循环变量；应先用 computed 过滤或用 template 包裹 |
| 537 | v-for 为什么需要 key？ | 给 diff 提供稳定身份以复用节点，避免就地复用导致状态错乱；不要用 index 作 key（列表增删会错） |
| 538 | v-model 原理？ | 语法糖：绑定 `modelValue`（Vue2 为 `value`）+ 监听 `update:modelValue`（Vue2 为 `input`），组件内可自定义修饰符 |
| 539 | Vue 组件通信方式？ | props / emit、v-model、provide/inject、ref/expose、事件总线（不推荐）、Pinia/Vuex、attrs/$parent、插槽 |
| 540 | provide/inject 适用场景？ | 跨层级祖先向后代注入依赖，避免逐层透传；默认非响应式，需传 ref/reactive 保持响应 |
| 541 | 插槽 slot 的作用？ | 内容分发：默认插槽、具名插槽、作用域插槽（子组件把数据传给父组件的模板） |
| 542 | 动态组件 `component :is`？ | 按名称/组件对象动态切换渲染，配合 `<keep-alive>` 缓存实例与状态 |
| 543 | keep-alive 作用？ | 缓存不活动的组件实例（LRU，含 include/exclude/max），触发 activated/deactivated 而非重建 |
| 544 | 父子组件生命周期顺序？ | 父 beforeCreate→created→beforeMount → 子创建/挂载 → 父 mounted；更新与卸载同理「父先开始、子先完成」 |
| 545 | nextTick 原理？ | 把回调放入异步更新队列之后，内部用 `Promise.then` 微任务，保证拿到 DOM 更新后的状态 |
| 546 | 为什么改数据后不能立即拿到更新后 DOM？ | 响应式更新是批量异步的（同一 tick 合并），需 await nextTick |
| 547 | Vue 异步更新队列怎么工作？ | trigger 时把 effect 去重入队，用微任务统一 flush，执行前按 id 排序保证父先子后 |
| 548 | Vue2 的 `$set` 有什么用？ | 为对象新增属性/数组索引赋值手动触发响应式（`defineProperty` 无法拦截新增），Vue3 Proxy 后不再需要 |
| 549 | Vue3 ref 和 reactive 区别？ | ref 可包任意值、通过 `.value` 访问（模板自动解包）；reactive 只代理对象，解构会丢失响应式（需 toRefs） |
| 550 | shallowRef 和 shallowReactive？ | 只做浅层响应：shallowRef 不深层转换 `.value`，shallowReactive 只代理第一层，适合大对象性能优化 |
| 551 | toRef 和 toRefs 有什么用？ | 把 reactive 的属性转成保持连接与响应式的 ref，解构/props 传递时不丢响应 |
| 552 | readonly 有什么作用？ | 创建只读代理，禁止 set/delete 并告警，用于保护 props 或暴露只读状态 |
| 553 | watchEffect 和 watch 区别？ | watchEffect 立即执行并自动收集依赖、无新旧值；watch 显式指定源、惰性执行、可拿新旧值与 flush 控制 |
| 554 | setup 语法糖怎么工作？ | `<script setup>` 编译为 setup 函数，顶层变量/导入自动暴露给模板，宏 `defineProps/defineEmits/defineExpose` 由编译器处理 |
| 555 | defineComponent 有什么用？ | 为选项式/组合式组件提供类型推导与 props 类型推断，便于 TS 与 IDE 补全 |

### 4.3 性能优化与前端安全（768–796）

| # | 题目 | 参考答案要点 |
| --- | --- | --- |
| 768 | 性能优化可从哪些维度入手？ | 加载（体积/请求/缓存/CDN）、渲染（重排重绘/虚拟列表）、执行（长任务/Worker）、网络（协议/预连接）、度量（RUM 与指标） |
| 769 | 核心 Web 指标有哪些？ | LCP（最大内容绘制）、INP（交互到下次绘制，已替代 FID）、CLS（累积布局偏移），辅以 FCP、TTFB、长任务 |
| 770 | 如何优化首屏加载速度？ | 关键路径精简、代码分割与懒加载、SSR/SSG、preload 关键字体与 LCP 资源、CDN、图片压缩与 `fetchpriority` |
| 771 | 如何减少 HTTP 请求数？ | 合并小资源/雪碧图或 SVG、字体图标、打包与 code splitting 合理粒度、HTTP/2 多路复用下不再盲目合并、缓存复用 |
| 772 | 如何减小打包体积？ | Tree Shaking、`sideEffects`、按需引入、动态 import、外置大依赖、压缩混淆、去重依赖、bundle 分析 |
| 773 | 图片优化有哪些手段？ | WebP/AVIF、`srcset`/`sizes` 响应式、压缩与尺寸适配、懒加载、CDN 转码、占位尺寸防 CLS、图标用 SVG |
| 774 | 什么是懒加载？实现方式？ | 需要时才加载：`import()` 动态导入、`loading="lazy"`、IntersectionObserver 触发、路由级懒加载、虚拟列表按需挂载 |
| 775 | 什么是预加载？方式？ | 提前取未来资源：`<link rel=preload/prefetch/modulepreload>`、`dns-prefetch`/`preconnect`、hover 预热、idle 预取 |
| 776 | 如何减少重排重绘？ | 批量读写分离、用 transform/opacity 动画、`contain`/`content-visibility`、避免频繁改几何属性、脱离文档流更新后插回 |
| 777 | 什么是布局抖动？如何避免？ | 同一个 JS 执行周期内交替读写布局属性导致浏览器反复强制同步布局；用缓存值 + rAF 读写分离、ResizeObserver |
| 778 | 长任务如何优化？ | 拆分为 50ms 以下时间片（scheduler.postTask/requestIdleCallback）、Web Worker 移出计算、异步化解析与高亮、懒执行非关键逻辑 |
| 779 | 为什么 CSS 会阻塞渲染？如何优化？ | CSSOM 未构建完不渲染（避免 FOUC），且可能阻塞后续 JS；内联关键 CSS、异步加载非关键 CSS（`media`/preload+onload）、精简选择器 |
| 780 | JS 阻塞解析怎么办？ | `defer`（顺序执行、DOMContentLoaded 前）、`async`（下载完即执行、无顺序）、动态脚本、type=module 默认 defer、放到 body 末尾 |
| 781 | 如何做资源缓存策略？ | 带 hash 的静态资源 `Cache-Control: immutable` 长缓存，HTML `no-cache`/短缓存；配合 ETag/Last-Modified、Service Worker 与版本化清理 |
| 782 | CDN 缓存如何配置更合理？ | 按路径/后缀分层 TTL，边缘缓存静态资源、HTML 回源，配置缓存键忽略无关 query、开启 Brotli、灰度刷新与预热 |
| 783 | gzip 和 brotli 区别？ | Brotli 压缩率更高（尤文本），解压快但压缩更耗 CPU；可预压缩静态产物，gzip 作兼容兜底，按 `Accept-Encoding` 协商 |
| 784 | 服务端渲染能带来哪些收益？ | 更快 FCP/LCP 与首屏内容、SEO 友好、弱 CPU 设备更稳；代价是服务端成本、水合复杂度与 TTI 可能变差 |
| 785 | 如何优化接口请求性能？ | 合并/批量、缓存与 SWR、预取、分页与按需字段、压缩、HTTP/2/3、连接复用、就近接入与超时控制 |
| 786 | 如何做请求去重与竞态处理？ | 同 key 单飞（in-flight promise 共享）、`AbortController` 取消旧请求、请求序号/`generation` 校验丢弃过期响应 |
| 787 | 虚拟列表如何提升渲染性能？ | 只渲染视口内节点，DOM 数量恒定；需高度缓存、缓冲区与滚动锚定处理不定高与流式增长 |
| 788 | 如何优化大量 DOM 的渲染？ | 虚拟列表/分页、DocumentFragment 批量插入、`content-visibility: auto`、`contain`、减少监听器（事件委托）、避免深层嵌套 |
| 789 | 如何减少主线程计算？ | Web Worker / OffscreenCanvas、WASM 计算、时间片调度、缓存与 memo、避免大对象响应式代理、降采样 |
| 790 | 性能监控指标怎么采集？ | `web-vitals` + PerformanceObserver（longtask/LoAF/layout-shift/LCP）+ `performance.mark/measure`，`sendBeacon` 批量上报，按分桶看 P95 |
| 791 | 怎么做性能分析定位瓶颈？ | Performance 面板录制 trace 看长任务/布局/绘制、Lighthouse 实验室数据 + RUM 交叉验证、Memory 堆快照、Network 瀑布图 |
| 792 | 如何保证优化效果可衡量？ | 优化前建基线与对照组（A/B 或 Feature Flag），固定设备/网络/数据量，看 P50/P95 与业务指标，CI 设回归门禁 |
| 793 | 前端常见安全问题？ | XSS、CSRF、点击劫持、CORS 配置错误、依赖供应链风险、敏感信息泄漏、原型污染、开放重定向 |
| 794 | XSS 有哪几种类型？ | 存储型（落库）、反射型（URL/响应回显）、DOM 型（前端脚本把不可信数据写入危险 sink） |
| 795 | 如何防御 XSS？ | 输出编码/转义、避免 `innerHTML`/`v-html`（必要时 DOMPurify）、CSP、`httpOnly` cookie、输入校验、框架默认转义、可信类型 Trusted Types |
| 796 | 什么是 CSP？怎么用？ | 内容安全策略：通过响应头/`meta` 的 `script-src`/`style-src`/`connect-src` 等白名单限制资源来源，配合 nonce/hash 与 `report-uri` 上报违规 |

### 4.4 前端工程化（918–945）

| # | 题目 | 参考答案要点 |
| --- | --- | --- |
| 918 | Vite 为什么快？ | 开发期基于原生 ESM 按需提供模块、免打包启动，依赖用 esbuild 预构建，HMR 只更新变更模块 |
| 919 | Vite 和 Webpack 区别？ | Vite 开发不打包、启动与热更快、生产用 Rollup；Webpack 全量构建但生态与复杂场景可配置性更强 |
| 920 | HMR 原理？ | 文件变更 → 构建工具计算模块边界 → 通过 WebSocket 推送更新消息 → 运行时替换模块逻辑而不刷新页面，超出边界则降级刷新 |
| 921 | Babel 的作用？ | 把新语法转换为兼容代码、编译 JSX/TS、配合 preset 与插件注入 polyfill/helper |
| 922 | babel-polyfill 和 runtime 区别？ | polyfill 污染全局、体积大；`@babel/plugin-transform-runtime` 按需引入 helper 且隔离作用域，适合库开发（注意 core-js 版本） |
| 923 | Tree Shaking？ | 删除未被使用的导出代码，依赖 ESM 静态结构与 `sideEffects` 标记，需避免顶层副作用与 `import *` 全量引用 |
| 924 | npm、yarn、pnpm 区别？ | pnpm 用硬链接共享存储、节省空间且严格依赖隔离（无幽灵依赖）；yarn 有 PnP/workspace；npm 生态最原生 |
| 925 | lock 文件有什么用？ | 锁定依赖树的精确版本与完整性哈希，保证不同环境/时间安装结果一致，配合 `--frozen-lockfile` 用于 CI |
| 926 | `^` 和 `~` 区别？ | `^` 允许次版本与补丁更新（不跨大版本），`~` 只允许补丁更新；生产建议锁文件精确控制 |
| 927 | 如何做 Monorepo？ | pnpm workspace / Turborepo / Nx 管理多包，共享配置与依赖、任务编排与增量缓存、统一版本发布（changesets） |
| 928 | 前端如何做代码规范？ | ESLint + Prettier + Stylelint + commitlint + husky/lint-staged + EditorConfig，配置包化复用，CI 兜底全量检查 |
| 929 | Git 提交规范怎么做？ | 约定 `type(scope): subject` 的 Conventional Commits，用 commitlint 在 commit-msg 校验，Commitizen 交互式生成，便于 changelog 与版本语义化 |
| 930 | CI/CD 包含哪些环节？ | 安装依赖与缓存 → lint/typecheck/test → 构建 → 产物上传与部署 → 冒烟/回归 → 灰度与回滚 |
| 931 | 前端如何部署？ | 静态资源传 CDN/对象存储、HTML 由 Nginx 托管并配置缓存与 SPA fallback，容器化多阶段构建，版本化发布与秒级回滚 |
| 932 | 多环境配置如何管理？ | `.env.*` 按环境注入变量、构建时替换，敏感配置由服务端/密钥管理下发，同一镜像多环境复用（运行时配置） |
| 933 | 生产 sourcemap 怎么处理？ | 生成但不上公开目录（`hidden-source-map`），上传监控平台用于还原堆栈，访问受控并定期清理 |
| 934 | 微前端？有哪些方案？ | 把多个独立应用组合成整体：iframe、qiankun/single-spa（基座 + 沙箱）、Module Federation、Web Components，需解决隔离与共享依赖 |
| 935 | Module Federation 原理？ | 运行时共享模块：远程应用暴露模块清单，宿主按需动态加载并共享依赖版本，支持独立构建与部署 |
| 936 | 前端如何做灰度发布？ | 按用户/比例分流、CDN 多版本并存、特性开关动态下发、监控指标看门狗与快速回滚 |
| 937 | 如何做单测与 E2E？ | Jest/Vitest + Testing Library 覆盖逻辑与组件，Cypress/Playwright 覆盖关键链路；AI 场景用 mock SSE 流覆盖断线/中断/工具调用 |
| 938 | 前端监控体系包括哪些？ | 性能监控、错误监控、接口监控、资源与白屏检测、用户行为与日志、告警与归因（traceId 串联） |
| 939 | 性能预算与 CI 卡口？ | 设定包体积与 LCP/INP 阈值，用 bundlesize / Lighthouse CI 在 PR 阶段阻断超标合并，趋势看板追踪 |
| 940 | 第三方 SDK 体积与加载？ | 异步加载、按需初始化、独立分包、设置超时与降级、CDN 复用缓存、评估体积收益比 |
| 941 | 配置化与低代码？ | 把页面结构抽象为 schema，用渲染器 + 编辑器驱动，需边界可控（组件注册表、权限、表达式沙箱、版本与回滚） |
| 942 | 组件库工程化？ | Monorepo 管理、按需打包（ESM/CJS）与 `sideEffects`、类型声明、文档站、变更日志、视觉回归与按需样式 |
| 943 | 如何保证多端一致性？ | 统一设计 token 与组件层、抽离业务逻辑为跨端 core、按端做适配层，契约测试与设计走查 |
| 944 | 国际化工程化？ | 词条抽取与 key 管理、翻译平台对接、按语言分包懒加载、时间/数字/货币 Intl 处理、RTL 与字体适配、CI 检查漏译 |
| 945 | 依赖安全与版本治理？ | 锁定版本与 lock 文件、定期 `npm audit`/SCA 扫描与分级升级、SBOM、限制新依赖引入、Renovate 自动 PR 与灰度验证 |

---

## 五、面试使用建议

### 5.1 高频考点地图

| 能力域 | 必背关键词 | 常被追问的「为什么」 |
| --- | --- | --- |
| 流式可靠性 | `lastEventId`、指数退避、消息去重、`TextDecoder({stream:true})`、`AbortController`、背压 | 为什么 SSE 比 WebSocket 更适合一问一答？断线后已生成文本怎么不丢？ |
| 类型安全 | 泛型 + 条件类型、可辨识联合、`unknown` + Zod、`satisfies`、品牌类型 | 为什么模型返回不能 `as` 断言？如何做多供应商响应统一？ |
| 渲染性能 | 虚拟列表、rAF 批处理、增量 Markdown、渲染预算、`content-visibility`、INP/CLS | 100 token/s 时为什么不能逐 token setState？不定高怎么处理？ |
| 状态管理 | 三层分层、状态机、事件溯源、乐观更新与幂等、归一化 + selector | 多 Agent 并发写如何避免竞态？如何回放 badcase？ |
| 架构与安全 | 适配器 + 能力协商、BFF 边界、RAG 引用、脱敏、降级链、CSP/DOMPurify | 密钥为什么不能放前端？模型输出为什么视为不可信输入？ |
| 成本与可观测 | traceId、TTFT、token/s、usage 对账、Feature Flag 实验、熔断 | 怎么定位「慢在模型还是慢在前端」？如何评估一次降级的代价？ |

### 5.2 易错点清单

1. 把 `EventSource` 的自动重连当成「消息不丢」——它只重连，续传要靠服务端 `id:` + `Last-Event-ID` 重放。
2. 用 `fetch` 流时不传 `signal` 就「停止生成」——只是停止读取，服务端仍在计费生成。
3. 每个 chunk 单独 `new TextDecoder().decode()`——中文/emoji 会出现替换字符；必须 stream 模式或字节层累积。
4. 逐 token 全量 `marked.parse()`——O(n²) 长任务，必须分块增量 + 结果缓存。
5. 直接用 `innerHTML`/`v-html` 渲染模型输出——XSS 与半截标签；应净化 + 受控组件。
6. 把模型返回的 `arguments` 当完整 JSON 解析——流式下需累积并按 schema 校验。
7. 前端持有供应商密钥或把敏感文档原文直接拼进 Prompt——权限与合规事故。
8. 用多个布尔量表达生成状态——出现非法态组合，应改用可辨识联合/状态机。
9. 缓存模型请求时 key 漏了 temperature、system prompt 版本或租户——串答与数据泄漏。
10. 只谈优化手段不谈度量与降级——AI 前端岗尤其看重「指标 + 成本 + 兜底」闭环。

### 5.3 一页速答模板

> **场景与约束**（流式/多供应商/弱网/长会话/敏感数据）→ **一句话核心方案** → **3–4 条实现要点**（协议、状态、渲染、安全）→ **关键代码或帧格式** → **权衡与降级**（延迟 vs 成本、观感 vs 帧率）→ **可观测指标**（TTFT、token/s、错误率、成本、INP/CLS）。

---

## 六、图片源与本地副本

解析所用高清原图（1242×1656）与 1080 宽正文图已保存到工作区：

- 高清原图：`D:\zl\WorkBuddy\2026-12-29-15-07-32\wx_imgs_hd\hd_01.jpg` … `hd_11.jpg`
- 正文图：`D:\zl\WorkBuddy\2026-12-29-15-07-32\wx_imgs\img_01.jpg` … `img_12.jpg`
- 分区裁剪（便于逐字核对）：`D:\zl\WorkBuddy\2026-12-29-15-07-32\wx_crops\`

图片原始地址（`/640` 为正文引用版，改为 `/0` 可取高清原图）：

```text
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBr8GKQicKJvSyV748jX9CUicqv6cD7UZia4iaE2bQqBujypdMJicTVXIBKyUTUziaVqTFTribI2U8vSTVOgEibXicVz74Z8dOpSk8terncw/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/sz_mmbiz_jpg/g8Nu8jRINBr1iaUNLyMWULgkoDFbgPwEOrOibibLT7RIbV8Kt3lpfdrMOr7iaKbSem44f3wg5PXa517umsOJlvzw7oeMibJA0Uc4Lo9J5pEWTvnk/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBqS5BEezoaSxoOMyibPyBScic4wYCN0FKExiaRiaVpGMk5Cia6ULiaEWp55PvLicE5AIiaVicSY03BDgh4vE0T2LJdSQvmFzeugCWhvmhC0/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/sz_mmbiz_jpg/g8Nu8jRINBq8sibicsmEmFAxMdnpnHlmbT02p2BM987dlCibj7Z7052aa37JBYLOH85Idrk5SgFIg609PiajG5J5FEUy3eSwMWIPXh12uN7QyrQ/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBoulOYgibdTm6fXQFX6JpUc7xtxGwF7YwKYLhHuU682KFKhaWCd1tDUiblNznbs0uw5RwNruJYdzz1Vw7gkoytGSOm24iawsyD1R4/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBpZLfbBKTvtf5as5PrLPV3SjL3AfY61ibI7kr7icM9J8qCHPa092Ybnsb1RjP4bmibqT3JdHJbb56PT8OIO2v7Saz32WBAffHEeaM/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/sz_mmbiz_jpg/g8Nu8jRINBoJPLQ24iaRDQcNRkCACnpNYqa5f9I9hQRmXTvGI7mxrRp3CQdlkuPmLDMpI29QYhkmc5wnjB9yom1D72siawtP4FVDU9aO07ibcc/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBo7ZLYqhXq2phmC4AIQKK3GvlxnvTbibt7aY3ea4ib0qBibWU8ic7etX33XpwnJQecQ9LkFRW9c3PkibCrUupx9Z6YBWraXib1mMo8QA/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/sz_mmbiz_jpg/g8Nu8jRINBpBIcdTJqJHDMXw1WPeJt0DSMp4NgzdJXSvibqv4EjHjET95TK83fGLraAjAnprC2hFwwZclWETicrCCN4ITbXBZfebKf4RdK3Ms/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBpdGLeScPiaraia05N2GiaJCTUjX4EMV0hUuxhWxu1QXY7M50bYaOPOJrhahXgPf5VM6GtbFNKfo0SBmm7NlSDmHLp0lnbg2gMJ0Q/640?wx_fmt=jpeg
https://mmbiz.qpic.cn/mmbiz_jpg/g8Nu8jRINBpypWcQiaSo8cqYDAA80xYh64kicq4sFlbZHo1Fq1Xf98x0N6YFlThl5eEuShU0Fd8EBdknJLy9CKicicwoKSnk8hFCicqncczl9ZB4/640?wx_fmt=jpeg
```

> 说明：题目文字按图片可辨识内容转录，被答案卡片遮挡或图片底部裁切处已按上下文补全并标注；参考答案为结合前端工程与 AI 应用实践整理的原创作答，非原文答案抄录（原文示例答案的骨架已在第三节复原）。





