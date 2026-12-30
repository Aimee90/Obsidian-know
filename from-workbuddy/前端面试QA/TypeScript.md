# 飞书前端整理 - TypeScript（31 题详解）

> 来源：图片《飞书前端整理-TypeScript》面试题清单，共 31 题。
> 整理方式：逐题给出「一句话结论 → 原理拆解 → 代码/流程 → 面试加分点」，按面试口述顺序组织。
> 题目文字按原图转录（含原图笔误，如 `Typesaipt` → `TypeScript`、`Dedare` → `declare`、`tsconfq.json` → `tsconfig.json`、`objToAray` → `objToArray`），明显笔误在括号中标注；原图存在多组重复/近似题（2/11、4/16、10/25、15/17、19/23、20/30），均保留独立题号并补增量角度；第 6、18 题原图未给出代码与函数签名，按常见考法补全并在题内标注。
> 整理日期：2026-12-03

---

## 目录

| # | 题目 | # | 题目 |
| --- | --- | --- | --- |
| 1 | 命名空间与模块 | 17 | 类是什么 / 如何定义 |
| 2 | TS 与 JS 的区别 | 18 | 补全 objToArray |
| 3 | 泛型 | 19 | 判断入参是否数组 |
| 4 | 声明变量的方式 | 20 | 内置数据类型 |
| 5 | 方法重载 | 21 | any 与 unknown |
| 6 | 实现 sleep | 22 | unknown 收窄 |
| 7 | `is` 关键字 | 23 | 判断数组（再考） |
| 8 | 访问修饰符 | 24 | tsconfig.json |
| 9 | 继承 | 25 | `declare` 关键字 |
| 10 | `declare` 关键字 | 26 | 枚举 |
| 11 | TS 与 JS 区别（再考） | 27 | TS 主要特点 |
| 12 | 类类型接口 | 28 | 方法重写 |
| 13 | never 与 void | 29 | 映射文件 |
| 14 | interface 与 type | 30 | 类型有哪些 |
| 15 | 类及其特性 | 31 | 检查 null / undefined |
| 16 | 变量声明（再考） |  |  |

---

## 1. 说说对 Typescript 中命名空间与模块的理解？区别？（「Typescript」规范写作「TypeScript」）
### 一句话结论
**命名空间（namespace）是 TS 早期在全局作用域上用 IIFE 模拟的「逻辑分组」，ES Module 才是基于文件、自带作用域隔离与依赖关系的官方模块化方案，现代项目应只用 ES Module。**

### 原理拆解
1. 判定依据：一个 `.ts` 文件只要出现顶层 `import`/`export`，就是「文件模块」，内部声明默认私有；没有任何 `import`/`export` 时是「全局脚本」，顶层声明会污染全局。`namespace` 常用于后者，把一组变量/函数/类挂到同一个名字下以缓解全局命名冲突。
2. 编译产物：`namespace Utils { export function add(){} }` 会被编译成 IIFE：`var Utils; (function(Utils){ ... })(Utils || (Utils = {}))`，靠闭包和全局对象承载，多个同名 namespace 靠声明合并与脚本加载顺序拼接，本质是运行时的对象拼装。ES Module 则编译成符合 ESM/CJS 规范的导出语句，由打包器或运行时解析依赖，静态可分析、支持 tree-shaking。
3. 权衡：namespace 不表达依赖关系，要靠 `/// <reference path="..." />` 保证加载顺序；无法按需加载、无法被 bundler 优化，且与全局脚本强绑定，跨文件同名合并还会带来隐式耦合。
4. 版本与现实：ES2015 之后 ESM 成为语言标准；TS 自身的 `declare global`、模块内 `declare module` 才是扩展全局与给无类型模块补声明的正道。官方与主流 lint 规则（`@typescript-eslint/no-namespace`）都不推荐再用 namespace 组织业务代码。

### 代码示例
```ts
// 旧式 namespace：编译后是 IIFE + 全局对象
namespace Utils {
  export function add(a: number, b: number): number {
    return a + b;
  }
}
Utils.add(1, 2);

// 编译产物近似（示意）
// var Utils;
// (function (Utils) {
//   function add(a, b) { return a + b; }
//   Utils.add = add;
// })(Utils || (Utils = {}));

// 现代写法：文件即模块
export function add(a: number, b: number): number {
  return a + b;
}

// 模块内安全地扩展全局（补声明，而非用 namespace 组织代码）
export {};
declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}
```

### 面试加分点
- `namespace` 里的 `export` 只是把成员挂到命名空间对象上，和 ES Module 的 `export` 语义完全不同；同名 namespace 会跨文件声明合并。
- 只有在 `.d.ts` 里给 UMD 全局库（jQuery、dayjs 的全局脚本用法）补类型时，`declare namespace` 仍有价值；业务代码里用会被 lint 拦下。
- `declare global` 只能出现在模块文件中；`declare module 'x' { ... }` 是模块增强，与命名空间不是一回事。
---

## 2. 说说你对 Typescript 的理解？与 javascript 的区别？（「Typescript」规范写作「TypeScript」，「javascript」规范写作「JavaScript」）
### 一句话结论
**TypeScript 是 JavaScript 的超集，核心增量是一套只在编译期生效的静态类型系统；它经过类型擦除产出纯 JS，不带来运行时开销，也不改变 JS 的运行时语义。**

### 原理拆解
1. 定位：任何合法 JS 都是合法 TS，类型是渐进式、可选的。TS = JS + 静态类型 + 类型层语法（interface、type、泛型、enum、装饰器、访问修饰符等）。`tsc` 只做两件事：类型检查，以及按 `target` 做语法降级转译。
2. 编译期检查：类型错误在开发与 CI 阶段暴露，不必等到线上 `undefined is not a function`。「静态」的含义是不运行代码就能推断与校验。
3. 类型擦除：类型注解、接口、type 别名、泛型、`as` 断言、访问修饰符在 emit 后全部消失；`enum` 与带运行时语义的装饰器是少数会生成 JS 的例外。因此 TS 本身不会让代码变慢、包变大。
4. 类型系统形态：TS 是结构化类型（structural typing，鸭子类型），只要形状匹配就兼容，无需显式 `implements`；Java/C# 是名义类型（nominal）。这让 TS 贴合 JS 的对象字面量与 duck typing 习惯，代价是「两个同形状的接口」无法 nominal 区分（需用 brand 类型模拟）。
5. 边界：类型不校验运行时数据，IO 边界（`JSON.parse`、接口响应、`any` 来源）仍需运行时校验（如 zod）。`strict`、`noImplicitAny`、`strictNullChecks` 决定检查强度。

### 代码示例
```ts
// 结构化类型：按形状匹配，不需要 implements
interface Point {
  x: number;
  y: number;
}
function distance(p: Point): number {
  return Math.sqrt(p.x * p.x + p.y * p.y);
}
distance({ x: 1, y: 2 });
// @ts-expect-error 对象字面量直接传参触发多余属性检查
distance({ x: 1, y: 2, z: 3 });
const extra = { x: 1, y: 2, z: 3 };
distance(extra);              // 变量传入则兼容，体现结构化类型

// 类型擦除：emit 后只剩纯 JS
// function distance(p) {
//   return Math.sqrt(p.x * p.x + p.y * p.y);
// }

// 渐进式逃生口：any 关闭整条链路的检查
let loose: any = JSON.parse('{"n": 1}');
loose.n.toFixed(2);

console.log(distance({ x: 3, y: 4 }), loose.n);
```

### 面试加分点
- 「TS 是强类型」不严谨：它是静态类型 + 结构化类型，且留有 `any`/断言等逃生口，强度由 `strict` 配置决定。
- `unknown` 比 `any` 安全，使用前必须收窄；`any` 会双向传染，把周边推断全部退化。
- `satisfies`（TS 4.9+）、`as const`、类型守卫能在不增加运行时代码的前提下提升推断精度；运行时数据校验必须另做，别把编译期类型当校验。
---

## 3. Typescript 中泛型是什么？（「Typescript」规范写作「TypeScript」）
### 一句话结论
**泛型是把「类型」当作参数传入，让函数/接口/类在复用逻辑的同时保留精确的输入输出类型关系；编译后同样被擦除，不产生运行时开销。**

### 原理拆解
1. 动机：不用泛型只能写死具体类型，或退化成 `any`。`function id(v: any): any` 返回值丢失类型，`id(42).toFixed()` 既无提示也不安全。泛型 `<T>(v: T): T` 建立「返回类型 = 入参类型」的约束关系。
2. 形态：泛型函数 `<T>(arg: T) => T`、泛型接口 `interface Resp<T>`、泛型类 `class Box<T>`、泛型类型别名；支持多个参数 `<K, V>`、默认类型 `<T = unknown>`、约束 `<T extends Constraint>`。
3. 推断与显式：调用时通常不写 `<number>`，编译器从实参推断 T；推断不出或需要固定类型时才显式指定。约束 `extends` 限定 T 必须具备某些成员，从而在函数体内安全访问，如 `T extends { length: number }` 才能读 `.length`。
4. 泛型 vs any：any 是「放弃检查」，泛型是「延迟具体化并保持关系」；泛型内部对 T 只能做约束允许的操作，不能直接 `value.toFixed()`，除非 `T extends number`。
5. 擦除与版本：运行时没有 T，不能 `new T()`、`typeof T`、`instanceof T`；需要运行时类型信息要显式传构造函数。TS 5.0+ 增加 `const` 类型参数 `<const T>`，用于保留字面量推断精度。

### 代码示例
```ts
// 泛型函数 + 类型推断
function identity<T>(value: T): T {
  return value;
}
const n = identity(42);            // 推断 T = number
const s = identity<string>('x');   // 显式指定 T = string

// 约束 extends
function lengthOf<T extends { length: number }>(arg: T): number {
  return arg.length;
}
lengthOf('hello');
lengthOf([1, 2, 3]);

// 默认类型 + 泛型接口 + 泛型类
interface ApiResponse<T = unknown> {
  code: number;
  data: T;
}
class Box<T> {
  constructor(public value: T) {}
  map<U>(fn: (v: T) => U): Box<U> {
    return new Box(fn(this.value));
  }
}
const r: ApiResponse<{ id: number }> = { code: 0, data: { id: 1 } };
const b = new Box(1).map((v) => v.toFixed(2));  // Box<string>

console.log(n, s, lengthOf('ab'), r.code, b.value);
```

### 面试加分点
- 泛型默认推断会做字面量拓宽；`const` 类型参数（TS 5.0）可让 `identity({ x: 1 })` 保留字面量类型，常与 `as const` 对比提问。
- 约束 `T extends string | number` 与直接写联合参数不同：前者在 T 多次出现之间保持同一具体类型，后者不保持关联。
- 泛型配合条件类型 `T extends X ? A : B` 能表达更精确的输入输出映射，通常比堆一长串重载签名更易维护。
---

## 4. TypeScript 中有哪些声明变量的方式？
### 一句话结论
**变量声明沿用 JS 的 var/let/const，TS 在此基础上叠加类型注解、类型推断、类型断言与 `as const` 字面量收窄；`declare` 只作环境声明，不产生任何值。**

### 原理拆解
1. 基础声明：`var`（函数作用域、提升）、`let`（块作用域）、`const`（块作用域、不可重新赋值）。注意 `const` 声明的基础类型会推断为字面量类型，`let` 会拓宽为 `number`/`string`，这是字面量拓宽（widening）规则。
2. 类型注解 vs 推断：`let x: number` 显式标注；`let y = 1` 由初始化值推断，多数情况无需注解。注解主要用于「先声明后赋值」、函数参数与返回值，以及约束对象形状。
3. 类型断言：`expr as T` 与 `<T>expr` 等价，但 `<T>` 在 `.tsx` 中与 JSX 冲突，故统一用 `as`。断言只是「告诉编译器我比你懂」，不做运行时转换；完全无重叠的类型需先转 `unknown` 再断言。
4. 字面量收窄：`as const` 把对象/数组整体深度转为 `readonly` + 字面量类型，常用于配置项、元组与联合类型的来源，配合 `typeof` 可反推类型。
5. 解构标注：类型写在整个模式之后 `const { a, b }: T = obj`，容易误写成给每个变量单独加类型。
6. `declare`：`declare const X: string` 只声明「运行时已存在」，不赋值、不 emit；与 `const X = 'v'`（有值、会产出 JS）本质不同。

### 代码示例
```ts
// 1. 注解 / 推断 / 字面量拓宽差异
let count: number = 0;
let label = 'hello';           // 推断 string
const version = 3.14;          // 推断为字面量类型 3.14
const method = 'GET' as const; // 字面量类型 'GET'
const pair = [1, 2] as const;  // readonly [1, 2]

// 2. 断言：优先 as，<T> 在 .tsx 不可用
const raw: unknown = JSON.parse('{"id": 7}');
const id = (raw as { id: number }).id;
let value: unknown = 'abc';
const len = (<string>value).length;

// 3. 解构标注写在整个模式后
function greet(user: { name: string; age: number }): string {
  const { name, age }: { name: string; age: number } = user;
  return name + ':' + age;
}

// 4. 先声明后赋值必须注解
let pending: string | undefined;
pending = 'done';

// 5. declare：只给编译器看，零 JS 产出（通常放 .d.ts）
declare const APP_VERSION: string;

console.log(count, label, version, method, pair, id, len, greet({ name: 'a', age: 1 }), pending);
```

### 面试加分点
- `const x = { a: 1 }` 的属性仍可修改（const 只锁绑定），要深冻结用 `as const` 或 `Object.freeze`。
- `as` 不是运行时转换；`expr as any as T` 是绕过检查的危险信号。`satisfies`（TS 4.9+）能在保留精确推断的同时校验形状，常比注解更优。
- 断言与注解的区别：注解是「要求值必须满足」且编译器会验证；断言是「强制按此类型解释」，可能骗过编译器，把错误延迟到运行时。
---

## 5. 什么是 Typescript 的方法重载？（「Typescript」规范写作「TypeScript」）
### 一句话结论
**方法重载是「多条精确的函数签名 + 一条宽泛的实现签名」，让同一函数按不同入参返回不同类型；实现签名对调用方不可见，且只有函数声明与类方法能重载。**

### 原理拆解
1. 结构：若干条 `function f(x: A): R1;`（只有签名、无函数体）在前，最后一条 `function f(x: A | B): R1 | R2 { ... }` 是唯一实现。调用方只看到重载签名，实现签名不参与重载决议。
2. 决议规则：自上而下匹配，第一个匹配的签名生效，因此要把更具体的签名放前面（如字面量联合放在宽泛 `string` 之前）。实现签名必须兼容所有重载签名：参数能接收全部入参，返回要覆盖全部返回类型。
3. 与联合参数的区别：`f(x: A | B): R1 | R2` 只有一个签名，返回值是联合，丢失「A→R1、B→R2」的对应关系；重载保留精确映射，IDE 提示更准。代价是签名冗余，且实现内部仍需自行收窄。
4. 适用边界：只能用于函数声明、类方法、接口中的调用签名/方法签名；箭头函数不能写重载签名，可用「定义多个调用签名的接口或类型」来承接一个函数声明。类方法重载同样遵循「实现签名不可见」。
5. 替代方案：条件类型 + 泛型常比一长串重载更可维护；但涉及不同参数个数、可选参数或 DOM 风格 API 时，重载更直观。

### 代码示例
```ts
// 重载签名（对外可见）
function parse(input: string): number;
function parse(input: number): string;
function parse(input: boolean): { ok: boolean };
// 实现签名（对外不可见）
function parse(input: string | number | boolean): number | string | { ok: boolean } {
  if (typeof input === 'string') return Number(input);
  if (typeof input === 'number') return String(input);
  return { ok: input };
}

const a = parse('42');    // number
const b = parse(42);      // string
const c = parse(true);    // { ok: boolean }
// @ts-expect-error 没有 object 重载，实现签名也不可见
parse({});

// 类方法重载
class Formatter {
  format(v: Date): string;
  format(v: number): string;
  format(v: Date | number): string {
    return v instanceof Date ? v.toISOString() : v.toFixed(2);
  }
}

// 箭头函数不能写重载，可用多个调用签名的接口描述其类型
interface Overloaded {
  (x: string): number;
  (x: number): string;
}
function overloadedImpl(x: string): number;
function overloadedImpl(x: number): string;
function overloadedImpl(x: string | number): number | string {
  return typeof x === 'string' ? Number(x) : String(x);
}
const fn: Overloaded = overloadedImpl;

console.log(a, b, c, new Formatter().format(1), fn('1'));
```

### 面试加分点
- 实现签名不能被外部调用，传入「仅实现签名支持」的类型会报「没有匹配的重载」；实现签名参数常用联合或 `unknown` 兜底。
- 重载决议按顺序取第一个匹配，具体签名必须排在宽泛签名之前，否则永远匹配不到。
- 方法参数采用双变（bivariance）检查，是 TS 的历史妥协，事件回调式方法容易出现「看似不兼容却通过」的情况；能用泛型 + 条件类型表达时优先泛型。
---

## 6. 请实现下面的 sleep 方法
> 注：原图题干「下面的 sleep 方法」未附示例代码，此处按常见考法补全为：实现 `function sleep(ms: number): Promise<void>`，并给出 async/await 调用方式。

### 一句话结论
**用 Promise 包裹 setTimeout，在定时器回调里调用 resolve，返回 `Promise<void>`，即可用 `await sleep(ms)` 实现非阻塞等待。**

### 原理拆解
1. 返回值必须是 Promise：sleep 的语义是「未来某个时刻完成」，只有 Promise 能被 await；同步 `while (Date.now() - start < ms) {}` 会阻塞主线程、卡死 UI 与事件循环，是错误答案。
2. 类型 `Promise<void>`：不向调用方传递值，所以 resolve 不接收有意义的参数。用 `setTimeout(() => resolve(), ms)` 包一层箭头最稳，避免把定时器回调参数误当成 Promise 的值。
3. 类型细节：resolve 的签名是 `(value: void | PromiseLike<void>) => void`，而 setTimeout 回调签名是 `(...args: any[]) => void`，在部分 lib 定义下直接传 `resolve` 会因参数不匹配被拒；包一层箭头同时规避此问题。
4. 进阶权衡：可取消（`AbortSignal`）、超时、清理定时器避免泄漏、毫秒精度（`setTimeout` 只保证最小延迟，不保证精确）。Node 可用 `node:timers/promises` 的 `setTimeout(ms)` 直接得到 Promise；SSR 与单测常用假定时器替换。
5. 与 async 语法：任何返回 Promise 的函数都可标 `async`，但 sleep 本身没有 `await`，无需 async；调用方 `async function demo()` 里 `await sleep(1000)` 才暂停该异步函数的后续执行，且不阻塞事件循环。

### 代码示例
```ts
function sleep(ms: number): Promise<void> {
  return new Promise<void>((resolve) => {
    setTimeout(() => resolve(), ms);
  });
}

// 带取消能力的版本
function sleepWithSignal(ms: number, signal?: AbortSignal): Promise<void> {
  return new Promise<void>((resolve, reject) => {
    if (signal?.aborted) {
      reject(new DOMException('aborted', 'AbortError'));
      return;
    }
    const timer = setTimeout(() => {
      signal?.removeEventListener('abort', onAbort);
      resolve();
    }, ms);
    function onAbort(): void {
      clearTimeout(timer);
      reject(new DOMException('aborted', 'AbortError'));
    }
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}

async function demo(): Promise<void> {
  console.log('start');
  await sleep(1000);
  console.log('after 1s');
}
demo();

const controller = new AbortController();
sleepWithSignal(5000, controller.signal).catch(() => console.log('cancelled'));
controller.abort();
```

### 面试加分点
- `setTimeout(resolve, ms)` 在严格类型下可能因回调签名不兼容报错，包一层 `() => resolve()` 更稳；`resolve` 也不接受额外实参。
- `await` 只暂停当前 async 函数，不阻塞事件循环；`Promise.all` 里多个 sleep 是并发，不是串行累加。
- 高频追问：加 AbortSignal 取消、清理定时器与监听器避免泄漏、Node 用 `node:timers/promises`、单测用 fake timers。
---

## 7. Typescript 中的 is 关键字有什么用？（「Typescript」规范写作「TypeScript」）
### 一句话结论
**`is` 用于声明类型谓词（type predicate）`arg is T`，把返回 boolean 的函数升级为自定义类型守卫，让编译器在 if 分支里自动收窄类型。**

### 原理拆解
1. 语法与位置：`is` 只能出现在函数/方法的返回类型注解处，形式为 `parameterName is Type`；`parameterName` 必须是该函数的一个参数，`Type` 必须可赋给该参数的声明类型（或其子类型），函数体必须返回 boolean。
2. 机制：普通 `boolean` 返回值不会触发收窄，TS 不知道 true 代表什么；写成 `value is string` 后，`if (isString(x))` 的 true 分支把 x 收窄为 string，false 分支按排除法收窄。控制流分析（CFA）据此生效，直接决定能否访问 `.toUpperCase()`。
3. 内置对比：`Array.isArray(arg)` 的 lib 签名是 `arg is any[]`，`typeof x === 'string'`、`instanceof`、`in` 都是语言级守卫；`is` 让开发者给任意自定义判断补齐同等收窄能力，如判别联合、DTO 校验。
4. 重要边界：谓词是「开发者对编译器的承诺」，编译器不校验函数体是否真的保证了该类型。写 `return true` 或把 `'meow' in pet` 写反都能编译，错误承诺会在运行时炸，这是类型系统的信任边界。
5. 版本与近亲：TS 4.4+ 支持把谓词结果赋给 const 布尔别名再做推断；断言函数 `asserts x is T` 用抛异常代替返回 false，适合「不合法就中断」的边界校验。

### 代码示例
```ts
// 自定义类型守卫
function isString(value: unknown): value is string {
  return typeof value === 'string';
}
function print(value: unknown): void {
  if (isString(value)) {
    console.log(value.toUpperCase()); // 收窄为 string
  } else {
    console.log(typeof value);        // 仍为 unknown
  }
}

// 判别联合 + 谓词
interface Cat { meow(): void }
interface Dog { bark(): void }
function isCat(pet: Cat | Dog): pet is Cat {
  return 'meow' in pet;
}
function handle(pet: Cat | Dog): void {
  if (isCat(pet)) pet.meow();
  else pet.bark();
}

// 危险示范：编译器信任谓词，不校验实现（勿这样写）
function alwaysTrue(x: unknown): x is string {
  return true;
}

// 断言函数：失败时抛异常
function assertString(value: unknown): asserts value is string {
  if (typeof value !== 'string') throw new Error('not a string');
}
const raw: unknown = 'ok';
assertString(raw);
console.log(raw.toUpperCase());

print('hi');
handle({ meow() { console.log('meow'); } });
console.log(alwaysTrue(1));
```

### 面试加分点
- 谓词类型必须是参数类型的子类型，写 `value is number` 而参数是 string 会报错；`unknown` 与联合类型参数最常用。
- false 分支的排除收窄只对联合有效，对 `unknown`/`any` 无效（仍是 `unknown`/`any`）。
- 谓词不校验运行时，生产代码应配合 zod 等 schema 让守卫内部真正做检查；`asserts` 版本更适合边界校验，且要求被断言变量有显式类型注解。
---

## 8. Typescript 支持的访问修饰符有哪些？（「Typescript」规范写作「TypeScript」）
### 一句话结论
**TS 提供 public / private / protected / readonly 四个编译期修饰符，外加参数属性语法；其中只有 ECMAScript 的 `#` 私有字段才是运行时真私有。**

### 原理拆解
1. `public`：默认，成员在任何位置可访问；显式写出多用于可读性，编译后无任何痕迹。
2. `private`：仅声明它的类内部可访问，子类与实例外部都不可访问；TS 只在编译期报错，编译后是普通属性，运行时 `(obj as any).token` 或 `obj['token']` 仍能拿到，属于「约定式私有」。
3. `protected`：类内部与子类可访问，实例外部不可；常用于模板方法模式给子类留扩展点。private/protected 只影响类型检查，不影响 JS 原型链。
4. `readonly`：禁止对属性重新赋值，只检查一层、不深度冻结对象内容；可在声明处或构造函数中初始化。只读数组要用 `ReadonlyArray<T>` 或 `readonly T[]`。
5. 参数属性：`constructor(public name: string, private id: number)` 在参数上加修饰符，等价于声明同名属性并在构造时赋值，减少样板代码，但会略微降低可读性。
6. `#` 私有字段（ES2022 / TS 3.8+）：`#secret` 是语言级真私有，类外访问会语法报错，运行时也抛错，不能被 `[]` 绕过，不支持参数属性写法，子类也不能同名覆盖。选型建议：库对外封装用 `#`，框架内部约定用 `private`。

### 代码示例
```ts
class User {
  public id: number = 1;                 // 默认 public
  private token: string = 'abc';
  protected role: string = 'user';
  readonly createdAt: Date = new Date();

  constructor(public name: string) {}    // 参数属性

  getToken(): string {
    return this.token;                   // 类内可访问 private
  }
}

class Admin extends User {
  getRole(): string {
    return this.role;                    // 子类可访问 protected
    // return this.token;               // 编译错误：private 不可访问
  }
}

const u = new User('tom');
console.log(u.id, u.name, u.getToken(), new Admin('root').getRole());
// console.log(u.token);                // 编译错误，但运行时属性其实存在
console.log((u as any).token);          // 证明 private 只是编译期约束

class Vault {
  #secret = 'key';                      // 运行时真私有，需 target >= ES2015
  reveal(): string {
    return this.#secret;
  }
}
const v = new Vault();
console.log(v.reveal());
// console.log(v.#secret);              // 语法错误，类外不可访问
```

### 面试加分点
- `private` 子类不可见但编译后属性仍在实例上；不同类的同名 private 成员之间互不兼容，是结构化类型系统里少见的名义化特例。
- `#` 字段不会被 `Object.keys` 与 `JSON.stringify` 枚举，`private` 会正常序列化，敏感字段别只靠 private 藏。
- `readonly` 只防重新赋值不防修改内部；`override`（TS 4.3+ / `noImplicitOverride`）能防止子类误写方法名，与 protected 搭配做模板方法很常见。
---

## 9. 如何在 Typesaipt 中实现继承？（原题笔误：Typesaipt → TypeScript）
> 注：题干「Typesaipt」为「TypeScript」的拼写笔误。

### 一句话结论
**用 `extends` 实现类单继承（配 `super` 调用父类构造、`override` 重写方法），用 `implements` 实现多个接口的类型契约，抽象类 `abstract` 用于定义「有实现 + 强制子类实现」的骨架。**

### 原理拆解
1. 基本语法：`class Child extends Parent`。派生类构造函数中必须先调用 `super(...)` 才能使用 `this`（这是 JS 类语义，TS 会静态报错）；子类通过 `super.method()` 复用父类实现。省略 constructor 时会隐式生成转发构造。
2. 重写：子类同名方法即覆盖，建议加 `override` 关键字（TS 4.3+，配合 `noImplicitOverride` 可在父类改名时立刻暴露失配）；重写时参数与返回必须兼容父类签名，返回协变。
3. 可见性配合：`protected` 成员是继承体系内的共享扩展点，`private` 成员对子类不可见；抽象类可含 `abstract` 方法/属性，强制子类实现，且自身不能 `new`。
4. 接口实现：`implements` 只做形状检查，不注入任何实现、不产出运行时代码；一个类可 implements 多个接口，用于补足多重能力。接口之间可 `extends` 多个接口，是纯类型层的多继承。
5. 菱形问题：TS/JS 的类只支持单继承，因此没有 C++ 式「同一基类被两条路径继承导致成员二义与重复实例」的菱形缺陷。需要复用多份能力时用 mixin（返回子类的工厂函数）或组合优于继承；mixin 的同名方法按应用顺序覆盖，冲突需人工约定。
6. 权衡：继承表达 is-a 且耦合父类实现，组合与依赖注入更松耦合；深层继承链建议控制在 2~3 层。

### 代码示例
```ts
abstract class Animal {
  constructor(protected name: string) {}
  abstract speak(): void;              // 强制子类实现
  move(): void {
    console.log(this.name + ' is moving');
  }
}

class Dog extends Animal {
  constructor(name: string, public breed: string) {
    super(name);                       // 必须先调用 super
  }
  override speak(): void {
    console.log(this.name + ': woof, ' + this.breed);
  }
}

interface Swimmable { swim(): void }
interface Flyable { fly(): void }

class Duck extends Animal implements Swimmable, Flyable {
  constructor(name: string) {
    super(name);
  }
  override speak(): void { console.log('quack'); }
  swim(): void { console.log('paddling'); }
  fly(): void { console.log('flapping'); }
}

const dog = new Dog('rex', 'lab');
dog.speak();
dog.move();
new Duck('donald').swim();
```

### 面试加分点
- `super` 必须在访问 `this` 之前调用；派生类若省略 constructor 会隐式生成转发构造，参数属性也在 super 之后初始化。
- `implements` 不产生 JS、不继承实现；接口多继承只合并类型契约，不带来菱形二义性，冲突在类型层就暴露。
- 子类方法参数采用双变（bivariance）检查，是 TS 的历史妥协；函数属性（箭头属性）则走严格逆变检查，两者在重写时表现不同。
---

## 10. 什么是 TypeSaipt Dedare 关键字？（原题笔误：TypeSaipt → TypeScript，Dedare → declare）
> 注：题干「TypeSaipt Dedare」为「TypeScript」「declare」的拼写笔误。

### 一句话结论
**`declare` 是环境声明（ambient declaration）关键字，只告诉编译器「这个名字在运行时已经存在、类型如下」，不产生任何 JS 代码，主要用于 `.d.ts` 与全局/模块类型补全。**

### 原理拆解
1. 语义：TS 需要知道每个标识符的类型，但很多值来自外部——浏览器全局（`window`、`document`）、CDN 引入的 UMD 库、构建时注入的常量、Node 的 `require`。这些值由别的脚本或运行时提供，TS 源码里不能有实现，于是用 `declare` 补一份「只含类型、不含值」的声明。
2. 不产出 JS：`declare const X: string;` 编译后文件里什么都没有；因此它不能带初始化值（`declare const X = 'v'` 是语法错误），也不能写函数体（`declare function f(): void;` 以分号结尾）。
3. 载体：`.d.ts` 声明文件全体默认都是 ambient，写 `declare` 可省略；普通 `.ts` 文件里要声明单个全局量则必须显式加 `declare`。
4. 作用域：`declare global { ... }` 用于在模块文件（有 import/export）里扩展全局作用域，可合并 `interface Window`、声明全局 `var`；`declare module 'xxx' { ... }` 给已有模块补类型（module augmentation），而简写 `declare module 'xxx';` 表示「该模块存在但无类型，导入一律 any」，是无类型第三方库的兜底。
5. 与 const/let 的区别：`const X = 1` 既有值又产出 JS；`declare const X: number` 只有类型、零产出。`declare namespace`、`declare class` 同理。`declare` 不能与初始化器、`as const` 等「值语义」共存。
6. 边界：declare 是另一种编译期承诺——若运行时真不存在该变量，代码会 ReferenceError；构建注入常量必须配合 DefinePlugin / vite `define` 等保证运行时确实存在。

### 代码示例
```ts
// env.d.ts —— 纯声明文件，零 JS 产出
declare const APP_VERSION: string;
declare function track(event: string, payload?: Record<string, unknown>): void;
declare class Logger {
  log(msg: string): void;
}
declare namespace Legacy {
  interface Options { retry?: number }
}
```

```ts
// globals.d.ts —— 在模块文件里扩展全局
export {};
declare global {
  interface Window {
    __store__: Record<string, unknown>;
  }
  var __BUILD_TIME__: string;
}

// 另一个文件 legacy.d.ts 中的简写 ambient module（导入一律 any）:
// declare module 'legacy-lib';

// 另一个文件 augment.d.ts 中给已有模块补导出:
// declare module 'data-lib' {
//   export interface Row { id: number }
// }
```

### 面试加分点
- `declare` 声明不能初始化、不能写函数体；`declare const x = 1` 直接语法报错，这是与 `const` 最直观的分界。
- `declare global` 只能在模块文件里使用；在 global 块中声明全局「值」要用 `var`/`let` 或合并接口，不能用 `const`（TS 明确限制）。
- 简写 `declare module 'x';` 会把整个模块变成 any，是兜底而非补全；正经做法是写完整 `declare module` 或发布 `@types/*` 包，且 module augmentation 要求文件本身是模块。
---

## 11. TypeScript 和 JavaScript 的区别是什么？
### 一句话结论
**同第 2 题，本题从类型系统设计与工程收益角度补充：TS 是 JS 的编译期静态类型超集，类型完全擦除、运行时零开销，却以结构化类型换来重构安全、IDE 智能提示与渐进式迁移能力。**
### 原理拆解
同第 2 题，本题从**类型系统设计与工程收益**角度补充，以下只列第 2 题未覆盖的增量：
1. **结构化类型 vs 名义类型**：TS 判断兼容只看成员形状，不看声明名字，`interface Point` 与 `class Named` 只要都有 `x/y` 就互相兼容；Java/C# 是名义类型，必须显式 `implements`。可用 `string & { readonly __brand: 'UserId' }` 这样的 brand 技巧模拟名义类型。
2. **类型擦除**：`tsc` 输出纯 JS，`interface`、`type`、泛型、访问修饰符、`as const` 全部消失，没有运行时类型信息；因此 `typeof`/`instanceof` 只能反射 JS 层，边界校验要靠 schema 库或类型守卫。少数例外是 `enum`、`namespace`、参数属性会生成运行时代码。
3. **协变与逆变**：返回值协变、函数参数在 `strictFunctionTypes` 下逆变（仅对函数属性写法生效，方法写法仍是双变）；数组为易用性做了协变妥协，`Dog[]` 赋给 `Animal[]` 后能 push 一只 Cat，是著名的类型安全漏洞。
4. **渐进式迁移**：`allowJs` 把 JS 纳入编译图，`checkJs` + `// @ts-check` + JSDoc 逐文件加类型，`@ts-expect-error` 做局部逃生舱，`noImplicitAny` 由松到紧逐步收紧，迁移不是全有或全无。
5. **工具链收益**：补全、跳转、重命名、编译期拼写与空值检查、API 契约即文档，本质都是把类型信息复用于静态分析，这是大规模重构敢下手的前提。
### 代码示例
```ts
// 1) 结构化类型：形状相同即兼容，与声明名字无关
interface Point { x: number; y: number }
class Named { constructor(public x: number, public y: number, public label: string) {} }
const p: Point = new Named(1, 2, 'A');

// 2) 用 brand 模拟名义类型
type UserId = string & { readonly __brand: 'UserId' };
const asUserId = (s: string): UserId => s as UserId;
const uid: UserId = asUserId('u-1');
// const bad: UserId = 'u-2'; // Error：string 不能赋给 UserId

// 3) 类型擦除：泛型 / 接口 / 类型别名编译后全部消失
type Box<T> = { value: T };
const box: Box<number> = { value: 42 };

// 4) 函数参数逆变（strictFunctionTypes 对函数属性生效）
type Handler = (arg: Named) => void;
const ok: Handler = (arg: Point) => { console.log(arg.x); };
ok(new Named(3, 4, 'B'));

// 5) 渐进式迁移靠配置与注释，不靠改语法：
// tsconfig: { "allowJs": true, "checkJs": true }
// .js 文件首行加 // @ts-check，再用 /** @param {number} a */ 逐步标注

console.log(p.x, uid, box.value);
```
### 面试加分点
- 能指出 TS 是「渐进式类型系统」：`any`、`@ts-ignore` 是刻意留的逃生舱，类型覆盖率可用 type-coverage 量化，迁移可以按文件灰度推进。
- 说清「类型擦除」的代价：无法运行时反射泛型，需要 zod / io-ts 或类型守卫做边界校验；`enum`、参数属性是少数会产生运行时代码的语法。
- 提到 `strictFunctionTypes` 只对函数属性生效、方法参数仍双变，以及数组协变带来的坑，体现对类型系统「安全与易用取舍」的理解。
---

## 12. Typescript 中什么是类类型接口？（"Typescript" 应为 "TypeScript"）
> 注：原题 "Typescript" 为大小写笔误，正确写法为 "TypeScript"，以下按正确题意作答。
### 一句话结论
**类类型接口是用 interface 分别约束类的「实例侧」与「构造侧」：普通接口只描述实例成员，只有 `new (...args): T` 构造签名才描述静态侧，而 `implements` 只检查实例侧。**
### 原理拆解
1. **类有两个面**：实例部分（字段与方法，挂在原型或实例上）和静态部分（构造器本身与 `static` 成员）。`class C implements I` 时，TS 只拿 `C` 的实例类型去比对 `I`，构造函数签名与 static 成员完全不检查。
2. **构造签名**：`interface ClockConstructor { new (hour: number, minute: number): ClockInterface }` 描述的是「可被 new 的类对象」，而非实例。它通常出现在工厂函数参数里，用来接收类本身：`function create(ctor: ClockConstructor, ...)`。
3. **经典两段式**：定义 `XxxInterface`（实例）+ `XxxConstructor`（构造签名且返回前者），具体类 `implements XxxInterface`，工厂函数收 `XxxConstructor`。官方文档的 Clock 例子就是这个模式。
4. **implements 的边界**：它只是类型契约检查，不继承任何实现，类必须自己声明全部成员；接口里的 `readonly`、可选属性、索引签名同样生效。一个类可以 implements 多个接口，但只能 extends 一个类。
5. **接口继承类**：`interface I extends Base` 会把 Base 的成员类型（含 `private`/`protected`）一并继承下来，于是「只有 Base 及其子类才能实现 I」——这既是给类族打标的技巧，也是给第三方类做声明合并时的常见手段。
6. **与 type 的分工**：构造签名两种写法都行，但声明合并只有 interface 支持，所以对外暴露的构造器契约优先用 interface。
### 代码示例
```ts
// 实例侧接口
interface ClockInterface {
  currentTime: Date;
  tick(): void;
}

// 构造侧接口：描述「可以被 new 的类」本身
interface ClockConstructor {
  new (hour: number, minute: number): ClockInterface;
}

class DigitalClock implements ClockInterface {
  currentTime: Date = new Date();
  constructor(h: number, m: number) { this.currentTime.setHours(h, m, 0, 0); }
  tick(): void { console.log(this.currentTime.toISOString()); }
}

class AnalogClock implements ClockInterface {
  currentTime: Date = new Date();
  constructor(h: number, m: number) { this.currentTime.setHours(h, m, 0, 0); }
  tick(): void { console.log('beep'); }
}

function createClock(ctor: ClockConstructor, h: number, m: number): ClockInterface {
  return new ctor(h, m);
}

const c1 = createClock(DigitalClock, 12, 0);
const c2: ClockInterface = createClock(AnalogClock, 9, 30);
c1.tick();
c2.tick();

// 接口继承类：private 被继承，只有子类可实现
class Control {
  private state: number = 0;
}
interface SelectableControl extends Control {
  select(): void;
}
class Button extends Control implements SelectableControl {
  select(): void { console.log('selected'); }
}
// class Fake implements SelectableControl {} // Error：缺少来自 Control 的 private state
new Button().select();
```
### 面试加分点
- 点明 `implements` 检查不到构造函数与 static 成员，静态侧必须另写构造签名接口，这是面试官最爱追问的点。
- 说清接口继承类会连 `private`/`protected` 一起继承，可实现「只有某基类族才能实现」的约束，也常用于 `declare module` 扩充第三方类型。
- 区分 `extends`（继承类型与实现）与 `implements`（仅类型契约），并知道类作为值时要写 `typeof C` 才是构造侧类型。
---

## 13. Typescript 中 never 和 void 的区别？（"Typescript" 应为 "TypeScript"）
> 注：原题 "Typescript" 为大小写笔误，正确写法为 "TypeScript"，以下按正确题意作答。
### 一句话结论
**void 表示「函数正常返回但没有可用返回值」，never 表示「函数根本不会正常返回」；never 是底类型，可赋给任何类型、没有任何值可赋给它，因而是穷尽检查的关键。**
### 原理拆解
1. **语义层**：`void` 函数执行完会走到函数结尾，隐式返回 `undefined`；`never` 函数抛异常、死循环或终止进程，控制流永远到不了返回点。
2. **类型层**：`never` 是底类型（bottom type），是任意类型的子类型，没有实例；`void` 不是底类型，在 `strictNullChecks` 下 `undefined` 可赋给 `void`，但 `void` 不能反向赋给 `undefined`。
3. **void 的宽容规则**：函数类型 `() => void` 允许实现返回任意值，返回值被调用方忽略，这是 `forEach`、`setTimeout` 回调易用性的刻意设计；`() => never` 无此待遇。
4. **联合中的吸收**：`T | never === T`、`T & never === never`，所以条件类型里筛掉成员常靠返回 never；但分布式条件类型中 `T = never` 会让整个结果变成 never，判空必须写 `[T] extends [never]` 绕过分发。
5. **穷尽检查**：`switch` 覆盖完所有联合成员后，在 `default` 写 `assertNever(s)`（参数类型 never），一旦后续新增联合成员而漏加 case，实参就不再是 never，编译期立刻报错，比运行时兜底更早暴露问题。
6. **推断差异**：函数所有路径都 throw 时 TS 推断返回 never；显式标注 `void` 会覆盖推断，这也是不要随手给抛错函数标 void 的原因。
### 代码示例
```ts
// void：函数正常返回，只是没有可用的返回值
function log(msg: string): void { console.log(msg); }
const v: void = log('hi');
const vv: void = undefined; // OK：void 接受 undefined
// const bad: undefined = v; // Error：void 不能赋给 undefined

// never：函数永不正常返回（抛错 / 死循环 / 退出进程）
function assertNever(x: never): never {
  throw new Error('Unexpected value: ' + String(x));
}

// 返回 void 的函数类型允许实现返回任意值，返回值被忽略
type Cb = () => void;
const cb: Cb = () => 42;

// never 可赋给任何类型；在联合中被吸收、在交叉中吞噬
type Assignable = never extends number ? true : false; // true
type A = string | never; // string
type B = string & never; // never

// 穷尽检查：新增 Shape 成员而未加 case，default 处即编译报错
type Shape = 'circle' | 'square';
function area(s: Shape): number {
  switch (s) {
    case 'circle': return 1;
    case 'square': return 2;
    default: return assertNever(s);
  }
}

console.log(v, vv, cb(), area('circle'), area('square'));
```
### 面试加分点
- 说清 `() => void` 回调允许返回任意值的「返回值忽略」规则，以及 `void` 与 `undefined` 在赋值方向上的不对称，这是高频陷阱。
- 用 `assertNever` + `default` 做联合类型穷尽检查，把「新增枚举成员忘记处理」从运行时 bug 提前到编译期。
- 指出 `never` 在分布式条件类型中的特殊性，判空要写 `[T] extends [never]`；以及 `Exclude` 正是靠「不满足则返回 never」实现的。
---

## 14. Typescript 中 interface 和 type 的差别是什么？（"Typescript" 应为 "TypeScript"）
> 注：原题 "Typescript" 为大小写笔误，正确写法为 "TypeScript"，以下按正确题意作答。
### 一句话结论
**描述对象形状时两者几乎等价；核心差别是 interface 可声明合并、只能描述对象类型，而 type 是类型别名，能表达联合、元组、映射、条件、模板字面量等任意类型——对外 API 用 interface，做组合与变换用 type。**
### 原理拆解
1. **能力范围**：`interface` 只能声明对象、函数、可 new 的形状；`type` 可以给任何类型命名——原始类型、联合、元组、映射类型、条件类型、模板字面量、`typeof` 查询、`keyof` 结果等。
2. **扩展语法**：`interface B extends A` 要求 A 是对象类型，且同名属性冲突会直接编译报错；`type B = A & C` 是交叉类型，对原始类型交叉会静默得到 `never`（如 `string & number`），冲突不报错而是产出不可能类型，排查更隐蔽。
3. **声明合并**：同名 `interface` 自动合并，这是 `declare module` 给第三方库补类型的基础；同名 `type` 直接报重复标识符。这是两者最不可替代的差异，也是 interface 无法被完全替换的原因。
4. **继承类**：`interface` 能 `extends class` 并继承其 private/protected（见第 12 题），`type` 做不到。
5. **错误提示与性能**：官方建议优先 interface，因为编译器对 interface 做缓存与增量检查更快、报错定位更贴近声明处；深层 `&` 交叉在 IDE 里会展开成巨长类型文本。现代 TS 差距已缩小，但大型声明文件仍可感知。
6. **共同点**：都可被 `implements`、都能带泛型与索引签名；interface 可 `extends` 多个，type 用多个 `&`。不要在同一作用域写同名 interface 与 type。
### 代码示例
```ts
// 1) interface 声明合并：两处同名声明自动合并
interface User { id: number }
interface User { name: string }
const u: User = { id: 1, name: 'A' };
// type User2 = { id: number }; type User2 = { name: string }; // Error：重复标识符

// 2) extends vs 交叉类型
interface Base { id: number }
interface Child extends Base { name: string }
type ChildAlias = Base & { name: string };

// 3) extends 对冲突直接报错，交叉类型静默产生 never
// interface Bad extends Base { id: string } // Error：id 类型不兼容
type Weird = string & number; // never，不报错

// 4) type 独有的表达能力
type ID = string | number;
type Pair = [string, number];
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
type ElementType<T> = T extends (infer E)[] ? E : never;
type EventName = `on${Capitalize<'click' | 'hover'>}`;

const p: Pair = ['a', 1];
const e: EventName = 'onClick';
const g: Getters<{ id: number }> = { getId: () => 1 };
console.log(u, p, e, g.getId());
```
### 面试加分点
- 声明合并是 interface 不可被 type 替代的唯一硬能力，给 vue-router、express 等补类型全靠 `declare module` + 同名 interface。
- `extends` 静态检测属性冲突并报错，`&` 对不兼容的原始类型静默得到 never；排查「类型莫名变成 never」时优先看交叉。
- 能现场手写 `type MyPick<T, K extends keyof T> = { [P in K]: T[P] }`，说明白工具类型本身就是映射/条件类型，而非独立语法。
---

## 15. 说-说 Typesaipt 中的类及其特性。（"说-说" 应为 "说一说"，"Typesaipt" 应为 "TypeScript"）
> 注：原题 "说-说" 应为 "说一说"、"Typesaipt" 应为 "TypeScript"，以下按正确题意作答。
### 一句话结论
**TS 的类 = ES6 class 语法 + 一套编译期类型与可见性约束：字段/构造器/方法/访问器构成骨架，继承、封装、多态、抽象构成 OO 四大特性，再加参数属性、static、既是值也是类型等 TS 专属能力。**
### 原理拆解
1. **组成**：字段（支持 `readonly`、可选 `?`、`!` 明确赋值断言）、构造器（可写多个重载签名 + 一个实现）、方法、getter/setter 访问器（target 为 ES5 时编译成 `Object.defineProperty`）。
2. **封装**：`public` / `protected` / `private` 是编译期约束、编译后消失；ECMAScript 原生 `#field` 才是运行时真私有；`readonly` 同样只约束编译期赋值，可被类型断言绕过。
3. **继承与多态**：`extends` 单继承，子类必须先 `super()` 再访问 `this`；`override` 关键字配合 `noImplicitOverride` 能在基类改名时立即暴露子类失配；子类实例可赋给父类型是里氏替换的直接体现。
4. **抽象**：`abstract class` 不能实例化，`abstract` 成员由子类实现；它介于具体类与接口之间——可以带字段与实现，但只能单继承。
5. **TS 专属**：参数属性 `constructor(public x: number)` 一行完成声明与赋值；`static` 属于静态侧；`implements` 可同时实现多个接口；最重要的是类同时存在于值空间（`new C()`）与类型空间（`let c: C`），实例类型不包含 static 成员。
6. **多态 this**：方法返回类型写 `this` 时，链式调用在子类上仍保持子类类型，不用反复做类型断言。
### 代码示例
```ts
abstract class Animal {
  static count: number = 0;
  readonly kind: string;
  protected age: number = 0;
  #secret: string = 'hidden'; // 运行时私有

  constructor(kind: string, public name: string) {
    this.kind = kind;
    Animal.count++;
  }

  abstract speak(): string;
  get info(): string { return this.kind + ':' + this.name; }
  set nick(v: string) { this.name = v; }
  grow(): this { this.age++; return this; }
  reveal(): string { return this.#secret; }
}

class Dog extends Animal {
  constructor(name: string, public breed: string) { super('dog', name); }
  override speak(): string { return 'woof'; }
}

const d: Animal = new Dog('Rex', 'Lab');
d.nick = 'Rexy';
console.log(d.info, d.speak(), d.grow().info, d.reveal(), Animal.count);
// console.log(d.count); // Error：static 成员不在实例类型上
```
### 面试加分点
- 区分 TS 的 `private`（仅编译期、产物里消失）与 ES 原生 `#field`（运行时私有），以及 `readonly` 只是编译期约束。
- `override` + `noImplicitOverride` 是大型项目重构的低成本保险，基类删改方法时子类会立刻编译失败。
- 类同时是值和类型：`C` 是实例侧类型，`typeof C` 才是含 static 与 new 签名的构造侧类型，工厂函数/DI 容器必须写后者。
---

## 16. Typesaipt 中的变量以及如何声明？（"Typesaipt" 应为 "TypeScript"）
> 注：原题 "Typesaipt" 为 "TypeScript" 的拼写笔误，以下按正确题意作答。
### 一句话结论
**同第 4 题，本题从「空间与时间」维度补充：TS 变量声明在 JS 的 var/let/const 之上多了一层编译期类型，块级作用域 + TDZ 决定「何时可见」，类型收窄与 const 断言决定「此刻是什么类型」，declare 则只登记类型、不产生任何运行时代码。**
### 原理拆解
同第 4 题，本节只列增量：
1. **三个关键字的时间维度**：`var` 函数作用域、声明与初始化都提升（初始为 undefined）、可重复声明；`let` 块级作用域、存在 TDZ（暂时性死区，声明前访问抛 ReferenceError）、不可重复声明；`const` 同 let，且必须初始化、绑定不可重新赋值（对象内容仍可变）。
2. **TDZ 与编译期检查**：TDZ 不是「没提升」而是「提升但未初始化」，连 `typeof x` 都会抛错；TS 同样在编译期报 "Block-scoped variable used before its declaration"。
3. **收窄与变量声明的耦合**：控制流分析会按赋值与条件把 `let x: string | number` 在当前位置收窄，但 `let` 因可能被重新赋值，收窄不跨函数边界，回调内会回退到声明类型；`const` 的收窄可以跨闭包保留，所以「优先 const」不只是风格，而是推断质量。
4. **as const vs readonly**：`as const` 是表达式级断言，把字面量收到最窄、数组变只读元组、对象属性深度 readonly；`readonly` 只是类型层面的属性修饰符，浅层、不改变值的推断。一个是运算符，一个是类型构造。
5. **declare**：`declare const API_URL: string` 只向编译器登记符号，输出 JS 为空，用于全局变量、外部脚本与 `.d.ts`；与真正赋值的 `const` 完全不同。同类还有 `let x!: number` 明确赋值断言与 TS 5.2 的 `using` 声明。
### 代码示例
```ts
// 1) 块级作用域 + TDZ / var 提升
{
  // console.log(tmp); // 编译期报错，运行时为 ReferenceError(TDZ)
  let tmp: number = 1;
  const fixed: 'a' = 'a';
  var hoisted: number = 2;
  console.log(tmp, fixed, hoisted);
}

// 2) 控制流收窄：let 的收窄不跨函数边界
let x: string | number = 'init';
x = 42;
x.toFixed(2); // 此处收窄为 number
const f = (): void => { console.log(typeof x); }; // 回调内回到 string | number
f();

const y: string | number = 42;
if (typeof y === 'number') {
  const g = (): void => { console.log(y.toFixed(2)); }; // const 的收窄可跨闭包保留
  g();
}

// 3) as const：最窄字面量 + 只读元组（深度 readonly）
const tuple = ['GET', 200] as const;
// tuple[0] = 'POST'; // Error：只读
type Method = typeof tuple[0]; // 'GET'

// 4) readonly 只是类型层面的浅层修饰
interface Cfg { readonly host: string; port: number }
const cfg: Cfg = { host: 'localhost', port: 8080 };
cfg.port = 9090; // OK
// cfg.host = 'x'; // Error

// 5) declare：只登记类型，编译产物为空
declare const API_URL: string;
declare let globalCount: number;
type Endpoint = `${typeof API_URL}/users`;
console.log(tuple[0], cfg.port);
```
### 面试加分点
- 说清 TDZ 是「提升但未初始化」，`typeof` 在死区内也抛 ReferenceError；`var` 则是声明与初始化一并提升为 undefined。
- 收窄是否跨闭包：`let` 因可能重新赋值而回退到声明类型，`const` 能保留，这解释了优先 const 的类型推断收益。
- `as const` 深度只读且作用于值，`readonly` 浅层且作用于类型；`declare`、`!` 断言都属于「只影响类型、零运行时代码」的一类。
---

## 17. Typesaipt 中的类是什么？你如何定义它们？（"Typesaipt" 应为 "TypeScript"）
> 注：原题 "Typesaipt" 为 "TypeScript" 的拼写笔误，以下按正确题意作答。
### 一句话结论
**同第 15 题，本题从「编译产物与类型空间」补充：类在 TS 里同时是值（可 new 的构造器）与类型（实例形状），target 为 ES5 时会降级为「构造函数 + 原型方法 + `__extends` 辅助函数」，抽象类/接口/mixin 则分别处在可实例化性与组合方式的不同位置。**
### 原理拆解
同第 15 题，本节只列增量：
1. **定义方式**：类声明 `class C {}` 与类表达式 `const C = class Named {}`（可命名、可匿名、可立即 new），两者都同时产生值与类型；`declare class` 只提供类型、无运行时产物。
2. **编译产物（target ES5）**：字段赋值进构造函数体，实例方法挂到 `C.prototype`，`static` 挂到构造函数对象本身，`extends` 由 `__extends` 辅助函数完成（原型链 `Object.create` + 修正 constructor + `super` 转为 `_super.call(this)`）。target 为 ES2015+ 时基本原样输出，只有参数属性、访问修饰符、枚举被擦除或降级。这也解释了「为什么 TS 的 private 编译后就没了」「为什么箭头函数字段每个实例一份」。
3. **this 类型**：方法返回 `this` 支持链式调用并保持子类类型；`this` 参数（`method(this: C, ...)`）是伪参数、编译后消失，用于限定调用上下文；箭头字段绑定词法 this，普通方法的 this 取决于调用者。
4. **抽象类 vs 接口**：抽象类可含实现、字段、构造器与可见性修饰，运行时有产物、只能单继承；接口是纯类型、零运行时产物、可多实现。共用代码用抽象类，跨无关类约束形状用接口。
5. **mixin 模式**：用类表达式 + 泛型构造签名 `new (...args: any[]) => {}` 实现组合式复用，`return class extends Base`，配合接口声明合并解决类型可见性，弥补单继承限制。
### 代码示例
```ts
// 1) 类声明与类表达式
class A { x = 1; }
const B = class Named { y = 2; };
const b = new B();

// 2) 编译产物示意（target ES5，tsc 生成，非手写）
// var A = (function () {
//   function A() { this.x = 1; }
//   A.prototype.foo = function () { return this.x; };
//   return A;
// }());

// 3) this 类型 + this 参数（伪参数，编译后消失）
class Counter {
  constructor(public n: number = 0) {}
  inc(this: Counter): this { this.n++; return this; }
}
const c = new Counter().inc().inc();
console.log(c.n, b.y);

// 4) 抽象类（有实现、可带字段） vs 接口（纯类型）
abstract class Logger {
  abstract write(msg: string): void;
  log(msg: string): void { this.write('[log] ' + msg); }
}
class ConsoleLogger extends Logger {
  override write(msg: string): void { console.log(msg); }
}
new ConsoleLogger().log('hi');

// 5) mixin：泛型构造签名组合多个能力
type Ctor = new (...args: any[]) => {};
function Timestamped<TBase extends Ctor>(Base: TBase) {
  return class extends Base {
    timestamp = new Date();
  };
}
const StampA = Timestamped(A);
const sa = new StampA();
console.log(sa.x, sa.timestamp.toISOString());
```
### 面试加分点
- 能默写出 ES5 降级形态（构造函数体放字段、`prototype` 放方法、`__extends` 做原型链），并由此解释 private 擦除与箭头字段每实例一份。
- 区分 `C`（实例类型）与 `typeof C`（构造侧类型），知道 `this` 参数与 `this` 返回类型都是编译期构造、零运行时代码。
- 抽象类与接口的取舍（有实现/单继承 vs 纯契约/多实现），以及 mixin 为何需要泛型构造签名，体现「组合优于继承」的工程判断。
---

## 18. 请补充 objToAray 函数（"objToAray" 应为 "objToArray"）
> 注：原图仅给出函数名 objToAray（应为 objToArray），未给出函数签名与返回结构；此处按「把对象转为 { key, value } 数组」的常见考查意图补全签名后实现。
### 一句话结论
**用泛型把入参对象的键与值类型一起带出来，返回 `Array<{ key: keyof T & string; value: T[keyof T] }>`；直接写 `Object.entries` 虽最简，却会把 value 退化成 any，丢失类型关联。**
### 原理拆解
1. **泛型约束**：`T extends Record<string, unknown>` 保证入参是字符串键对象。注意它没有索引签名的 `interface` 类型可能不满足该约束，库代码更稳妥的写法是 `T extends object`。
2. **`keyof T & string`**：`keyof T` 可能含 number 与 symbol 键，而 `Object.keys` 只返回字符串键，用 `& string` 过滤后才与运行时一致。
3. **`T[keyof T]`**：索引访问类型，得到所有值类型的联合。注意这样 key 与 value 只是两个独立联合、并不一一对应；要精确到「每个 key 对应自己的 value」，需用映射类型分发：`{ [K in keyof T & string]: { key: K; value: T[K] } }[keyof T & string]`。
4. **类型丢失的根源**：`Object.entries` 在 lib 中有两个重载，其中 `entries(o: {}): [string, any][]` 会把 value 推成 `any`；泛型入参走这个重载时，后续所有类型检查都失效。这就是要手写泛型签名而不是直接用简版的理由。
5. **实现要点**：`Object.keys` 返回 `string[]`，需断言为 `Array<keyof T & string>`；遍历时 `obj[k]` 再断言到目标 value 类型。
6. **运行时边界**：`Object.keys` 只含自身可枚举的字符串属性，不含 symbol 键、不可枚举属性与原型链；若需 symbol 要用 `Reflect.ownKeys` 并把 key 类型扩成 `keyof T`。
### 代码示例
```ts
// 泛型保类型版：key 与 value 都来自入参 T
function objToArray<T extends Record<string, unknown>>(
  obj: T
): Array<{ key: keyof T & string; value: T[keyof T] }> {
  const keys = Object.keys(obj) as Array<keyof T & string>;
  return keys.map((key) => ({
    key,
    value: obj[key] as T[keyof T],
  }));
}

// 更精确版：每个 key 与自己的 value 一一对应（分布式映射类型）
type Entry<T> = { [K in keyof T & string]: { key: K; value: T[K] } }[keyof T & string];
function objToArrayExact<T extends object>(obj: T): Array<Entry<T>> {
  return (Object.keys(obj) as Array<keyof T & string>).map(
    (key) => ({ key, value: obj[key] }) as Entry<T>
  );
}

// Object.entries 简版：最简，但走 entries(o: {}) 重载，value 被放宽为 any
function objToArraySimple<T extends object>(obj: T): Array<{ key: string; value: unknown }> {
  return Object.entries(obj).map(([key, value]) => ({ key, value }));
}

const arr = objToArray({ name: 'Ann', age: 18, active: true });
// Array<{ key: 'name' | 'age' | 'active'; value: string | number | boolean }>
const exact = objToArrayExact({ name: 'Ann', age: 18 });
// ({ key: 'name'; value: string } | { key: 'age'; value: number })[]
const simple = objToArraySimple({ name: 'Ann' });
console.log(arr[0], exact[0], simple[0]);
```
### 面试加分点
- 指出 `Object.entries` 的 `entries(o: {}): [string, any][]` 重载会把 value 推成 any，泛型签名才是库代码的正确姿势；`& string` 是为过滤 number/symbol 键。
- 进阶：普通签名的 value 是所有值的联合、与 key 不联动；用映射类型 `[K in keyof T]` 加 `[keyof T]` 索引才能拿到「key-value 一一对应」的判别联合。
- 边界意识：`Object.keys` 漏掉 symbol 键与不可枚举属性，需要时改用 `Reflect.ownKeys` + `Object.getOwnPropertySymbols`，并把 key 类型扩为 `keyof T`。
---

## 19. 使用 TS 实现一个判断传入参数是否是数组类型的方法
### 一句话结论
**运行时用 `Array.isArray` 判定，但它在 TS 里只把参数收窄为 `any[]`、悄悄丢掉元素类型；正确做法是封装带类型谓词 `arg is T[]` 的自定义守卫，把「运行时判定」与「编译期收窄」对齐。**
### 原理拆解
1. **为什么是 Array.isArray**：标准库内置守卫 `isArray(arg: any): arg is any[]`，能跨 realm（iframe、vm、不同全局对象）正确识别；`arg instanceof Array` 会因原型来自不同 global 而误判；`Object.prototype.toString.call` 虽能判定却无法让 TS 收窄类型。
2. **内置守卫的陷阱**：收窄成 `any[]` 后 `arg[0]` 是 any，后续所有类型检查失效，等于把类型系统在这一段关掉；`unknown` 入参经它也只是到 `any[]`。
3. **自定义守卫**：`function isArray(arg: unknown): arg is unknown[]` 把 any 升级成 unknown，使用时必须逐元素收窄，安全得多。若要得到具体元素类型，谓词里的 `T` 无法从 unknown 自动推断，需调用方显式指定或提供元素级守卫。
4. **元素级校验**：`Array.isArray(arg) && arg.every(guard)` 才能让 `arg is T[]` 真正可信，否则只是「声明了而没验证」；泛型版 `isArrayOf(arg, guard)` 把元素守卫交给调用方，是可复用写法。
5. **类数组区分**：`arguments`、NodeList、HTMLCollection、`{ length: 2, 0: 'a' }` 都有 length 与数字键但不是数组，`Array.isArray` 正确返回 false，转换需 `Array.from` 或展开运算符。
6. **只读数组**：`readonly T[]` / `ReadonlyArray<T>` 不是 `T[]` 的子类型，谓词写 `arg is T[]` 会漏掉只读数组，写 `arg is readonly unknown[]` 更宽。
### 代码示例
```ts
// 1) 直接用内置守卫：能收窄，但只到 any[]
function demo(x: unknown): void {
  if (Array.isArray(x)) {
    const first = x[0]; // any：类型检查在这里失效
    console.log(first);
  }
}

// 2) 自定义类型守卫：把 any[] 换成 unknown[]，更安全
function isArray(arg: unknown): arg is unknown[] {
  return Array.isArray(arg);
}

// 3) 可指定元素类型 + 元素级校验，谓词才真正可信
function isStringArray(arg: unknown): arg is string[] {
  return Array.isArray(arg) && arg.every((item: unknown): item is string => typeof item === 'string');
}

// 4) 泛型版：由调用方声明元素守卫
function isArrayOf<T>(arg: unknown, guard: (item: unknown) => item is T): arg is T[] {
  return Array.isArray(arg) && arg.every(guard);
}
const isNumber = (v: unknown): v is number => typeof v === 'number';

// 5) 只读数组也认（target ES2015+）
function isReadonlyArray(arg: unknown): arg is readonly unknown[] {
  return Array.isArray(arg);
}

function handle(input: unknown): void {
  if (isStringArray(input)) {
    console.log(input.join(', ').toUpperCase()); // string[] 方法可用
  } else if (isArrayOf(input, isNumber)) {
    console.log(input.reduce((a, b) => a + b, 0)); // number[]
  } else if (isArray(input)) {
    console.log('array of unknown:', input.length);
  } else {
    console.log('not an array');
  }
}

// 6) 类数组不是数组
const arrayLike: ArrayLike<string> = { length: 2, 0: 'a', 1: 'b' };
console.log(Array.isArray(arrayLike)); // false
console.log(Array.from(arrayLike));    // ['a', 'b']，需 ES2015+

handle(['x', 'y']);
handle([1, 2, 3]);
handle({ 0: 'a', length: 1 });
demo([1, 2]);
```
### 面试加分点
- 强调 `Array.isArray` 跨 iframe/realm 可靠，而 `instanceof Array` 会因不同全局对象的原型误判；`Object.prototype.toString` 能判定但无法收窄。
- 点出内置守卫收窄为 `any[]` 会让后续检查全部失效，用 `arg is unknown[]` 或元素级 `every` 守卫把 any 挡在边界外，可与 eslint 的 no-unsafe-* 规则配合。
- 注意 `T[]` 与 `readonly T[]` 不兼容，谓词写 `readonly T[]` 才能覆盖只读数组；类数组必须用 `Array.from` 显式转换。
---

## 20. Typesaipt 的内置数据类型有哪些？（"Typesaipt" 应为 "TypeScript"）
> 注：原题 "Typesaipt" 为 "TypeScript" 的拼写笔误，以下按正确题意作答。
### 一句话结论
**TS 的类型体系不是一张平铺清单，而是「基础类型 → 复合/对象类型 → 类型运算（联合/泛型/条件/映射/模板字面量）→ 工具类型」四层；按层分类作答比逐个罗列更能体现体系化理解。**
### 原理拆解
1. **基础原始类型**：`string` / `number` / `boolean` / `bigint` / `symbol` / `null` / `undefined`，以及 `unique symbol`；`strictNullChecks` 下 `null`/`undefined` 不再隐含属于其他类型。
2. **特殊与顶层/底层类型**：`any`（关闭检查）、`unknown`（安全的顶层类型，使用前必须收窄）、`never`（底类型）、`void`（无返回值）、`object`（非原始类型）。注意 `String`/`Number`/`Object` 是装箱包装类型，不要与小写混用。
3. **字面量类型**：字符串、数字、布尔、bigint 字面量，常由 `as const` 生成，与联合组合成判别联合。
4. **复合类型**：数组 `T[]`/`Array<T>`/`ReadonlyArray<T>`/`readonly T[]`；元组 `[string, number]`（支持可选元素、剩余元素、标签、`readonly` 元组）；函数类型（含重载、构造签名、this 参数）；对象/接口/索引签名；类（实例侧与静态侧）；枚举（数字/字符串/`const enum`）。
5. **类型运算**：联合 `|`、交叉 `&`、泛型 `<T>`、`keyof`、`typeof`、索引访问 `T[K]`、条件类型 `T extends U ? X : Y` 与 `infer`、映射类型 `[K in keyof T]` 及 `as` 重映射、模板字面量类型、分布式条件类型。
6. **内置工具类型**：`Partial` / `Required` / `Readonly` / `Pick` / `Omit` / `Record` / `Exclude` / `Extract` / `NonNullable` / `ReturnType` / `Parameters` / `ConstructorParameters` / `InstanceType` / `Awaited` / `Uppercase` 等——它们本身就是用条件与映射类型写出来的，不是独立语法。另有类型谓词 `x is T`、`satisfies`、`as` 断言。
### 代码示例
```ts
// 基础 + 字面量 + 特殊类型
const s: string = 'a';
const n: number = 1;
const bi: bigint = BigInt(10); // target ES2020+
const sym: symbol = Symbol('k');
const lit: 'GET' = 'GET';
const u: unknown = JSON.parse('{"a":1}');
const nothing: void = undefined;

// 数组 / 元组 / 只读元组
const arr: number[] = [1, 2];
const ro: readonly number[] = arr;
const tup: [name: string, age: number] = ['Ann', 18];
const variadic: [string, ...boolean[]] = ['a', true, false];
const constTup = ['x', 1] as const; // readonly ['x', 1]

// 函数 / 对象 / 类 / 枚举
type Fn = (a: number, b?: string) => boolean;
interface Obj { readonly id: number; [key: string]: unknown }
class C { constructor(public x: number) {} }
enum Dir { Up = 'UP', Down = 'DOWN' }

// 联合 / 交叉 / 泛型 / 索引访问 / 条件 / 映射 / 模板字面量
type ID = string | number;
type Mixed = { a: number } & { b: string };
type Keys = keyof C; // 'x'
type Val<T, K extends keyof T> = T[K];
type Elem<T> = T extends readonly (infer E)[] ? E : never;
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
type Event = `on${Capitalize<'click' | 'focus'>}`;

// 内置工具类型
type PartialC = Partial<C>;
type PickC = Pick<C, 'x'>;
type OmitC = Omit<C, 'x'>;
type Rec = Record<'a' | 'b', number>;
type Ex = Exclude<'a' | 'b' | 'c', 'a'>;
type Ex2 = Extract<'a' | 'b', 'a' | 'z'>;
type Ret = ReturnType<Fn>;
type Aw = Awaited<Promise<number>>;

const g: Getters<C> = { getX: () => 1 };
const ev: Event = 'onClick';
console.log(s, n, bi, sym, lit, u, nothing, arr, ro, tup, variadic, constTup, Dir.Up, g.getX(), ev);
```
### 面试加分点
- 按「层级」作答并点出 `any`/`unknown`/`never`/`void` 构成的顶与底，以及 `strictNullChecks` 让 `null`/`undefined` 独立，比逐个背清单更显体系。
- 强调工具类型不是语法糖而是条件类型 + 映射类型 + `infer` 写出来的，能现场手写 `MyReturnType`、`MyPick` 是常见追问。
- 区分小写原始类型与 `String`/`Number`/`Object` 包装类型、`T[]` 与 `ReadonlyArray<T>`，并指出 `enum` 是少数会生成运行时代码的「类型」，避免混淆编译期与运行时。
---

## 21. Ts 中 any 和 unknown 有什么区别？
### 一句话结论
**any 关闭类型检查、可被任意访问与赋值，而 unknown 是类型安全的顶层类型，必须先收窄才能使用。**
### 原理拆解
- **any 是逃逸舱**：赋值为 any 后，取任意属性、当函数调用、用 new 构造、赋给任何类型，编译器全部放行；它还会"传染"——any 参与运算的结果多为 any，污染源会沿调用链扩散，等于局部退化为 JS。
- **unknown 是安全顶层类型（top type）**：TS 3.0 引入。任何类型都能赋给 unknown，但 unknown 只能赋给 `unknown` 和 `any`；直接取属性、调用都会编译报错，必须先通过 typeof / instanceof / 类型守卫 / 断言收窄。
- **层级视角**：unknown 位于所有类型之上，never 位于最底（bottom type），二者构成类型格的两个端点。
- **集合运算吸收规则**：联合里 `unknown | T = unknown`（unknown 吸收一切），交叉里 `unknown & T = T`（unknown 是单位元）；相对地 `any | T = any`、`any & T = any`（any 具传染性）。这是区分二者最硬的考点。
- **工程迁移策略**：把遗留 JS、JSON.parse、第三方无类型返回值里的 any 逐步替换为 unknown，能迫使每个调用点补上校验，是提升类型安全性价比最高的做法；仅在确实无法描述且愿意放弃检查的极窄场景保留 any。
### 代码示例
```ts
let a: any = "hello";
a.trim();            // 不报错，运行时才可能炸
a();                 // 不报错
let n: number = a;   // 不报错：any 可赋给任何类型

let u: unknown = "hello";
// u.trim();         // 编译错误：u 的类型为 unknown
if (typeof u === "string") {
  u.trim();          // 收窄为 string 后可用
}
// let m: number = u; // 编译错误：unknown 不能赋给 number
let ok1: unknown = u; // 可以
let ok2: any = u;     // 可以

// 吸收规则
type U1 = unknown | string;  // unknown
type U2 = unknown & string;  // string
type A1 = any | string;      // any
type A2 = any & string;      // any
```
### 面试加分点
- 能点明 unknown 是 top type、never 是 bottom type，并说清「unknown 只能赋给 unknown / any」。
- 能写出联合 / 交叉中的吸收规则差异，体现对类型系统而非语法的记忆。
- 能结合工程实践谈「用 unknown 替代 any 迁移遗留代码」的收益与落地路径。
---

## 22. 如何将 unknown 类型指定为一个更具体的类型？
### 一句话结论
**通过类型守卫把 unknown 收窄成具体类型（typeof / instanceof / in / 类型谓词 / 可辨识联合），或在确认安全后用 as 断言，对外部不可信数据则用 zod 做运行时校验。**
### 原理拆解
- **核心机制是控制流分析（CFA）**：编译器沿条件分支推断变量的窄化类型，分支内 unknown 变为具体类型，分支外仍是 unknown。所谓「指定」本质是「收窄」而非「改写声明」。
- **六类手段**：① typeof 收窄原始类型，注意 `typeof null === "object"` 的坑；② instanceof 收窄类实例与 Date/Error；③ in 判断属性存在以区分对象形状；④ 自定义类型谓词 `x is T` 封装复用校验；⑤ 可辨识联合给成员加字面量判别字段（kind/type），配合 switch + never 做穷尽检查；⑥ 类型断言 as 跳过检查直接指定。
- **断言 vs 收窄**：as 是「逃生口」，编译器不校验、不产生运行时代码，写错照样编译通过；收窄则由编译器验证，二者不可混为一谈。
- **可辨识联合最稳**：把复杂 unknown 建模成判别联合后，新增分支会触发 never 穷尽报错，是管理外部数据形状的最佳实践。
- **运行时校验库 zod**：用 schema 的 `parse` / `safeParse` 在运行时验证并静态推断出类型，适合 API 响应、`JSON.parse` 等不可信输入，比裸断言可靠得多。
### 代码示例
```ts
// 1. typeof + instanceof
function describe(v: unknown): string {
  if (v === null) return "null";
  if (typeof v === "string") return `string: ${v.toUpperCase()}`;
  if (typeof v === "number") return `number: ${v.toFixed(2)}`;
  if (v instanceof Date) return `date: ${v.toISOString()}`;
  if (typeof v === "object") return "object";
  return "other";
}

// 2. 自定义类型谓词
interface User { id: number; name: string }
function isUser(v: unknown): v is User {
  return typeof v === "object" && v !== null &&
    "id" in v && "name" in v &&
    typeof (v as Record<string, unknown>).id === "number" &&
    typeof (v as Record<string, unknown>).name === "string";
}
function handle(v: unknown) {
  if (isUser(v)) console.log(v.id, v.name); // 收窄为 User
}

// 3. 可辨识联合 + never 穷尽检查
type Shape =
  | { kind: "circle"; r: number }
  | { kind: "rect"; w: number; h: number };
function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.r * s.r;
    case "rect": return s.w * s.h;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// 4. 断言：人工确保安全时才用
const raw: unknown = JSON.parse('{"id":1,"name":"A"}');
const user = raw as User;

// 5. in 操作符
function hasName(v: unknown): v is { name: string } {
  return typeof v === "object" && v !== null && "name" in v;
}

// 6. zod（需 npm i zod）：运行时校验并静态推断
// const UserSchema = z.object({ id: z.number(), name: z.string() });
// const safe = UserSchema.safeParse(raw);
// if (safe.success) safe.data.name; // 推断为 string
```
### 面试加分点
- 能严格区分「收窄（编译器验证）」与「断言（跳过检查）」，主动指出 as 的风险边界。
- 能讲清可辨识联合 + never 穷尽检查为何是管理复杂 unknown 的最佳实践。
- 对 API / JSON 等不可信数据推荐 zod 等运行时校验，而非裸 `as T`。
---

## 23. 使用 ts 实现一个判断入参是否是数组类型的方法？
> 注：本题与第 19 题重合，此处补充 unknown 入参、元素级校验、readonly 数组与非空元组判断等独有增量。
### 一句话结论
**用 Array.isArray 做运行时判定，并以类型谓词把 unknown 收窄为数组；本题在第 19 题基础上补充 unknown 入参、元素级校验、readonly 数组与非空元组判断。**
### 原理拆解
- **同第 19 题**：Array.isArray 是唯一可靠的跨 realm（iframe / vm）数组判定方式，typeof 返回 "object"、instanceof Array 跨 realm 失效。
- **增量一 · unknown 入参**：把参数声明为 unknown 而非 any，迫使函数内部完成校验，符合处理外部数据的安全姿势；注意 Array.isArray 的内置签名是 `arg is any[]`，直接用会把 any 带进调用处，封装成 `arg is unknown[]` 更安全。
- **增量二 · 元素级校验**：`Array.isArray(arg) && arg.every(...)` 配合谓词，可把 `unknown[]` 一路收窄到 `string[]` / `number[]`，避免「只判容器不判内容」。
- **增量三 · readonly 数组**：Array.isArray 对 `readonly T[]` 同样返回 true，但谓词若写 `arg is T[]` 会把可变数组语义强加给只读值；应描述为 `readonly unknown[]` 或 `ReadonlyArray<T>`，或用泛型保留只读性。没有 `ReadonlyArray.isArray` 这个 API。
- **增量四 · 非空元组**：`arr.length > 0` 不会让编译器自动把 `T[]` 收窄成 `[T, ...T[]]`，必须写显式谓词 `arg is [T, ...T[]]`；之后 `arr[0]` 才是类型安全且语义上必定存在。
### 代码示例
```ts
// 基础：unknown 入参 + 谓词，规避 Array.isArray 的 any[] 污染
function isArray(arg: unknown): arg is unknown[] {
  return Array.isArray(arg);
}

// 元素级校验：unknown[] -> 具体元素数组
function isStringArray(arg: unknown): arg is string[] {
  return Array.isArray(arg) && arg.every((x) => typeof x === "string");
}
function isNumberArray(arg: unknown): arg is number[] {
  return Array.isArray(arg) && arg.every((x) => typeof x === "number");
}

// readonly 数组：只读语义不能被收窄成可变数组
function isReadonlyArray(arg: unknown): arg is readonly unknown[] {
  return Array.isArray(arg);
}

// 非空元组判断
function isNonEmpty<T>(arg: readonly T[]): arg is [T, ...T[]] {
  return arg.length > 0;
}

function parse(input: unknown) {
  if (isStringArray(input)) {
    input.map((s) => s.toUpperCase()); // input: string[]
  }
  if (isArray(input) && isNonEmpty(input)) {
    const first = input[0];            // input: [unknown, ...unknown[]]
    console.log(first);
  }
  const ro: readonly number[] = [1, 2, 3] as const;
  // ro.push(4);                       // 编译错误，只读
  console.log(isReadonlyArray(ro));    // true
}
parse(["a", "b"]);
```
### 面试加分点
- 能指出 Array.isArray 返回 `arg is any[]`，直接滥用会引入 any，封装成 `unknown[]` 更稳。
- 能讲清 readonly 数组与可变数组在类型谓词上的差异，避免把只读值误收窄为 `T[]`。
- 能组合「容器判定 + 元素谓词 + 非空元组」，把 unknown 逐层收窄到精确数组类型。
---

## 24. tsconfq.json 文件有什么用？（原题笔误：tsconfig.json）
> 注：题干 "tsconfq.json" 为笔误，正确文件名是 tsconfig.json。
### 一句话结论
**tsconfig.json 是 TypeScript 项目的编译配置入口，用来告诉 tsc 与 IDE 要编译哪些文件、以及按什么规则编译。**
### 原理拆解
- **定位**：目录下存在 tsconfig.json 即被识别为项目根；`tsc` 不带参数时向上查找最近的 tsconfig.json，VS Code 等 IDE 也据此启动语言服务。
- **compilerOptions 常用项**：`target`（输出语法版本）、`module`（CommonJS/ESNext/NodeNext）、`moduleResolution`（node/node16/bundler）、`lib`（DOM、ES2020 等内置声明）、`strict` 及其子项 `strictNullChecks` / `noImplicitAny`、`esModuleInterop`、`skipLibCheck`、`jsx`、`baseUrl` + `paths`（路径别名）、`outDir` / `rootDir`、`sourceMap` / `declaration` / `declarationMap`。
- **文件范围**：`files` 是显式列表，`include` / `exclude` 是 glob；exclude 默认排除 node_modules、bower_components 等；三者共同决定本次编译的输入集合。
- **extends**：继承基础配置（团队 base.json 或 `@tsconfig/node18`），子配置覆盖父配置，且相对路径基于配置文件所在目录解析，而非 cwd。
- **references**：项目引用，配合 `composite: true` 与 `tsc -b` 做 monorepo 拆分与增量构建，实现包间依赖的有序编译。
- **`tsc --noEmit` 与 IDE 优先级**：--noEmit 只做类型检查不落地产物；IDE 默认采用离当前文件最近的 tsconfig.json；命令行显式参数优先级高于 tsconfig，`tsc -p ./tsconfig.build.json` 可切换配置。
### 代码示例
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM"],
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] },
    "outDir": "dist",
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "composite": true
  },
  "include": ["src/**/*.ts", "src/**/*.tsx"],
  "exclude": ["node_modules", "dist"],
  "references": [{ "path": "../shared" }]
}
```
```json
{
  "extends": "@tsconfig/node18/tsconfig.json",
  "compilerOptions": { "outDir": "dist" },
  "include": ["src"]
}
```
### 面试加分点
- 能说清 include / exclude / files 三者的关系及默认排除规则。
- 能讲 extends 的相对路径解析基准，以及 references + composite + `tsc -b` 的 monorepo 增量构建链路。
- 能区分「编译产物」与「类型检查」：--noEmit、IDE 取最近配置、命令行参数优先级更高。
---

## 25. TypeSaipt 中的 Declare 关键字有什么用？（原题笔误：TypeScript）
> 注：题干 "TypeSaipt" 为笔误，正确拼写是 TypeScript；本题与第 10 题重合，此处补充 .d.ts 来源、declare module 扩展与 declare global 等独有增量。
### 一句话结论
**declare 用于「只声明、不实现」，告诉编译器某标识符的类型已由运行环境或 JS 库提供，编译后被完全擦除、不产生任何 JS 代码。**
### 原理拆解
- **同第 10 题**：declare 是环境声明（ambient declaration），只提供类型信息，常用来声明全局变量、全局函数、无类型 JS 库的形状。
- **增量一 · .d.ts 三种来源**：① 手写，为自有 JS / 全局变量补类型；② DefinitelyTyped 社区的 `@types/*` 包（`npm i -D @types/lodash`），由 `typeRoots` / `types` 控制加载范围；③ 自动生成，`declaration: true` 时 tsc 从 TS 源码产出 d.ts，供库发布。
- **增量二 · declare module 的两种用途**：对无类型模块做兜底声明（如 `declare module "*.svg"` 让静态资源导入合法）；对已有模块做模块增强（module augmentation，如给 express 的 Request 追加字段），依赖声明合并机制。
- **增量三 · 全局脚本 vs 模块中的 declare global**：不含 import/export 的 .d.ts 是全局脚本，其中直接 declare 即全局可见；一旦文件是模块（有 import/export），要扩展全局必须包在 `declare global { }` 内，否则只是模块局部声明——这是最高频的坑。
- **常见坑**：declare 不能带函数体或初始化值；ambient module 里的导出形状必须与运行时一致；普通 .ts 文件里的 declare 只影响本文件作用域，别误以为是全局；declare、namespace、接口合并三者作用域模型不同，混用易出错。
### 代码示例
```ts
// types/global.d.ts —— 全局脚本（无任何 import/export）
declare const APP_VERSION: string;
declare function track(event: string, payload?: object): void;

// 兜底：让 TS 认识静态资源导入
declare module "*.svg" {
  const url: string;
  export default url;
}

// 模块增强：给已有模块的接口追加字段
declare module "express-serve-static-core" {
  interface Request { userId?: string }
}
```
```ts
// types/augment.d.ts —— 文件是模块，扩展全局必须用 declare global
export {};
declare global {
  interface Window { __APP_CONFIG__: { apiBase: string } }
  var __BUILD_TIME__: number;
}
```
```ts
// app.ts（上述 d.ts 已纳入编译）
track("page_view", { id: 1 });
console.log(APP_VERSION, window.__APP_CONFIG__.apiBase);
```
### 面试加分点
- 能说出 .d.ts 三种来源，并提到 `typeRoots` / `types` 对 @types 的加载控制。
- 能讲清全局脚本与模块文件中 `declare global` 的作用域差异这一经典坑。
- 能区分 `declare module` 的两类用途：无类型模块兜底 vs 对已有模块做声明合并扩展。
---

## 26. 解释-下 TypeScript 中的枚举。（原题笔误：解释一下）
> 注：题干 "解释-下" 为笔误，应为「解释一下」。
### 一句话结论
**枚举是 TS 提供的一组具名常量集合，分数字 / 字符串 / 异构三类，编译后是真实存在的运行时对象；现代工程更推荐用 `as const` 对象 + 联合类型替代。**
### 原理拆解
- **数字枚举**：默认从 0 自增，可手动赋值；存在反向映射，因为编译产物会同时生成 `E[E["A"] = 0] = "A"` 的双向赋值，故 `Status[0]` 能取回 "Draft"。
- **字符串枚举**：成员必须初始化为字符串字面量，无反向映射，序列化可读、调试友好，代价是值要写两遍。
- **异构枚举**：混用数字与字符串成员，可读性差、易踩坑，基本不推荐。
- **常量成员 vs 计算成员**：常量成员（字面量或简单常量表达式）在编译期内联为字面量；计算成员（含函数调用）须运行时求值，且其后成员必须显式初始化。
- **const enum**：编译期完全内联、不生成运行时对象，零开销；但 `isolatedModules` 以及 Babel / SWC / esbuild 的单文件转译无法跨文件解析成员值，会失效或报错（`preserveConstEnums` 可强制保留对象），因此跨构建工具链不建议使用。
- **枚举作为类型**：枚举既是值也是类型，成员是字面量类型；不同枚举即便值相同也互不兼容，是 TS 中少有的带名义（nominal）色彩的特性。
- **现代替代**：`const Dir = { Up: "UP", Down: "DOWN" } as const` 配合 `type Dir = typeof Dir[keyof typeof Dir]`，得到精确字面量联合，无需运行时对象、tree-shaking 友好、跨工具链安全。
### 代码示例
```ts
// 数字枚举 + 反向映射
enum Status {
  Draft,      // 0
  Published,  // 1
  Archived = 10,
}
Status.Draft;   // 0
Status[0];      // "Draft" 反向映射
Status[10];     // "Archived"

// 字符串枚举（无反向映射）
enum Method {
  GET = "GET",
  POST = "POST",
}

// 常量成员 vs 计算成员
enum E {
  A = 1,
  B = A * 2,         // 常量表达式，编译期内联
  C = Math.random(), // 计算成员，运行时求值
}

// const enum：编译期内联
const enum Flag { Yes = 1, No = 0 }
const f: Flag = Flag.Yes; // 产物约为 const f = 1;

// 枚举作为类型：不同枚举互不兼容（名义化色彩）
function setStatus(s: Status) {}
setStatus(Status.Draft);
enum Other { Draft = 0 }
// setStatus(Other.Draft); // 编译错误：值相同也不兼容

// 现代替代：as const 对象 + 字面量联合
const Dir = { Up: "UP", Down: "DOWN" } as const;
type Dir = (typeof Dir)[keyof typeof Dir]; // "UP" | "DOWN"
function move(d: Dir) {}
move(Dir.Up);
```
### 面试加分点
- 能说出数字枚举反向映射的实现原理（双向赋值），以及字符串枚举没有反向映射。
- 能讲清 const enum 在 isolatedModules / Babel 单文件转译下失效的原因，并说明为何不推荐。
- 能给出 `as const` + `typeof ... [keyof typeof ...]` 替代方案，并从 tree-shaking、跨构建链角度说明优势。
---

## 27. TypeScript 的主要特点是什么？
### 一句话结论
**TypeScript 是带静态类型系统的 JavaScript 超集：开发期做类型检查、编译期擦除类型，用渐进式类型和强工具链提升大型工程的可维护性。**
### 原理拆解
- **静态类型 + 类型推断**：变量与函数具备静态类型，但多数场景无需显式标注，编译器据上下文推断；错误在编译期而非运行时暴露。
- **结构化类型（鸭子类型）**：兼容判断看成员结构而非声明名，interface 无需 implements 也能匹配，贴合 JS 习惯；这与 Java/C# 的名义类型形成对比。
- **渐进式（gradual typing）**：允许 any、@ts-ignore、JS 文件共存，严格度可按目录 / 文件 / 开关逐步收紧，老项目可近乎零成本接入。
- **编译期擦除**：类型、interface、泛型、类型断言等语法不进入产物，运行时零开销，产物就是合法 JS；代价是类型不能用于运行时校验，需配合 zod / typeof。
- **泛型与类型体操**：泛型、条件类型、映射类型、模板字面量类型、infer 等，可在类型层表达复杂约束与推导，支撑高质量库类型定义。
- **ECMAScript 超集与提案先行**：支持新语法并按 target 降级编译，早期曾先行落地装饰器、可选链等提案。
- **声明文件生态与 IDE**：.d.ts + DefinitelyTyped 让海量 JS 库获得类型，IDE 由此得到补全、跳转、重构、内联文档。
- **收益与代价**：收益是重构安全、协作成本下降、类型即文档；代价是编译与配置成本、类型体操的心智负担、构建链集成与部分库类型不准。
### 代码示例
```ts
// 类型推断 + 结构化类型
const count = 1;              // const 推断为字面量 1，let 则为 number
interface Point { x: number; y: number }
function len(p: Point) { return Math.hypot(p.x, p.y); }
len({ x: 1, y: 2 });          // 结构匹配即可，无需 implements

// 泛型与类型映射
type ApiResult<T> = { data: T; error?: string };
type Keys<T> = keyof T;

// 编译期擦除：类型与泛型参数不进入 JS 产物
function identity<T>(v: T): T { return v; }
const n = identity<number>(42);
```
### 面试加分点
- 能点明「编译期擦除」意味着类型不影响运行时，也意味着不能做运行时类型校验。
- 能说清结构化类型与名义类型的区别，并举例 interface 无需 implements 即可匹配。
- 能客观陈述收益与代价，体现工程判断而非只会罗列特性。
---

## 28. Typesaipt 中的方法重写是什么？（原题笔误：TypeScript）
> 注：题干 "Typesaipt" 为笔误，正确拼写是 TypeScript。
### 一句话结论
**方法重写（override）是子类重新实现父类同名方法，签名必须兼容（返回协变、参数双变），用 `override` 关键字可让编译器校验父类确实存在该方法。**
### 原理拆解
- **定义与多态**：子类覆盖父类方法实现，运行时经原型链分派；`super.method()` 可复用父类逻辑再扩展。
- **签名兼容规则**：返回类型协变（子类返回须为父类返回的子类型）；参数在「方法语法」下采用双变（bivariant，为兼容事件 / 回调等历史模式），而在 `strictFunctionTypes` 下函数属性参数是逆变；实践上重写时保持参数一致最稳妥。可见性只能放宽不能收紧（protected 可改 public）。
- **override 关键字（TS 4.3）**：配合 `noImplicitOverride: true`，编译器强制校验父类确有同名方法——父类方法被改名或删除时子类立即报错，避免「悄悄变成一个新方法」；大型重构的安全网。
- **private 不可重写**：private 成员对子类不可见，子类同名只是新成员（某些版本直接报错）；protected 才可重写。
- **与重载（overload）的区别**：重写发生在父子类之间、运行时多态、签名须一致；重载是同一作用域内多个签名 + 单一实现、编译期按实参选签名。二者常被混淆，implements 实现接口则只约束结构、无 super 可调用。
### 代码示例
```ts
class Animal {
  constructor(public name: string) {}
  move(distance: number): string {
    return `${this.name} moved ${distance}m`;
  }
  protected speak(): string { return "..."; }
  private secret(): string { return "hidden"; }
}

class Dog extends Animal {
  // noImplicitOverride 下省略 override 会报错；父类改名也会在此暴露
  override move(distance: number): string {
    return `${super.move(distance)} by running`;
  }
  // protected 可放宽为 public，不能反向收紧
  override speak(): string { return "wang"; }
  // private 不可重写：下面这行会报错
  // override secret(): string { return "x"; }
}

// 重载 vs 重写：多个签名 + 一份实现
class Printer {
  print(x: string): void;
  print(x: number): void;
  print(x: string | number): void { console.log(x); }
}

const d: Animal = new Dog("Rex");
console.log(d.move(10)); // 多态：实际调用 Dog 的实现
```
### 面试加分点
- 能说清 `override` + `noImplicitOverride` 的价值：父类改名 / 删除时编译期暴露，而非静默产生新方法。
- 能区分重写、重载与 implements，指出重写是运行时多态、重载只有一份实现体。
- 能讲清返回协变、方法参数双变与 strictFunctionTypes 下函数属性逆变的差异，以及 private 不可重写。
---

## 29. 什么是 Typescript 映射文件？（原题笔误：TypeScript）
> 注：题干 "Typescript" 大小写不规范，规范写法为 TypeScript；本题的「映射文件」需区分 `.d.ts` 声明文件与 `.map` source map 两类。
### 一句话结论
**「映射文件」常指两类：`.d.ts` 声明文件把 JS 库映射出类型，`.map` source map 把编译产物映射回源码；前者服务类型检查，后者服务调试。**
### 原理拆解
- **两类映射别混淆**：① `.d.ts` declaration file 只含类型声明、不含实现，给无类型的 JS 库补类型（由 `declaration: true` 自动生成、手写或 @types 提供），只影响编译期；② `.map` source map 是 JSON，记录生成代码每个位置与源码的对应（version / sources / names / VLQ 编码的 mappings / sourcesContent），让 DevTools 在调试压缩后的 JS 时显示并断点到原始 TS。
- **生成链路**：`sourceMap: true` 产出 `.js.map`，编译器在产物末尾追加 `//# sourceMappingURL=index.js.map` 注释指向它；`inlineSourceMap` 直接内联，`inlineSources` 把源码内容嵌进 map；经 webpack / vite / terser 多级转译时需每级都开 map 并串联（source-map-loader）。
- **declarationMap**：`declarationMap: true` 产出 `.d.ts.map`，把 `.d.ts` 声明映射回 `.ts` 源码，让 IDE 的「转到定义」直接跳到库源码而非声明文件，库作者发布时很有价值。
- **生产环境**：公开 .map 等于公开源码（含注释、变量名、业务逻辑），通常不上传 CDN，或采用 hidden source map（产物不带 sourceMappingURL 注释、只把 map 上传给 Sentry 等监控平台还原堆栈）。source map 只影响调试体验，不改变运行逻辑。
### 代码示例
```json
{
  "compilerOptions": {
    "sourceMap": true,
    "inlineSources": true,
    "declaration": true,
    "declarationMap": true,
    "outDir": "dist"
  }
}
```
```json
{
  "version": 3,
  "file": "index.js",
  "sourceRoot": "",
  "sources": ["../src/index.ts"],
  "sourcesContent": ["export const greet = (n: string) => `hi ${n}`;"],
  "names": ["greet"],
  "mappings": "AAAA,SAAS,GAAG"
}
```
### 面试加分点
- 能主动区分 `.d.ts`（类型映射）与 `.map`（源码位置映射），点破题目措辞的歧义。
- 能讲清 sourceMappingURL 注释、多级转译时 map 串联、declarationMap 对「跳到定义」的作用。
- 能谈生产环境源码泄露风险：不公开 map、hidden source map、仅上传给 Sentry 还原堆栈。
---

## 30. Typesaipt 中的类型有哪些？（原题笔误：TypeScript）
> 注：题干 "Typesaipt" 为笔误，正确拼写是 TypeScript；本题与第 20 题重合，此处从「类型层级 / 可赋值性」视角补充增量。
### 一句话结论
**同第 20 题的基础分类；增量是从类型层级看：any / unknown 为顶层，object 与基础类型居中，字面量更窄，never 是底类型，配合协变逆变与收窄决定可赋值性。**
### 原理拆解
- **类型层级（由宽到窄）**：顶层 any（逃逸）与 unknown（安全顶层，吸收一切）；引用 / 复合层 object、Object、{}、数组、元组、函数、类、interface；基础原始类型 string / number / boolean / symbol / bigint / null / undefined；字面量类型 "a"、1、true 及枚举成员位于对应基础类型之下；底类型 never 无任何值，是所有类型的子类型，用于穷尽检查与不可达分支。
- **可赋值性方向**：子类型可赋给父类型（"a" → string → unknown），反向除 any 外一律要先收窄。
- **协变 / 逆变 / 双变**：返回值、只读属性、数组按协变（跟随子类型方向）；函数参数在 `strictFunctionTypes` 下逆变（能接受更宽参数的函数可赋给要求窄参数的位置）；方法语法的参数为兼容历史而双变。
- **类型收窄**：控制流分析把宽类型 narrowed 到窄类型（typeof / instanceof / in / 谓词 / 可辨识联合），是 unknown 与联合类型落地使用的必经路径。
- **兼容判断**：结构化类型按成员匹配，不看名字。可赋值性速查（行=源，列=目标）：

| 源 \ 目标 | any | unknown | object | string | never |
|---|---|---|---|---|---|
| any | ✓ | ✓ | ✓ | ✓ | ✗ |
| unknown | ✓ | ✓ | ✗ | ✗ | ✗ |
| string | ✓ | ✓ | ✗ | ✓ | ✗ |
| "a" | ✓ | ✓ | ✗ | ✓ | ✗ |
| never | ✓ | ✓ | ✓ | ✓ | ✓ |

即 never 可赋给一切，任何类型都不能赋给 never（除 never 自身）；unknown 只能赋给 unknown / any。
### 代码示例
```ts
// 层级与可赋值性
let top: unknown = "hello";       // string -> unknown
// let s: string = top;           // 错误，需先收窄
let lit: "a" = "a";
let str: string = lit;            // 字面量 -> 基础类型

// never 是底类型
function assertNever(x: never): never {
  throw new Error(`Unexpected: ${String(x)}`);
}

// 协变：返回值方向
type Producer<T> = () => T;
const p: Producer<"a"> = () => "a";
const p2: Producer<string> = p;   // "a" -> string，协变成立

// 逆变：strictFunctionTypes 下的函数参数
type Consumer<T> = (x: T) => void;
const c: Consumer<string> = (_x: string) => {};
const c2: Consumer<"a"> = c;      // 接收更宽的 string，可赋给要求 "a" 的位置

// 收窄
function f(v: unknown) {
  if (typeof v === "string") v.toUpperCase(); // unknown -> string
}
```
### 面试加分点
- 能画出类型层级（unknown 顶 / never 底 / 字面量窄于基础类型）并用可赋值性表说明方向。
- 能准确区分协变（返回 / 只读）与逆变（strictFunctionTypes 下函数参数），并解释方法参数双变的历史成因。
- 能把「收窄」与层级关联起来：unknown / 联合必须经控制流收窄才能安全使用。
---

## 31. 如何检查 TypeScript 中的 null undefined
### 一句话结论
**开启 `strictNullChecks`（或 `strict`）让 null / undefined 成为独立类型，再用可选链 `?.`、空值合并 `??`、类型守卫与工具类型在编译期把它们挡住。**
### 原理拆解
- **strictNullChecks**：开启后 null / undefined 不再隐含可赋给其他类型，`string | null` 必须显式处理；`strict: true` 默认包含它。关闭时所有类型都隐含允许空值，检查形同虚设。
- **`?.` 可选链**：`obj?.a?.b` 遇 null / undefined 短路返回 undefined，编译期把结果类型补上 undefined。
- **`??` vs `||`**：`??` 仅在 null / undefined 时取右侧，0、""、false 都被保留；`||` 对所有 falsy 都取右侧。给数值 0、空字符串设默认值时必须用 `??`，这是最高频踩坑点。
- **非空断言 `!`**：直接抹掉 null / undefined，不产生任何运行时检查，滥用会在运行时炸；仅在编译器无法推断但你确知安全的极窄场景使用，能用守卫替代就别用。
- **类型守卫**：`typeof x === "undefined"`、`x != null`（宽松等一次排除 null 与 undefined）、自定义谓词 `isDefined`。
- **可选参数 / 属性与工具类型**：`?` 本质是 `T | undefined`；`Required<T>` 用映射类型 `-?` 去掉可选性，`NonNullable<T>` 剔除空值。
- **`Array.filter(Boolean)` 的坑**：TS 不会据此收窄，结果仍是 `(T | null | undefined)[]`；必须写类型谓词 `filter((x): x is T => x != null)` 或复用 `isDefined` 守卫，才能得到 `T[]`。
### 代码示例
```ts
// tsconfig: { "strict": true } 内含 strictNullChecks
interface Config { timeout?: number; name?: string }
function read(c: Config) {
  const t = c.timeout ?? 3000;          // 0 会保留；用 || 会误判
  const n = c.name?.trim() ?? "anonymous";
  const forced = c.name!.toUpperCase(); // 非空断言：危险，仅确知存在时用
  return { t, n, forced };
}

// 守卫：一次排除 null 与 undefined
function isDefined<T>(x: T | null | undefined): x is T {
  return x != null;
}
const maybe: string | undefined = "x";
if (isDefined(maybe)) maybe.toUpperCase(); // 收窄为 string

const arr: (number | null | undefined)[] = [1, null, 2, undefined, 0];
const bad = arr.filter(Boolean);           // 仍不收窄
const good: number[] = arr.filter((x): x is number => x != null);

// typeof 守卫
function len(s: string | null | undefined): number {
  if (typeof s === "string") return s.length;
  return 0;
}

// 工具类型
type C = NonNullable<string | null | undefined>; // string
type R = Required<Config>;                       // { timeout: number; name: string }
```
### 面试加分点
- 能讲清 `??` 与 `||` 对 0 / "" 的差异，这是最常考的坑。
- 能指出 `filter(Boolean)` 不收窄，必须用类型谓词或 isDefined 守卫。
- 能说明非空断言 `!` 无运行时检查、应优先用守卫，并配合 `NonNullable` / `Required` 使用。
---

## 附录 A：一页速查（面试前 5 分钟）

| 主题 | 必须记住的关键词 |
| --- | --- |
| 类型层级 | `unknown` 顶层 / `never` 底类型；`any` 是逃逸舱且会传染；联合吸收 `unknown \| T = unknown`，交叉 `unknown & T = T` |
| 类型收窄 | typeof / instanceof / in / 可辨识联合 / 类型谓词 `arg is T` / 断言 `as`；`unknown` 必须先收窄才能用 |
| interface vs type | 声明合并、`extends` 与 `&`、type 能表达联合/元组/映射/条件类型；对外 API 用 interface，组合用 type |
| 泛型 | 类型参数化、`extends` 约束、默认值、推断、编译期擦除、无运行时开销 |
| 函数类型 | 重载签名 + 实现签名（实现签名外部不可见）、void 可正常返回、never 永不返回、穷尽检查 |
| 类 | public / private / protected / readonly、参数属性、`#` 私有字段（运行时）、`override` + `noImplicitOverride`、抽象类 |
| 声明文件 | `declare` 不产生 JS、`.d.ts` 三种来源（手写 / `@types` / `tsc --declaration`）、`declare global`、ambient module |
| 工程配置 | `strict` 全家桶、`strictNullChecks`、`noImplicitAny`、`moduleResolution`、`paths`、`skipLibCheck`、`extends`、`noEmit` |
| 枚举 | 数字枚举反向映射、字符串枚举无反向映射、`const enum` 内联与 `isolatedModules` 冲突、替代方案 `as const` |
| 工具类型 | Partial / Required / Pick / Omit / Record / Exclude / Extract / ReturnType / Awaited / NonNullable |
| 空值安全 | `??` 与 `\|\|` 对 0 / "" 的差异、`?.`、非空断言 `!` 无运行时检查、`filter(Boolean)` 不收窄 |

## 附录 B：回答 TS 题的通用框架

1. **先给一句话结论**（面试官最想先听到判断，例如「unknown 是安全的顶层类型，any 是关闭检查」）；
2. **区分编译期与运行时**：类型擦除、类型守卫只是编译期约定、`declare` 与枚举的运行时产物，这是最容易拉开差距的一层；
3. **给最小可编译示例**：一段 5~10 行的 `ts` 代码胜过三句形容词；
4. **主动对比**：any vs unknown、interface vs type、never vs void、namespace vs module、private vs `#`；
5. **说坑与权衡**：非空断言、`as` 断言欺骗编译器、`const enum` 与 Babel 不兼容、`Array.isArray` 窄化成 `any[]`；
6. **落到工程**：`strict` 迁移路径、`allowJs` / `checkJs`、CI 中 `tsc --noEmit`、公共 API 的 `.d.ts` 治理。

---

*本文档由图片题目逐条整理，答案结合 TypeScript 5.x（strict 模式）类型系统、编译器行为与工程实践编写；原图重复/近似题均保留独立题号并补增量角度，代码示例为便于说明做了精简，生产使用需补充边界处理。*

