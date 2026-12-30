# 飞书前端整理 - Vue（34 题详解）

> 来源：图片《飞书前端整理-Vue》面试题清单，共 34 题。
> 整理方式：逐题给出「一句话结论 → 原理拆解 → 代码/流程 → 面试加分点」，按面试口述顺序组织。
> 题目文字按原图转录（含原图笔误，如 `fber`、`addEventListeners`、`说-下`），明显笔误在括号中标注。
> 整理日期：2026-12-03

---

## 目录

| # | 题目 | # | 题目 |
| --- | --- | --- | --- |
| 1 | 有数据响应式，为何还要 diff | 18 | computed 和 watch 区别 |
| 2 | Vue3 为什么不需要时间分片 | 19 | vuex 辅助函数怎么使用 |
| 3 | 为什么引入 Composition API | 20 | Vue3 实现一个 Modal 怎么设计 |
| 4 | 事件机制 + 手写 $on/$off/$emit/$once | 21 | Tree-shaking 特性与举例 |
| 5 | computed 为什么能依赖另一个 computed | 22 | Composition API vs Options API |
| 6 | vm.$set 原理 | 23 | Vue3 性能提升体现在哪几方面 |
| 7 | 怎么定义全局方法 | 24 | Vue3 设计目标与优化 |
| 8 | 父组件怎么监听子组件生命周期 | 25 | 怎么处理项目中的错误 |
| 9 | 原生 addEventListener 要手动销毁吗 | 26 | 部署与刷新 404 |
| 10 | Vue3 响应式设计原理 | 27 | 如何解决跨域 |
| 11 | created 与 mounted 时间差受什么影响 | 28 | 权限管理与按钮级权限 |
| 12 | 推荐在哪个生命周期发请求 | 29 | 大型项目结构与组件划分 |
| 13 | React 需要 Fiber，Vue 为什么不需要 | 30 | axios 封装 |
| 14 | SPA 首屏慢怎么解决 | 31 | Vue 的 diff 算法 |
| 15 | Vite 原理 | 32 | 虚拟 DOM 与实现思路 |
| 16 | Vue2 为什么检测不到数组变化 | 33 | keep-alive 理解 |
| 17 | Vue 页面渲染流程 | 34 | Vue.observable 是什么 |

---

## 1. Vue 有了数据响应式，为何还要 diff？

### 一句话结论
**响应式解决「谁需要更新」，diff 解决「DOM 具体怎么改」**，两者粒度不同、职责正交，不能互相替代。

### 原理拆解

1. **响应式的粒度是「组件」不是「DOM 节点」**。
   Vue2 中每个组件一个渲染 Watcher；Vue3 中每个组件一个 `componentUpdateEffect`。数据变化时，框架只知道「这个组件的渲染函数要重跑」，会生成一棵**全新的 VNode 树**。至于新旧两棵树里哪个 `<li>` 该改文本、哪个该移动、哪个该删除，响应式系统一无所知——必须靠 diff 比对得出。

2. **响应式追踪的是「数据依赖」，不是「结构变化」**。以下场景数据变了，但仅靠响应式推不出 DOM 操作：
   - `v-for` 列表顺序变化（哪些节点该移动）；
   - `v-if` 分支切换导致元素类型改变（`<div>` → `<span>`，必须销毁重建）；
   - 动态组件 `<component :is>`、路由切换导致子树整体替换；
   - 相同数据渲染出不同数量的子节点。

3. **不做 diff 就只能全量替换 DOM**，代价不可接受：
   - 丢失输入框焦点、光标位置、滚动位置、未提交的表单内容；
   - 打断 CSS 过渡/动画，视频/`<canvas>` 重新初始化；
   - 第三方库（地图、图表、播放器）持有的 DOM 引用失效；
   - 大量无谓的创建/删除节点，性能反而更差。

4. **Vue3 的答案是「响应式 + 编译信息 + diff」三级配合**：
   编译器在构建期给模板打上 `patchFlag`、静态提升、生成 block 树的 `dynamicChildren`，运行时 diff 只遍历**动态节点数组**，把比对范围从整棵 VNode 树压缩到几个动态节点。也就是说 Vue3 不是取消 diff，而是让 diff 变得极便宜。

5. **对照系**：Solid / Svelte 走的是另一条路——编译期为每个绑定生成精确的 DOM 更新语句，订阅粒度做到「节点/属性」级，因此**不需要虚拟 DOM 和 diff**。Vue 保留组件级订阅 + diff，是为了兼顾 `render` 函数、动态组件等运行时灵活性与订阅对象的内存开销（避免每个绑定都创建一个订阅）。

### 面试加分点
- 提到「响应式是推送式变更通知，diff 是拉取式结构比对」这句概括很容易出彩。
- 主动补充 Vue3 的 `patchFlag` / `block tree` / `v-memo`，说明理解优化方向是「让 diff 的范围更小」而不是「消灭 diff」。
- 能对比细粒度响应式框架，说明你理解这是架构选型而非能力缺陷。

---

## 2. Vue3 为什么不需要时间分片？

### 一句话结论
因为 Vue 的更新**范围天然小、单次耗时天然短**，不需要把渲染拆成可中断的帧片段；引入时间分片带来的复杂度远大于收益。

### 原理拆解

**先说 React 为什么需要**：React 的状态更新是从根组件**递归重新执行整棵组件树**的函数（render phase），即使只有某个深层节点变化，也要走完父链并生成完整的新 element 树。这是不可中断的递归，组件树一大就容易占用主线程几十甚至上百毫秒，阻塞输入与动画 → 需要 Fiber 把递归改造成可中断的链表遍历 + 时间切片。

**Vue 不需要的四个理由**：

1. **精确的组件级依赖追踪**：Proxy 的 `track/trigger` 让一次数据变更只把**订阅了这份数据的组件**标记为待更新，不需要从根节点遍历整棵树。更新规模与「整棵树大小」解耦，只与「受影响组件数」有关。
2. **批量异步调度**：`queueJob` 对同一个组件的更新去重并按组件 id 排序（保证父先于子），一个 tick 内无论改多少次数据，都只 flush 一次，走 `Promise.resolve().then()` 微任务。
3. **编译期优化**：静态提升让静态节点只创建一次；`patchFlag` + `dynamicChildren` 让 diff 只处理动态节点，复杂度接近 O(动态节点数)。
4. **渲染是同步且不可中断的整体**，因此不存在并发渲染的经典难题：副作用执行时机不确定、 tearing（同一帧内读到不同版本状态）、低优先级任务饥饿、生命周期/副作用被重复执行、调试困难。

**权衡要说清楚**：
- 极端场景（一次渲染上万个节点、巨量图表）Vue 一样会卡，正确解法是**虚拟滚动、分页、Web Worker 计算、按可视区域渲染**，而不是让框架做时间切片。
- Fiber 对 React 的价值不只是「性能」，更是 `useTransition`、`Suspense`、离屏渲染等**并发特性的基础设施**。Vue 走的是另一条优化路线（编译期信息 + 精确订阅），目标一致、手段不同。
- Vue 内部也有优先级概念（如 `queuePostFlushCb`、pre/post flush 队列），但那是**执行顺序**，不是**可中断渲染**。

### 面试加分点
把结论落到「架构取舍」而不是「Vue 比 React 快」：Fiber = 用复杂运行时换取可中断与并发能力；Vue = 用编译期信息换取简单运行时与更细的更新范围。

---

## 3. Vue3 为什么要引入 Composition API？

### 一句话结论
Options API 让**同一个功能的代码被按选项类型强制切散**，且逻辑复用只能靠 mixin；Composition API 让代码按「功能」聚合，并把复用单元变成普通 JS 函数。

### 原理拆解

**Options API 的三个痛点**：

1. **逻辑碎片化**：一个「用户搜索」功能，`query` 在 `data`、请求在 `methods`、结果在 `computed`、防抖在 `watch`、初始化在 `mounted`、清理在 `beforeDestroy`。组件一旦到几百行，读一个功能要反复上下跳（俗称「上下反复横跳」）。
2. **复用机制弱**：
   - `mixins`：命名冲突（后者覆盖前者）、来源隐晦（模板里一个 `this.foo` 不知道来自哪个 mixin）、隐式依赖、多个 mixin 组合时关系不透明、TS 推导困难；
   - 作用域插槽 / 无渲染组件：能复用但会引入额外的组件层级和性能开销。
3. **TS 支持差**：`this` 是框架运行时合并出来的类型，需要 `Vue.extend` / `defineComponent` 辅助，跨 mixin 后类型容易退化成 `any`。

**Composition API 怎么解**：
- `setup` / `<script setup>` 里可以**按功能把 ref、computed、watch、生命周期收拢成一段连续代码**，再整体抽成 `useXxx()` 函数；
- 返回值是显式的变量与函数，调用方看得见依赖来源，没有 `this` 魔法；
- 纯 JS 函数天然支持类型推导、单元测试、跨组件/跨项目复用、相互嵌套组合；
- `<script setup>` 编译后无需 `return` 暴露、模板直接访问顶层绑定，闭包与产物体积更小。

**它不是替代而是补充**：Vue3 完整保留 Options API，官方建议小组件继续用 Options（结构固定、心智负担低），复杂逻辑、需要复用、需要 TS 的场景用 Composition；同一项目甚至同一组件可混用。

### 加分点
- 提一句 Vue2.7 已回溯支持 Composition API，说明这不是「Vue3 专属语法」而是能力演进。
- 主动说坑：composable 必须在 `setup` 的**同步调用栈**内使用（依赖 `getCurrentInstance()` 注册 `onMounted` 等）；`reactive` 直接解构会丢失响应性，需要 `toRefs`。

---

## 4. 谈谈 Vue 事件机制，并手写 `$on`、`$off`、`$emit`、`$once`

### 一句话结论
Vue 里其实有**三套不同的「事件」**：模板 DOM 事件、组件自定义事件（本质是 props 回调）、Vue2 实例事件总线（`$on/$off/$once/$emit`）。手写题考的是第三套发布订阅模式。

### 原理拆解

| 类型 | 写法 | 底层机制 |
| --- | --- | --- |
| 原生 DOM 事件 | `@click="fn"` | 编译成 `onClick` prop，最终 `addEventListener`；修饰符由编译器转成包装函数 |
| 组件自定义事件 | `<Child @select="fn" />` / `emit('select', data)` | 编译成 `onSelect` prop，子组件 `emit` 查 `instance.vnode.props` 取回调执行；**不冒泡**，需要逐层转发 |
| 实例事件总线（Vue2） | `vm.$on('x', fn)` | 每个实例内置 `_events: { [name]: Fn[] }`，标准发布订阅；生命周期钩子触发时会额外 `$emit('hook:mounted')` |

> **Vue3 变更**：移除了实例上的 `$on` / `$off` / `$once`（避免被滥用成全局事件总线），只保留 `$emit` 用于组件自定义事件；跨组件通信推荐 `mitt` / `tiny-emitter` / `provide-inject` / Pinia。

### 手写实现

```ts
type Handler = (...args: any[]) => void
interface OnceHandler extends Handler { fn?: Handler }

class Emitter {
  private events = new Map<string, Handler[]>()

  /** 支持数组一次性注册多个事件 */
  $on(event: string | string[], fn: Handler): this {
    const list = Array.isArray(event) ? event : [event]
    list.forEach((name) => {
      const handlers = this.events.get(name) ?? []
      handlers.push(fn)
      this.events.set(name, handlers)
    })
    return this
  }

  /** 包装一层：执行前先解绑自身，再调用原回调 */
  $once(event: string, fn: Handler): this {
    const wrap: OnceHandler = (...args) => {
      this.$off(event, wrap)
      fn.apply(this, args)
    }
    wrap.fn = fn // 保留原引用，便于 $off(event, originalFn) 也能移除
    return this.$on(event, wrap)
  }

  /**
   * 三种重载：
   * $off()                 清空全部
   * $off(event | events)   清空该事件全部回调
   * $off(event, fn)        移除指定回调（兼容 $once 包装函数）
   */
  $off(event?: string | string[], fn?: Handler): this {
    if (!event) { this.events.clear(); return this }

    const list = Array.isArray(event) ? event : [event]
    list.forEach((name) => {
      if (!fn) { this.events.delete(name); return }
      const handlers = this.events.get(name)
      if (!handlers) return
      this.events.set(name, handlers.filter(
        (h) => h !== fn && (h as OnceHandler).fn !== fn
      ))
    })
    return this
  }

  $emit(event: string, ...args: any[]): this {
    const handlers = this.events.get(event)
    if (!handlers?.length) return this
    // 复制一份，避免回调内部 $off / $once 影响本次遍历
    ;[...handlers].forEach((fn) => fn.apply(this, args))
    return this
  }
}
```

### 关键细节（面试官常追问）
- `$emit` 必须**复制数组**再遍历，否则 `$once` 在遍历中 splice 会导致漏执行。
- `$once` 的包装函数要挂 `fn` 指向原函数，否则用户拿原函数引用去 `$off` 解不掉。
- `$off` 无参清空、`$emit` 返回 `this` 支持链式调用。
- 回调里的 `this` 用 `fn.apply(this, args)` 绑定到 emitter。

---

## 5. computed 计算值为什么还可以依赖另外一个 computed 计算值？

### 一句话结论
因为 **computed 同时扮演两个角色**：对上游是「订阅者」，对下游是「可被订阅的依赖源」，所以能形成链式依赖并逐层传递缓存。

### 原理拆解

**核心模型**：computed 是一个带 `dirty`（脏标记）的懒执行 effect —— 创建时不求值，**读取 `.value` 时才计算**；计算期间把自己设为当前活跃订阅者，被读取的响应式数据把它收集进依赖集合。

**Vue3 的实现（`ComputedRefImpl`）**：
```ts
class ComputedRefImpl<T> {
  public dep?: Dep = undefined        // ← 下游订阅者存在这里（角色：依赖源）
  private _value!: T
  public _dirty = true
  public readonly effect: ReactiveEffect<T>   // ← 上游依赖收集（角色：订阅者）

  get value() {
    trackRefValue(this)                // 让「当前正在读我的 effect」订阅我
    if (this._dirty) {
      this._dirty = false
      this._value = this.effect.run()  // 重算，期间 activeEffect = 我，收集底层 ref
    }
    return this._value
  }
  set value(v) { /* 有 setter 时走用户函数；否则 warn */ }
}
```
`effect` 的 `scheduler` 不是重新计算，而是：
```ts
scheduler = () => {
  if (!this._dirty) {
    this._dirty = true
    triggerRefValue(this)   // 通知下游：我的值可能变了
  }
}
```

**依赖链走一遍**（`fullName` 依赖 `reverseName`，`reverseName` 依赖 `firstName`）：
1. 渲染 effect 读 `fullName.value` → `trackRefValue(fullName)`，渲染 effect 被收进 `fullName.dep`；
2. `fullName` 是 dirty → 执行 getter → 读 `reverseName.value` → `trackRefValue(reverseName)`，`fullName.effect` 被收进 `reverseName.dep`；
3. `reverseName` 也是 dirty → 执行 getter → 读 `firstName.value` → `firstName.dep` 收进 `reverseName.effect`；
4. `firstName` 变化 → 通知 `reverseName.effect` 的 scheduler → `reverseName._dirty = true` + `triggerRefValue(reverseName)` → 通知 `fullName.effect` → `fullName._dirty = true` + 通知渲染 effect；
5. 渲染重跑时**自顶向下逐级按需重算**（懒求值），中间结果带缓存，重复读不重算。

**Vue2 的实现稍绕但同理**：computed Watcher 用 `lazy:true` + `dirty`；它自身持有一个 `dep`（Watcher 内部 `this.deps` 之外还有 `new Dep()`），`evaluate()` 后调用 `depend()`，把当前 `Dep.target` 收集到它所有上游 dep 中——让「读它的 Watcher」也订阅底层数据。

**Vue3.4+ 的优化**：引入 `globalVersion` 与 computed 版本比较，只有当上游 computed **重算后值确实变化**才继续触发下游，避免「值没变也白跑一遍下游 effect」。

### 加分点
- 循环依赖（`a` 依赖 `b`，`b` 依赖 `a`）会无限递归/栈溢出。
- computed 的 getter 必须**同步、纯净**：不能发请求、不能修改其他响应式状态（有缓存 + 可能在渲染期间执行，容易引发无限更新）。
- 需要异步派生值时，用 `watch` + `ref` 或 `asyncComputed`（VueUse）。

---

## 6. 说-下 `vm.$set` 原理（原题笔误，应为「说下」）

### 一句话结论
`$set` 是 Vue2 为 `Object.defineProperty` 打的补丁：**给后加的属性补做一次 `defineReactive`，再手动 `notify` 通知更新**。Vue3 基于 Proxy 后已彻底移除。

### 背景
Vue2 初始化时递归遍历 `data` 的**已有属性**，用 `Object.defineProperty` 逐个装 getter/setter。之后新增的属性没经过这一步，框架既拦截不到它的赋值，也没有为它建立依赖；删除属性（`delete obj.x`）同样拦不住。数组下标赋值与 `length` 修改也不生效（见第 16 题）。

### 源码逻辑（`src/core/observer/index.ts`）

```js
export function set(target, key, val) {
  // 1) 数组：借重写的 splice 变向触发通知
  if (Array.isArray(target) && isValidArrayIndex(key)) {
    target.length = Math.max(target.length, key)
    target.splice(key, 1, val)      // 重写的 splice 内部会 ob.dep.notify()
    return val
  }
  // 2) key 已存在 → 本来就是响应式的，直接赋值即可
  if (key in target && !(key in Object.prototype)) {
    target[key] = val
    return val
  }
  const ob = target.__ob__
  // 3) Vue 实例 / 根 data 不允许动态添加根级响应式属性
  if (target._isVue || (ob && ob.vmCount)) {
    warn('Avoid adding reactive properties to a Vue instance or its root $data')
    return val
  }
  // 4) 目标本来就不是响应式对象 → 无需处理
  if (!ob) { target[key] = val; return val }

  // 5) 核心：给新属性补上 getter/setter；val 是对象则由 defineReactive 内 observe() 递归
  defineReactive(ob.value, key, val)
  ob.dep.notify()                   // 通知依赖该对象的 watcher 重新渲染
  return val
}
```

**配套 `Vue.delete` / `vm.$delete`**：`delete target[key]` 后同样 `ob.dep.notify()`（数组走 `splice`）。

### 为什么 Vue3 不需要
Proxy 拦截的是**整个对象**的 `set` / `deleteProperty` / `has` / `ownKeys`，新增与删除属性天然可感知：
```ts
set(target, key, value, receiver) {
  const hadKey = hasOwn(target, key)
  const result = Reflect.set(target, key, value, receiver)
  if (hasChanged(value, oldValue)) {
    trigger(target, key, hadKey ? TriggerOpTypes.SET : TriggerOpTypes.ADD)
    // ADD 会额外触发依赖 ITERATE_KEY 的 effect（Object.keys / for...in / 数组 length）
  }
  return result
}
```
所以 Vue3 里 `obj.newProp = 1`、`delete obj.x`、`arr[3] = v`、`arr.length = 0` 都是响应式的，`$set` / `$delete` 被移除。

### 加分点
- `$set` 不能给 Vue 实例或根 `data` 加属性 → 必须在 `data` 里**预先声明**所有根级字段（哪怕初始为 `null`）。
- `defineReactive(ob.value, ...)` 用的是 `ob.value` 而非 `target`：因为 `ob.value` 是被 observe 的那个对象，与 Proxy 场景对应。
- Vue2 数组元素本身是对象时，`dependArray()` 会递归收集元素内部对象的 `dep`，这也是「数组里对象的属性变化能触发更新」的原因。

---

## 7. 怎么在 Vue 中定义全局方法？

### 一句话结论
Vue2 挂 `Vue.prototype`，Vue3 用 `app.config.globalProperties`；但**更推荐 `provide/inject` 或直接 import 的 composable**。

### 各方案与取舍

**Vue2**
```js
// main.js
Vue.prototype.$formatDate = (v) => dayjs(v).format('YYYY-MM-DD')
// 插件形式（推荐，可带 options、可复用）
const MyPlugin = {
  install(Vue, options) {
    Vue.prototype.$fmt = fn
    Vue.mixin(/* 慎用：影响每一个组件 */)
  }
}
Vue.use(MyPlugin)
```

**Vue3**
```ts
// 方案 A：全局属性（模板可直接用，但 <script setup> 里没有 this，用不到）
app.config.globalProperties.$fmt = fn
// TS 需补充类型声明
declare module 'vue' {
  interface ComponentCustomProperties { $fmt: typeof fn }
}

// 方案 B：provide / inject（推荐，显式依赖、易 mock、类型安全）
app.provide('fmtKey', fn)
const fmt = inject<typeof fn>('fmtKey')!

// 方案 C：插件
app.use({ install(app, options) { app.provide('fmtKey', fn) } })

// 方案 D：最推荐 —— 纯 ES module / composable
// utils/format.ts  →  export function fmtDate() {}
import { fmtDate } from '@/utils/format'   // 可 tree-shaking、可测试、无全局污染
```

### 取舍表
| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| `globalProperties` | 模板中零成本使用 | `setup` 中不可见、隐式依赖、命名冲突、无法 tree-shaking、TS 需手动声明 |
| `Vue.mixin` | 能注入生命周期 | 影响所有组件、性能与调试灾难，**不推荐** |
| `provide/inject` | 显式、可替换、支持类型、作用域可控 | 只能在 setup 中用、跨层级传递链路长时不好追踪 |
| ES module / composable | 最干净、可摇树、可单测 | 每个用到的地方要 import |

### 加分点
- 命名用 `$` 前缀是 Vue 的约定，用于区分用户实例字段与框架内置属性。
- 全局方法本质是「隐式依赖」，组件单元测试必须 mock 整个 app 才能跑；从可维护性看，**优先 import**。
- 全局注册过多组件/方法会破坏 tree-shaking（打包器无法判断它们是否被使用）。

---

## 8. Vue 中父组件怎么监听到子组件的生命周期？

### 一句话结论
Vue2 用 `@hook:mounted`，Vue3 改成 `@vue:mounted`；但工程上更推荐**子组件主动 `emit` 一个语义化事件**。

### 四种方式

```vue
<!-- 1) Vue2：hook: 前缀 -->
<Child @hook:mounted="onChildMounted" />

<!-- 2) Vue3：前缀改为 vue: -->
<Child @vue:mounted="onChildMounted" @vue:beforeUnmount="onChildUnmount" />

<!-- 3) 推荐：子组件在钩子里显式 emit，语义清晰、可控 -->
<!-- Child.vue -->
<script setup>
import { onMounted } from 'vue'
const emit = defineEmits(['ready'])
onMounted(() => emit('ready', { el: someRef.value }))
</script>
<!-- Parent.vue -->
<Child @ready="handleReady" />

<!-- 4) ref + 父组件自身的 onMounted -->
<Child ref="childRef" />
<script setup>
import { ref, onMounted } from 'vue'
const childRef = ref(null)
onMounted(() => { /* 父 mounted 一定晚于子 mounted，此时 ref 已就绪 */ })
</script>
```

### 原理
Vue2 的 `callHook(vm, hook)` 在调用完用户钩子后，会额外执行 `vm.$emit('hook:' + hook)`；因为 `_events` 里已经注册了父组件模板编译出的 `onHookMounted` 回调，所以父能收到。Vue3 中 `callHook` 通过 `emit('vue:' + hook)` 派发，前缀从 `hook:` 改为 `vue:`（避免与用户自定义 `hook:` 前缀事件冲突），且只在组件 VNode 上生效。

### 注意点
- 只能监听**组件**上的钩子，写在原生元素上无效。
- 回调执行时机在子组件该钩子**之后**；且子组件若被 `keep-alive` 缓存，`vue:mounted` 只在首次触发，后续切回走 `activated`。
- 父组件 `mounted` **晚于**所有子组件 `mounted`（Vue 用 mounted 队列按子→父顺序 flush），所以「父想知道子何时挂载好」多数场景不需要额外监听。
- `@vue:mounted` 属于内部机制，跨版本升级要留意；**显式 emit 是更稳定、可读性更好的接口设计**。

---

## 9. vue 组件里写的原生 `addEventListeners` 监听事件，要手动去销毁吗？为..（原题截断，应为「为什么」）

### 一句话结论
**绑在 `window` / `document` / 全局对象上必须手动解绑；绑在组件自身 DOM 上通常会被一起回收，但只要回调被外部引用就会泄漏**。工程上一律主动清理最稳妥。

### 分情况判断

| 绑定目标 | 是否必须手动移除 | 原因 |
| --- | --- | --- |
| `window` / `document` / `body` / `localStorage` 事件 / 全局 EventBus / WebSocket | **必须** | 目标对象生命周期长于组件，回调闭包持有组件实例 → 组件卸载后仍执行（报「访问已卸载 DOM」）+ 内存泄漏 |
| 组件模板内的 DOM 元素 | 建议，但多数情况可省 | 元素随组件卸载脱离文档，若没有其他引用，现代 GC 会连节点带 listener 一起回收 |
| 上述 DOM + 回调被外部持有（挂在全局 store、被定时器/闭包引用、绑到了别的长期对象） | **必须** | 引用链没断，节点和组件实例都回收不掉 |
| 第三方库（地图/图表/播放器）内部绑定 | 必须调用库的 `destroy()/dispose()` | 库自己持有的 window 监听、RAF、worker 不会随 DOM 移除而停 |

### 正确写法

```js
// Vue2
export default {
  mounted() {
    this._onResize = () => { /* ... */ }   // 保存同一个函数引用
    window.addEventListener('resize', this._onResize)
  },
  beforeDestroy() {
    window.removeEventListener('resize', this._onResize)
  }
}
```

```ts
// Vue3：方案 A —— 手动
import { onMounted, onBeforeUnmount } from 'vue'
let onResize: (e: UIEvent) => void
onMounted(() => {
  onResize = () => { /* ... */ }
  window.addEventListener('resize', onResize)
})
onBeforeUnmount(() => window.removeEventListener('resize', onResize))

// 方案 B —— AbortController（一次 abort 清理多个监听，最优雅）
const ac = new AbortController()
onMounted(() => {
  window.addEventListener('resize', onResize, { signal: ac.signal })
  window.addEventListener('scroll', onScroll, { signal: ac.signal })
})
onBeforeUnmount(() => ac.abort())

// 方案 C —— VueUse（自动在 effectScope 销毁时移除）
import { useEventListener } from '@vueuse/core'
useEventListener(window, 'resize', onResize)
```

### 高频踩坑
- **移除时必须传同一个函数引用**：匿名函数、`fn.bind(this)`、`() => fn()` 都会生成新引用，`removeEventListener` 静默失效。
- 第三参数 `capture` 必须一致：`addEventListener(type, fn, true)` 要用 `removeEventListener(type, fn, true)` 才能移除。
- `{ once: true }` 的监听执行一次后自动移除，不用管。
- 优先写模板 `@click`：Vue 在 patch/unmount 时自动解绑，无需手工管理。
- 定时器 `setInterval`、`requestAnimationFrame`、WebSocket、`ResizeObserver` / `MutationObserver`、订阅的 `store.$subscribe` 属于同类问题，**都要在卸载钩子里成对清理**。

---

## 10. 说说 Vue3 中的响应式设计原理

### 一句话结论
**Proxy 拦截读写 + `effect` 作为活跃订阅者 + `track/trigger` 依赖收集 + `WeakMap<target, Map<key, Dep>>` 依赖映射**，四件套构成 Vue3 响应式；调度器把多次变更合并成一次微任务更新。

### 核心数据结构

```
targetMap: WeakMap< target, Map< key, Dep > >
                                   Dep = Set<ReactiveEffect>  (Vue3.5 起改为双向链表 Link)
```
`WeakMap` 的键是弱引用，target 被回收时整条依赖关系自动消失，不会内存泄漏。

### 三大对象的关系

```ts
// 1) reactive：Proxy 代理
function reactive(target) {
  return new Proxy(target, {
    get(target, key, receiver) {
      track(target, key)                          // 收集 activeEffect
      const res = Reflect.get(target, key, receiver)
      if (isObject(res)) return reactive(res)     // 懒递归：读到才代理（Vue2 是初始化全量递归）
      return res
    },
    set(target, key, value, receiver) {
      const old = target[key]
      const hadKey = hasOwn(target, key)
      const ok = Reflect.set(target, key, value, receiver)
      if (hasChanged(value, old)) {
        trigger(target, key, hadKey ? 'SET' : 'ADD')  // ADD/DELETE 额外触发 ITERATE_KEY
      }
      return ok
    },
    deleteProperty(target, key) {
      const hadKey = hasOwn(target, key)
      const ok = Reflect.deleteProperty(target, key)
      if (ok && hadKey) trigger(target, key, 'DELETE')
      return ok
    },
    has(target, key) { track(target, key); return Reflect.has(target, key) },
    ownKeys(target) { track(target, ITERATE_KEY); return Reflect.ownKeys(target) }
  })
}

// 2) effect：执行前压栈，让期间的所有 get 都能找到订阅者
class ReactiveEffect {
  run() {
    const prev = activeEffect
    activeEffect = this
    try { return this.fn() } finally { activeEffect = prev }
  }
}
function track(target, key) {
  if (!activeEffect) return
  let depsMap = targetMap.get(target); if (!depsMap) targetMap.set(target, (depsMap = new Map()))
  let dep = depsMap.get(key);        if (!dep)     depsMap.set(key, (dep = new Set()))
  dep.add(activeEffect)              // 双向：effect.deps 也存 dep，便于清理
}
function trigger(target, key, type) {
  const dep = targetMap.get(target)?.get(key)
  ;[...(dep ?? [])].forEach(effect => effect.scheduler ? effect.scheduler() : effect.run())
}

// 3) ref：原始值的包装（Proxy 不能代理基本类型）
class RefImpl {
  private _value
  get value() { trackRefValue(this); return this._value }
  set value(v) { if (hasChanged(v, this._value)) { this._value = toReactive(v); triggerRefValue(this) } }
}
```

`computed` 见第 5 题：它是「既订阅又被订阅」的特殊 ref。

### 关键设计点（面试逐条说）

1. **懒递归深层响应式**：`get` 时才对取出的对象再 `reactive()`，初始化不再全量遍历，大对象启动更快；同时用 `reactiveMap` 缓存，保证同一原对象只生成一个 proxy，`toRaw()` 能拿回原对象。
2. **完整拦截能力**：`set/deleteProperty/has/ownKeys/getOwnPropertyDescriptor` 等 13 种 trap，天然支持新增/删除属性、数组下标与 `length`、`for...in`、`Object.keys`；`Map/Set/WeakMap/WeakSet` 有独立的 `collectionHandlers`，把 `get/set/has/add/delete/forEach/iterate` 包装成可追踪 `ITERATE_KEY` 的方法。
3. **trigger 的类型区分**：`ADD`/`DELETE` 会额外触发 `ITERATE_KEY`（对象迭代）与数组 `length` 的依赖；数组方法（如 `push`）会因多次 set 重复触发，内部用 `pauseTracking` / `ARRAY_ITERATE_KEY` 特判压制。
4. **调度与批处理**：组件渲染 effect 的 `scheduler = () => queueJob(job)`，`queueJob` 用 Set 去重 + 按组件 id 排序，flush 挂在 `Promise.resolve().then()` 上——这就是 `nextTick` 的实现基础。
5. **API 家族**：`readonly` / `shallowReactive` / `shallowRef` / `toRaw` / `markRaw` / `toRef` / `toRefs` / `customRef` / `triggerRef` / `effectScope`。`effectScope` 可批量 stop 一组 effect，是 composable 自动清理的基础。
6. **版本演进**：Vue 3.4 用「版本号 + 位标记」替代「每次执行前清空全部 dep」，减少 Set 增删，并让 computed 在值未变时不再惊动下游；Vue 3.5 用**版本计数 + 双向链表 Link** 重构依赖存储，进一步降低内存与清理开销。

### 与 Vue2 对比

| | Vue2 `Object.defineProperty` | Vue3 `Proxy` |
| --- | --- | --- |
| 拦截粒度 | 逐属性，必须提前存在 | 整个对象，任意 key |
| 深层处理 | 初始化时**全量递归** | 读取时**懒递归** |
| 新增/删除属性 | 检测不到，需 `$set` / `$delete` | 天然支持 |
| 数组 | 不拦截索引与 length，重写 7 个变异方法 | Proxy 直接拦截，还需处理重复触发 |
| Map / Set | 不支持 | 支持 |
| 兼容性 | 支持 IE9+ | 要求 ES6，放弃 IE11（Proxy 无法 polyfill） |
| 身份 | 原对象不变 | `reactive(obj) !== obj`，需用 `toRaw` 取回 |
| 性能 | 大对象初始化慢 | 启动快，运行时多一层代理转发 |

### 加分点
- 能说出「Proxy + Reflect」为什么配对：`Reflect.set(target, key, v, receiver)` 让 `receiver` 正确指向 proxy，避免带 setter/继承场景 `this` 指向错误导致漏触发。
- 提到 `effect` 的清理问题：分支切换后（如 `v-if` 从 A 切到 B）旧依赖必须移除，否则「不该更新的组件被更新」。
- 提到 `queueJob` 的 id 排序保证父组件先于子组件更新，避免子组件拿到旧 props 重复渲染。

---

## 11. Vue 中，`created` 和 `mounted` 两个钩子之间调用时间差值受什么影响？

### 一句话结论
这段时间花在「**编译模板 → 生成 VNode → patch 创建真实 DOM → 递归挂载子组件 → 插入容器**」上，因此主要受**模板编译方式、组件树规模、子组件同步逻辑、DOM/重排成本**四类因素影响。

### 中间到底发生了什么

```
created
  ├─ 模板编译（仅运行时完整版 + 字符串 template）：parse → AST → optimize → generate → new Function(render)
  ├─ 定义 updateComponent = () => vm._update(vm._render())
  ├─ 创建渲染 Watcher / componentUpdateEffect，首次立即执行（此时完成依赖收集）
  ├─ beforeMount
  ├─ _render()：执行 render 生成 VNode 树
  ├─ _update() → patch(null, vnode, el)：createElm 递归创建真实 DOM
  │     └─ 遇到子组件 VNode → 创建子组件实例 → 走完整套初始化 → 子 mounted 先执行
  ├─ 指令钩子、ref 注册、Transition 进场
  └─ 插入容器 → mounted（父）
```

### 影响因素清单

1. **模板编译**：用 SFC + 构建期编译（`@vue/compiler-sfc`）时这一步为 0；用运行时完整版 + 字符串 `template` 时，模板越复杂编译越慢。
2. **组件树规模与深度**：子组件 `mounted` **先于**父组件，所以子组件数量、嵌套深度、`v-for` 渲染项数直接线性拉长间隔。
3. **子组件里的同步操作**：子 `created` / `mounted` 中的大循环、同步计算、同步 XHR、大数据 `JSON.parse`，都会阻塞主线程；`v-if` 分支、异步组件/Suspense 会改变时序（异步组件可能让父 `mounted` 提前或延后）。
4. **DOM 与布局成本**：节点创建、插入文档、样式计算；若钩子内同步读 `offsetHeight` / `getBoundingClientRect` / `scrollTop` 会触发**强制同步重排（layout thrashing）**，代价很高。
5. **资源加载**：图片/字体通常不阻塞 `mounted`（不等 `load`），但同步脚本、阻塞 CSS、字体回退计算会影响。
6. **更新调度**：在 `created` 里连续修改数据，更新被合并到微任务队列，可能整体推迟到 `mounted` 之后才提交。
7. **特殊机制**：`keep-alive`（首次挂载走完整流程，后续走 `activated`）、`Teleport`、`Suspense`、自定义指令的 `mounted`、Transition 钩子。

### 实践结论
**不要依赖这个时间差写业务逻辑**。需要 DOM 就放 `mounted` + `nextTick`；需要尽快发请求就放 `created`/`setup`（见第 12 题）。若发现这个间隔异常长，用 Performance 面板看长任务、用 `v-if` / 虚拟列表减子树规模、把同步计算挪到 Web Worker。

---

## 12. vue 中，推荐在哪个生命周期发起请求？

### 一句话结论
**取决于「是否依赖 DOM」和「是否 SSR」**：不依赖 DOM 的数据越早越好（Vue2 `created`、Vue3 直接在 `<script setup>` 顶层 / `setup()` 中，或 `onMounted` 保持语义统一）；依赖 DOM 的必须 `mounted` + `nextTick`。

### 分场景

| 场景 | 推荐位置 | 理由 |
| --- | --- | --- |
| 普通列表/详情数据 | Vue2 `created`；Vue3 `setup` 顶层 / `onMounted` | `created` 比 `mounted` 早一轮渲染，能更早返回数据、缩短白屏；Vue3 中两者差异很小 |
| 需要 DOM 尺寸或初始化第三方库（echarts、地图、播放器、富文本） | `mounted` + `nextTick` | 此时真实 DOM 已插入文档，能拿到宽高 |
| SSR | `serverPrefetch` / Nuxt `asyncData` / `useAsyncData` / Suspense | `mounted` 在服务端**不执行**；`created` 会在两端都跑，需配合 hydration payload 避免客户端重复请求 |
| `keep-alive` 缓存页 | 首次 `mounted`，后续 `onActivated` | 缓存后不会再触发 `mounted`，但切回来常需刷新数据 |
| 依赖路由参数、会随参数变化 | `watch(() => route.params.id, fetch, { immediate: true })` 或 `watchEffect` | 比在生命周期里手写更可靠，参数变化自动重取 |
| `<script setup>` 顶层 `await` | 配合 `<Suspense>` | 让框架统一接管 loading 与错误态 |

### 必须答出的工程细节（区分初级/高级）

```ts
// 竞态：参数快速切换时，旧请求可能后返回并覆盖新数据
watch(id, async (newId, _old, onCleanup) => {
  const ac = new AbortController()
  onCleanup(() => ac.abort())            // 或 axios 的 signal
  const data = await fetchList(newId, { signal: ac.signal })
  list.value = data
}, { immediate: true })
```
- **取消过期请求**：`AbortController` / `onCleanup` / axios `CancelToken`，避免竞态覆盖与「组件已卸载仍 setState」。
- **统一 loading / error**：放在请求层或 composable（`useRequest`），不要每个组件重复写三态。
- **请求瀑布**：父组件请求完才渲染子组件、子组件再请求 → 串行变慢；尽量在路由层并行预取或用 Suspense。
- **不要在 `beforeCreate`**：`data` / `props` 尚未初始化，请求结果没地方存。
- **不要在 created 里同步等待 DOM**：此时 `$el` 还是 `undefined`。

### 加分点
明确说「没有唯一正确答案」并讲清取舍：`created` 早一点但拿不到 DOM、SSR 会重复；`mounted` 语义最稳但晚一帧；现代 Vue3 更推荐**数据获取与生命周期解耦**（composable + watch/Suspense），由数据驱动而不是钩子驱动。

---

## 13. 为什么 React 需要 Fiber 架构，而 Vue 却不需要？（原题 `fber` 为笔误）

### 一句话结论
React 更新时会**从根递归重跑整棵组件树**，长任务不可中断所以需要 Fiber 拆片；Vue 靠响应式精确订阅 + 编译期优化，单次更新范围本就很小，不需要可中断渲染。

### 对比拆解

**React 的问题**：
`setState` → 从根组件开始重新执行 render 函数生成新的 element 树 → reconciliation。这是**不可中断的递归调用栈**，即使只有深层某个节点变化，父链上的组件函数也要重新执行。树一大，JS 长时间占用主线程，输入、动画、绘制都被卡住。

**Fiber 的解法**：
- 把递归改成**链表结构的循环遍历**（每个 fiber 节点有 `child / sibling / return`），保存 `workInProgress` 指针；
- 每个工作单元后调用 `shouldYield()` 检查本帧剩余时间，超时就让出主线程，下帧继续；
- 双缓冲（`current` / `workInProgress` 两棵树）+ **Lane 优先级模型** + `scheduler` 包 → 高优先级交互可插队打断低优先级渲染；
- 由此支撑 `useTransition`、`useDeferredValue`、`Suspense`、离屏渲染等**并发特性**。

**Vue 不需要的理由**（与第 2 题呼应，但侧重架构）：
1. `track/trigger` 精确记录「哪个 effect 依赖了哪个 key」，数据变更只让订阅它的组件失效 → **不需要从根遍历**；
2. `queueJob` 去重 + 按 id 排序 + 微任务批量 flush；
3. 编译期 `patchFlag` / `dynamicChildren` 把 diff 限定在动态节点，`shapeFlag` 位运算快速分派；
4. 保持同步不可中断，规避 tearing、副作用重复、生命周期重入、饥饿等并发一致性问题，运行时更简单、调试更容易。

### 加分点
- 强调「Fiber ≠ 只是性能优化」，它是 React 并发模型的**基础设施**；Vue 没做并发渲染，因此也拿不到 `useTransition` 这类能力（Vue 用 `v-memo`、异步组件、`Suspense` 解决部分同类问题）。
- 两端都有极限：Vue 一次渲染上万节点照样卡（用虚拟列表 / 分页 / Worker）；React 小应用也不需要 Fiber 出马。

---

## 14. SPA（单页应用）首屏加载速度慢怎么解决？

### 一句话结论
按「**先测量 → 减体积 → 优传输 → 减执行 → 改渲染 → 优感知**」六层作答，先定位瓶颈再动手，不要一上来就说懒加载。

### 分层方案

**0. 测量定位**
Lighthouse / Web Vitals（`FCP`、`LCP`、`TBT`、`TTI`、`CLS`）、Chrome Performance 长任务、`rollup-plugin-visualizer` / `vite-bundle-visualizer` 看产物构成、Network 看请求瀑布。是「包太大」「请求太多」还是「主线程算太久」，解法完全不同。

**1. 减体积**
- 路由级懒加载 `component: () => import('./views/X.vue')`，组件级 `defineAsyncComponent`；
- Tree-shaking：按需引入组件库（`unplugin-vue-components` + Resolver）、`lodash-es` 替 `lodash`、`echarts/core` 按需注册、`dayjs` 插件按需、`moment → dayjs`；
- `manualChunks` 拆出 `vue / vue-router / pinia` 等稳定 vendor 单独长缓存；
- 外置/延后大依赖（Cesium、地图 SDK、编辑器），非首屏资源改成动态 import；
- 移除未使用依赖、重复依赖、polyfill（`build.target` 提至 esnext 可省大量转译代码）。

**2. 优传输**
- CDN + HTTP/2/3 + Brotli/Gzip；
- 强缓存策略：带 contenthash 的 js/css `Cache-Control: max-age=31536000, immutable`，`index.html` 不缓存或协商缓存；
- Vite 自动生成 `modulepreload`；关键字体/首屏图 `<link rel="preload">`、`preconnect` / `dns-prefetch`；
- 路由级 prefetch（用户可能去的下一页）；
- 图片 WebP/AVIF + `srcset` + 懒加载 + 压缩；字体子集化 + `font-display: swap`。

**3. 减执行**
- 减少同步长任务（TBT），大计算挪 Web Worker 或分片；
- 第三方脚本 `async/defer`、埋点/客服/广告 SDK 延迟到 `onload` 后；
- 生产压缩（terser/esbuild）、`drop_console`、关闭 devtool 全量 sourcemap 外发。

**4. 改渲染（治本）**
- **SSR**（Nuxt / Vite SSR）或 **SSG / 预渲染**：直出 HTML，显著改善 FCP/LCP 与 SEO；内容型页面优先 SSG + CDN；
- 首屏关键 CSS 内联、非关键 CSS 异步加载；
- 接口合并 / BFF 聚合、服务端数据预取，消除「父请求 → 渲染子 → 子再请求」的瀑布；
- 骨架屏 / Loading / 渐进式渲染，避免 CLS（图片给固定宽高）。

**5. 优感知与进阶**
- Service Worker / PWA 离线缓存、边缘 SSR / 流式 SSR、`v-memo`、 Islands 架构；
- 灰度 + 性能预算（performance budget）纳入 CI，防止体积劣化。

### 加分点
能指出「懒加载不是银弹」：过度拆分会产生大量小请求、反而拖慢；要配合 prefetch 与合理的 chunk 粒度。也要区分 **FCP/LCP（渲染）** 与 **TTI/TBT（可交互）** 两类指标的不同抓手。

---

## 15. 说下 Vite 的原理

### 一句话结论
**开发期用浏览器原生 ESM 做「按需编译、不打包」+ esbuild 预构建依赖 + WebSocket HMR；生产期仍用 Rollup 打包**。

### 开发期（no-bundle）

```
浏览器请求 index.html
  → Vite dev server（Connect/Koa）注入 /@vite/client（HMR 客户端）
  → 浏览器解析 <script type="module" src="/src/main.ts">
  → 按 import 链逐个发起 HTTP 请求
  → Vite 的 transform 中间件按文件类型即时编译并返回 ESM：
        .vue  → @vue/compiler-sfc 拆成 script/template/style，template 编译成 render
        .ts/.tsx/.jsx → esbuild.transform（Go 实现，比 tsc/babel 快 10~100 倍）
        .css  → 转成 JS 模块，通过 <style> 注入（支持 HMR 单独替换）
        .svg/?url、.json、assets → 转成 URL 或模块
  → 裸模块说明符重写：import { ref } from 'vue'
        → import { ref } from '/node_modules/.vite/deps/vue.js?v=hash'
```

**依赖预构建（optimizeDeps）**是启动速度的关键：
- 启动/首次请求时扫描入口依赖，用 **esbuild** 把 CommonJS/UMD 依赖转成 ESM；
- 把内部模块极多的包（如 `lodash-es` 有 600+ 文件）**合并成单个文件**，避免浏览器发起成百上千个请求；
- 结果缓存在 `node_modules/.vite/deps`，用 `_metadata.json` 记录 hash，依赖变化才重新构建；
- 缓存了 `vue`、`pinia` 等，配合 `optimizeDeps.include/exclude` 手动调整。

**HMR**：
- 服务端基于 `chokidar` 监听文件，维护**模块依赖图**（import 关系、importer 反向表）；
- 变更时沿图向上找「HMR 边界」（`import.meta.hot.accept`）；
- 通过 WebSocket 发 `{type:'update', updates:[...]}` 或 `{type:'full-reload'}`；
- Vue 组件由 `@vitejs/plugin-vue` 提供精确 HMR：只替换组件的 render/setup，**保留组件实例状态**（比整页刷新体验好）；
- CSS 更新直接替换 `<style>` 不刷新。

### 生产期（Rollup 构建）
Vite 生产**仍然打包**（原生 ESM 在公网会产生深度请求瀑布）：Rollup 做 tree-shaking、动态 import 自动 code splitting、CSS 抽取、资源 hash、生成 `modulepreload`、多页入口 HTML 处理，`@vitejs/plugin-legacy` 可补旧浏览器。选 Rollup 而非 esbuild 是因为它插件生态成熟、tree-shaking / chunk 控制更精细（esbuild 主要承担开发期的转译与压缩）。

### 插件体系
兼容 Rollup 插件钩子（`resolveId/load/transform`），额外提供 Vite 专属钩子：`config` / `configResolved` / `configureServer` / `transformIndexHtml` / `handleHotUpdate`，`enforce: 'pre' | 'post'` 控制顺序。

### 为什么快（对比 Webpack）
| | Webpack dev | Vite dev |
| --- | --- | --- |
| 冷启动 | 必须先构建完整依赖图再启动，项目越大越慢 | 启动即服务，模块**被请求才编译** |
| HMR | 需重新构建受影响的 chunk，速度随项目规模下降 | 单模块重编译 + 精确边界更新，与项目规模基本无关 |
| 转译 | babel/ts-loader（JS 实现） | esbuild（Go，并行） |

### 局限 / 坑
- 首次打开页面 ESM 请求数量多（靠预构建缓解）；
- **dev 与 build 行为可能不一致**（某些插件只在 `apply: 'serve'` 生效）；
- CommonJS 依赖兼容、循环依赖、浏览器缓存导致的 HMR 失效；
- `optimizeDeps` 缓存失效会触发「重新预构建 + 页面重载」；
- 大 monorepo 下 `server.fs.allow` 与软链接处理。

---

## 16. Vue2.0 为什么不能检查数组的变化，该怎么解决？

### 一句话结论
**不是技术上不能，而是性能权衡后主动放弃**：Vue2 用 `Object.defineProperty` 逐属性拦截，若给数组每个下标都加 setter，数组增删导致索引漂移的维护成本不可控，且 `length` 不可配置无法拦截；于是改为**重写 7 个变异方法**来通知更新。

### 表现
- ✅ 能触发：`push / pop / shift / unshift / splice / sort / reverse`
- ❌ 不能触发：`arr[0] = val`、`arr.length = 0`

### 源码机制

```js
const methodsToPatch = ['push', 'pop', 'shift', 'unshift', 'splice', 'sort', 'reverse']
const arrayProto = Array.prototype
const arrayMethods = Object.create(arrayProto)   // 不污染全局 Array.prototype

methodsToPatch.forEach((method) => {
  def(arrayMethods, method, function mutator(...args) {
    const result = arrayProto[method].apply(this, args)   // 先执行原生行为
    const ob = this.__ob__
    let inserted
    switch (method) {
      case 'push':
      case 'unshift': inserted = args; break
      case 'splice':  inserted = args.slice(2); break
    }
    if (inserted) ob.observeArray(inserted)   // 新插入的元素也要响应式化
    ob.dep.notify()                          // 通知依赖
    return result
  })
})

// Observer 中：让数组实例原型指向被改写的方法表
if (Array.isArray(value)) {
  if ('__proto__' in {}) value.__proto__ = arrayMethods
  else methodsToPatch.forEach(m => def(value, m, arrayMethods[m]))  // 降级
  this.observeArray(value)   // 递归 observe 数组中的对象元素
}
```

**`ob.dep` 从哪来？** 数组本身没有 getter/setter，Vue2 在父级 `defineReactive` 的 getter 里做了补充：
```js
get() {
  const value = getter ? getter.call(obj) : val
  if (Dep.target) {
    dep.depend()
    if (childOb) { childOb.dep.depend(); if (Array.isArray(value)) dependArray(value) }
  }
  return value
}
```
即「谁读了这个数组」也会被登记到数组自身的 `dep` 上，这样 `splice` 时的 `ob.dep.notify()` 才能通知到渲染 Watcher；`dependArray` 则递归把数组元素内部对象的 `dep` 也关联上（所以修改 `arr[0].name` 也能触发更新）。

### 解决方案（Vue2）

```js
// 1) 官方推荐：$set / Vue.set —— 内部转为 splice
this.$set(this.arr, index, val)
// 2) 使用 7 个变异方法；改 length 用 splice
this.arr.splice(0, 1, val)
this.arr.splice(newLen)
// 3) 整体替换引用（触发父属性的 setter）
this.arr = [...this.arr.slice(0, i), val, ...this.arr.slice(i + 1)]
this.arr = this.arr.filter(...)
// 4) 强制更新（不推荐，跳过依赖分析，全量重渲染）
this.$forceUpdate()
```

### Vue3 为什么没这问题
Proxy 的 `set` trap 能拦截数值索引，`length` 的赋值也会走 `set`；`trigger` 里对数组 `ADD` 且 key 为索引的场景额外触发 `length` 依赖，并用 `pauseTracking` 抑制数组方法产生的重复通知。`arr[i] = v`、`arr.length = 0` 天然响应。

### 加分点
- 强调「性能权衡」而非「实现缺陷」：尤雨溪在 issue 中明确说明过，给大数组逐索引 defineProperty 的代价过高。
- 提 `__proto__` 兼容降级与 `observeArray(inserted)` 处理新增元素，说明读过源码。

---

## 17. 说说 Vue 页面渲染流程

### 一句话结论
**初始化 → 编译 → 建立渲染 effect → render 生成 VNode → patch 生成/更新真实 DOM → 触发生命周期钩子**；更新阶段由响应式触发，经调度器批量 flush 后重跑 render + diff。

### 首次挂载

```
createApp(App).mount('#app')          (Vue3) / new Vue({...}).$mount()   (Vue2)
  │
  ├─ createApp：创建应用实例（Vue3 隔离全局配置，不再污染全局 Vue）
  ├─ 组件实例初始化 createComponentInstance → setupComponent：
  │     initProps → initSlots → initState(props → methods → data → computed → watch)
  │     → provide/inject → 执行 setup()
  ├─ beforeCreate  →  created                  (Vue2)
  │     Vue3 中 setup() 即替代这两个钩子
  ├─ 编译模板：
  │     构建期：@vue/compiler-sfc 把 SFC 编成 render（运行时零编译）
  │     Vue3 编译器额外产出：静态提升、patchFlag、block/dynamicChildren、事件缓存
  │     Vue2 运行时完整版：parse(AST) → optimize(标记静态节点/静态根) → generate(render 字符串)
  ├─ setupRenderEffect：定义 componentUpdateEffect = () => {
  │      const next = renderComponentRoot(instance)   // 执行 render → VNode 树
  │      patch(prev, next, container)                 // diff / 挂载
  │      prev = next
  │    }
  │    首次立即 run()，期间完成响应式依赖收集
  ├─ beforeMount
  ├─ _render / renderComponentRoot：h() 生成 VNode（元素 / 组件 / Fragment / Text / Comment）
  ├─ _update / patch(null, vnode)：
  │     processElement → hostCreateElement → 设置 props/class/style/事件 → 递归挂 children → hostInsert
  │     processComponent → 递归创建子组件实例（回到「组件实例初始化」）
  │     指令钩子、ref 注册、Transition 进场
  ├─ 插入容器（hostInsert）
  └─ mounted：按「子 → 父」顺序 flush（Vue3 用 queuePostRenderEffect 保证）
```

### 更新阶段

```
数据变更
  → Proxy set / defineProperty setter
  → triggerEffects / dep.notify()
  → 渲染 effect 的 scheduler = queueJob(job)
  → queueJob：Set 去重 + 按组件 id 升序（父先于子）
  → Promise.resolve().then(flushJobs)   ← nextTick 的实现基础
  → beforeUpdate
  → 重新执行 render 生成新 VNode 树
  → patch(oldVNode, newVNode)：同层 diff、key 复用、patchFlag 快路径、LIS 最小移动
  → 只 patch 变化的 DOM（patchProps / patchChildren）
  → updated（父晚于子），post-flush 队列（watch post、ref、指令 updated）
```

### 卸载阶段
`beforeUnmount` → 停止 effect / effectScope → 递归卸载子组件 → 移除 DOM、解绑事件、清理指令与监听器 → `unmounted`。（`keep-alive` 不走销毁，改走 `deactivate` + DOM 搬移到隐藏容器。）

### 加分点
- 说清「**子组件的 mounted 早于父组件、父组件的 updated 晚于子组件**」及其原因（挂载队列 / 更新队列的顺序保证）。
- 说清「首次挂载时渲染 effect 会**立即执行一次**，目的之一是收集依赖」，把响应式与渲染串起来。
- 提 SSR 的 `hydrate`：不走 `createElement`，而是复用服务端已有的 DOM 并绑定事件。

---

## 18. vue 中 `computed` 和 `watch` 区别

### 一句话结论
`computed` 是**派生出一个带缓存的值（多对一，用于渲染）**；`watch` 是**在某个源变化时执行副作用（一对多，用于动作）**。

### 对比表

| 维度 | `computed` | `watch` |
| --- | --- | --- |
| 本质 | 有 `dirty` 缓存的懒 effect，必须 `return` 一个值 | 观察数据源，执行回调，无需返回值 |
| 缓存 | ✅ 依赖不变则复用上次结果，多处读只算一次 | ❌ 每次变化都执行 |
| 依赖收集 | 自动（getter 里读到谁就依赖谁），多对一 | 显式声明源（ref / getter / 数组），一对多 |
| 首次执行 | 读取 `.value` 时才算（lazy） | 默认不执行，`immediate: true` 才执行 |
| 异步 | ❌ 不支持（不能 `await`，返回值会变成 Promise） | ✅ 支持，且有 `onCleanup` 处理竞态 |
| 配置项 | 无（`computed({get,set})` 可提供 setter） | `deep` / `immediate` / `flush: 'pre'｜'post'｜'sync'` |
| 典型场景 | 拼接全名、过滤列表、总价、格式化、props 派生 | 变化后发请求、写 localStorage、路由跳转、操作 DOM、埋点 |
| 副作用 | 禁止（缓存 + 渲染期执行，易引发循环更新） | 就是用来做副作用的 |

### 代码示例

```ts
const firstName = ref('Ada')
const lastName = ref('Lovelace')

// computed：一个值，自动收集两个依赖，带缓存
const fullName = computed(() => `${firstName.value} ${lastName.value}`)

// watch：一个动作，支持异步与竞态取消
watch(fullName, async (newVal, _old, onCleanup) => {
  const ac = new AbortController()
  onCleanup(() => ac.abort())
  await logChange(newVal, ac.signal)
}, { immediate: true })

// watchEffect：自动收集依赖，立即执行一次，适合「依赖多且不在乎具体是谁」
watchEffect(() => { document.title = fullName.value })
```

### 常见坑
- **监听 `reactive` 对象**：默认已开启深度侦听（因为 getter 返回的是代理对象），但 `newVal === oldVal`（同一引用）；想拿到旧值需 `() => ({...state})`。
- **监听 `ref` 包裹的对象**：`watch(objRef, cb)` 只监听引用替换，深层属性变化需要 `{ deep: true }` 或 `watch(() => objRef.value.x, cb)`。
- 在 `computed` 里发请求 / 修改其他状态 → 缓存导致不执行、或触发无限更新。
- `watch` 的 `flush: 'post'` 用于「需要等 DOM 更新完再操作」；默认 `'pre'` 在组件更新前触发。

### 加分点
两者底层**都是 `ReactiveEffect`**，区别只在 `scheduler` 与是否 lazily 求值；`computed` 的 scheduler 只标脏并通知下游，`watch` 的 scheduler 直接执行用户回调。

---

## 19. vuex 中的辅助函数怎么使用？

### 一句话结论
四个 helper 都是「**返回一个 `{ key: function }` 映射对象，展开到 `computed` / `methods` 里**」，`mapState/mapGetters` 进 `computed`，`mapMutations/mapActions` 进 `methods`。

### 基本用法

```js
import {
  mapState, mapGetters, mapMutations, mapActions, createNamespacedHelpers
} from 'vuex'

export default {
  computed: {
    // 数组写法：同名映射
    ...mapState(['count', 'user']),
    ...mapGetters(['doubleCount']),
    // 对象写法：改名 / 需要 this 时用普通 function（不能箭头函数）
    ...mapState({
      list: (state) => state.cart.list,
      totalWithLocal(state) { return state.count + this.localCount }
    })
  },
  methods: {
    ...mapMutations(['increment']),               // this.increment(payload) → commit
    ...mapMutations({ add: 'increment' }),        // 改名
    ...mapActions(['fetchUser']),                 // this.fetchUser(payload) → dispatch（返回 Promise）
    ...mapActions({ load: 'fetchUser' })
  }
}
```

### 命名空间模块

```js
// 方式 A：每个 helper 传 namespace 前缀
...mapState('cart', ['list'])
...mapActions('cart', ['addItem'])

// 方式 B：生成带前缀的 helper，避免重复写 'cart'
const { mapState, mapActions } = createNamespacedHelpers('cart')
export default {
  computed: { ...mapState(['list']) },
  methods:  { ...mapActions(['addItem']) }
}

// store 定义
const cart = { namespaced: true, state: () => ({ list: [] }), mutations: {...}, actions: {...} }
```

### 实现原理
- `normalizeMap(map)` 把数组 `['a']` 和对象 `{x:'a'}` 统一成 `[{key, val}]`；
- `mapState` 生成 `function mappedState() { return typeof val === 'function' ? val.call(this, state, getters) : state[val] }`，靠 `this.$store` 取值 → 所以展开到 `computed`；
- `mapMutations` 生成 `function (...args) { return this.$store.commit(namespace + val, ...args) }`，`mapActions` 换成 `dispatch`；
- `normalizeNamespace` 解析 `'ns/...'` 前缀并把 `module` 的 `context`（`state/getters/commit/dispatch` 已绑定命名空间）传给函数形式。

### Composition API / `setup` 中
helper 依赖 `this`，**setup 里不能用**。Vuex 4 提供 `useStore()`：
```ts
const store = useStore()
const count = computed(() => store.state.count)
const inc = () => store.commit('increment')
await store.dispatch('fetchUser')
```
也可自己封装 `useState(['a','b'])` helper。

### 加分点
- 现在官方推荐 **Pinia**：`storeToRefs(store)` 保留响应性解构、`store.$patch` 批量改、`store.$subscribe` 订阅、无 `mutation`、无嵌套 namespace（多个平级 store）、TS 推导天然完整；Vuex 已进入维护模式。
- 说清「`mapState` 里需要访问组件局部数据时必须用普通 `function` 而非箭头函数」是常见追问点。

---

## 20. 如果使用 Vue3.0 实现一个 Modal，你会怎么进行设计？

### 一句话结论
按「**声明式组件 + 命令式 API 双形态**」设计，核心是 `Teleport` 到 body、Transition、`v-model:visible`、全局层级/滚动锁、焦点与无障碍、以及卸载清理。

### 一、组件接口设计

```vue
<!-- Modal.vue -->
<template>
  <Teleport :to="appendTo">
    <Transition name="modal" @after-leave="onAfterLeave">
      <div v-if="internalVisible" class="modal-root" :style="{ zIndex }">
        <div class="modal-mask" @click="onMaskClick" />
        <div
          class="modal-panel"
          role="dialog" aria-modal="true"
          :aria-labelledby="titleId"
          ref="panelRef" tabindex="-1"
        >
          <header><slot name="title"><h3 :id="titleId">{{ title }}</h3></slot></header>
          <button v-if="closable" aria-label="close" @click="close('close')">×</button>
          <main><slot /></main>
          <footer>
            <slot name="footer">
              <button @click="close('cancel')">取消</button>
              <button @click="ok">确定</button>
            </slot>
          </footer>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>
```

**Props**：`visible`、`title`、`width`、`appendTo`（默认 `body`）、`closable`、`maskClosable`、`escClosable`、`destroyOnClose`、`lockScroll`、`zIndex`、`closeOnEsc`、`beforeClose`（可返回 `false`/Promise 拦截关闭）。
**Emits**：`update:visible`、`ok`、`cancel`、`close`、`after-close`、`open`。
**Slots**：`default`、`title`、`footer`（函数式 footer 也可通过 prop 传 VNode）。

### 二、必须处理的六个技术点

1. **Teleport 到 body**：避免父级 `overflow:hidden`、`transform`、`filter`、层叠上下文导致遮罩被裁剪或 z-index 失效；SSR 下需延后到 `onMounted` 挂载。
2. **过渡与卸载时机**：`v-if` + `<Transition>`，`@after-leave` 后再 emit `after-close`；`destroyOnClose` 控制内容是否销毁（表单场景要销毁以重置状态）。
3. **v-model:visible 双向**：内部 `watch(() => props.visible)` 同步到 `internalVisible`；关闭时先播动画再 `emit('update:visible', false)`；`beforeClose` 支持异步校验（表单未保存拦截）。
4. **全局层级与滚动锁**：
   - `useZIndex()` 维护全局自增计数器，多个弹窗按打开顺序递增；
   - `useScrollLock()` 用**引用计数**（多个 modal 不能互解锁），锁 `body.overflow` 并补偿滚动条宽度 `padding-right`，避免页面跳动；
   - 弹窗栈 `modalStack`，Esc 只关栈顶。
5. **可访问性（a11y）**：`role="dialog"` + `aria-modal` + `aria-labelledby`、**焦点陷阱**（Tab/Shift+Tab 在面板内循环）、打开时聚焦面板、关闭后把焦点还回触发元素；`aria-hidden` 处理背景。
6. **命令式 API**（`Modal.confirm()` / `useModal()`）：
```ts
function showModal(options: ModalOptions): Promise<boolean> {
  const container = document.createElement('div')
  document.body.appendChild(container)
  let resolve!: (v: boolean) => void
  const promise = new Promise<boolean>((r) => (resolve = r))

  const vnode = h(ModalComponent, {
    ...options, visible: true,
    onOk: () => { resolve(true); close() },
    onCancel: () => { resolve(false); close() }
  })
  // 继承当前 app 的全局组件 / provide / config
  vnode.appContext = app._context      // 或 Vue3.3+ app.runWithContext(() => ...)
  render(vnode, container)

  function close() {
    render(null, container)            // 卸载 vnode，触发 onBeforeUnmount 清理
    container.remove()
  }
  return promise
}
```
> 注意：必须显式设置 `vnode.appContext`，否则命令式创建的组件**用不到 `app.use()` 注册的全局组件 / inject**。

### 三、进阶
- 内容支持字符串 / VNode / 组件（`h(Comp, { onSubmit })`），可用 `defineAsyncComponent` 懒加载弹窗内大组件；
- 支持拖拽、缩放、全屏；`Modal.confirm / info / success / warning / error` 预设样式；
- 单例与多例策略、与路由联动（离开页面自动关闭）、与 `Suspense` / 表单校验配合；
- 用 `effectScope` 统一停掉弹窗内的 effect，防止内存泄漏。

### 面试加分点
主动指出「命令式弹窗最容易漏的两件事」：**`appContext` 继承** 与 **卸载时 `render(null, container)` + 移除 DOM**，否则会内存泄漏且用不了全局配置。

---

## 21. Vue 3.0 中 Tree-shaking 特性是什么，并举例进行说明？

### 一句话结论
Vue3 把全局 API 拆成 **ESM 具名导出**并标注 `/*#__PURE__*/`，打包器可在编译期分析依赖图，**只把被 import 的代码打进产物**；Vue2 的单一 `Vue` 大对象无法裁剪。

### 举例

```js
// Vue2：import Vue from 'vue' —— 整个 Vue 构造器（含所有内置组件、指令、API）全进包
// Vue3：只用三个 API
import { createApp, ref, computed } from 'vue'
```
产物中不会包含：`nextTick`、`watch`、`h`、`defineComponent`、`toRaw`、`effectScope`、`<Transition>` / `<KeepAlive>` 的运行时、`v-show` / `v-model` 的指令实现等未使用导出。

再举三个更细的例子：
1. **模板编译产物按需导入 helper**：Vue3 编译器从 `'vue'` 具名导入 `createElementVNode / openBlock / createElementBlock / toDisplayString / createCommentVNode`。模板里没有 `<Transition>`，就不会引入 `Transition` 相关运行时；没有 `v-if` 就不引入 `createCommentVNode`。
2. **功能模块按需注册**：`app.use(router)` 才引入 Vue Router；`createSSRApp` 不引入 `server-renderer`；自定义渲染器用 `@vue/runtime-core`，不含 DOM 相关代码。
3. **组件库按需引入**：`unplugin-vue-components` + `AntDesignVueResolver` 只把实际用到的组件及其样式打进包，而不是整个 antd。

### 生效前提（面试常追问）
- 模块必须是 **ESM**（静态 `import/export`，可被静态分析）；CommonJS 动态 `require` 摇不掉；
- 包 `package.json` 声明 `"sideEffects": false`（或精确列出有副作用的文件，如 polyfill、全局 CSS）；
- 模块顶层**不能有副作用**（如直接改全局对象、注册全局组件）；
- 对「调用表达式」加 `/*#__PURE__*/` 注解，告诉 terser/Rollup「这个调用无副作用，未使用可删除」，例如 `export const App = /*#__PURE__*/ defineComponent({...})`；
- 生产构建开启压缩（terser/esbuild）与 `NODE_ENV=production`（剥离 `__DEV__` 分支的警告代码）；
- 避免 `import * as Vue from 'vue'` 后动态取属性、避免顶层 `app.config.globalProperties.xxx = ...` 这种副作用代码。

### 效果与边界
- Vue3 核心运行时最小约 **10~13 KB gzip**（Vue2 全量约 20 KB+ 且不可裁剪）；
- `<script setup>` 编译产物更紧凑，更容易摇除；
- **摇不掉**：全局注册的组件/指令、`app.config.globalProperties` 挂载物、`import * as` 全量导入、动态 `import()` 内的模块本身、字符串动态取属性、CSS（属于副作用资源）。
- `/*#__PURE__*/` 只保证「调用本身可删」，参数表达式里的副作用依然存在。

---

## 22. Vue3.0 所采用的 Composition API 与 Vue2.x 使用的 Options API 有什么区别..（原题截断，应为「有什么区别」）

### 一句话结论
Options API 按**选项类型**组织代码并依赖 `this` 隐式合并；Composition API 按**功能**组织代码，用普通函数与显式变量，解决大组件维护与逻辑复用两个核心问题。

### 对比表

| 维度 | Options API | Composition API |
| --- | --- | --- |
| 组织单位 | `data / methods / computed / watch / 生命周期` 选项 | 一个功能一段连续代码，抽成 `useXxx()` |
| 代码分布 | 同一功能散落多处，大组件反复上下跳 | 相关代码聚合，可直接折叠/抽文件 |
| `this` | 强依赖，运行时合并出实例 | 无 `this`，变量直接引用 |
| 响应式写法 | `data()` 返回的对象自动代理 | 需 `ref` / `reactive`，模板自动解包，JS 中要 `.value` |
| 逻辑复用 | mixins（命名冲突、来源隐晦、隐式依赖、组合困难）、作用域插槽 | composable 函数（显式参数与返回、可嵌套组合、零冲突） |
| TS 支持 | 需 `defineComponent` / `Vue.extend` 辅助，mixin 后易退化 `any` | 天然类型推导，泛型友好 |
| 生命周期 | `created / mounted / ...` | `onMounted / onUnmounted / ...`；无 `beforeCreate`/`created`（`setup` 即该时机） |
| 性能 / 体积 | 运行时需合并选项、建立 `this` 代理 | `<script setup>` 编译产物更紧凑，闭包内联，体积更小 |
| 学习成本 | 低、结构固定、约束强 | 需理解响应式、解构失响应、生命周期注册时机 |
| 可用版本 | Vue2 / Vue3 | Vue3（Vue2.7 回溯支持） |

### 本质区别
**Options API 是「把描述对象交给框架，由框架隐式合并」；Composition API 是「写普通 JS 函数，显式声明依赖与返回」**。这带来三个连锁收益：可复用（函数可以传参/组合/测试）、可推导（没有运行时的 `this` 魔法）、可摇树（未用的 ref 不会进包）。

### 不是互斥
Vue3 完整保留 Options API，同一项目可混用，`setup()` 返回的属性会暴露到 `this` 上。官方建议：**小组件 / 简单页面用 Options，复杂逻辑、需跨组件复用、需要 TS 的项目用 Composition**。

### Composition API 的坑（加分）
- composable 必须在 `setup` 的**同步调用栈**内执行（`onMounted` 等依赖 `getCurrentInstance()`），放在 `await` 之后或定时器里会注册失败（Vue 3.3 `app.runWithContext` 可部分补救）；
- `reactive` 直接解构丢失响应性 → `toRefs` / `toRef`；
- 顶层 `await` 需要 `<Suspense>` 包裹，且会影响生命周期注册；
- `watch` 源必须写对（ref 不加 `.value`、reactive 属性用 getter）。

---

## 23. Vue3.0 性能提升主要是通过哪几方面体现的？

### 一句话结论
主要来自**编译期优化（最核心）> 响应式重写 > diff/运行时优化 > 体积裁剪**四条线，不是单纯「换了 Proxy」。

### 1. 编译器与运行时协同优化（贡献最大）
- **静态提升（hoistStatic）**：纯静态节点/属性被提到 render 函数外，只创建一次，后续渲染直接复用同一 VNode；连续静态节点还会被字符串化成一个 `innerHTML`。
- **patchFlag**：编译期给动态节点打位标记（`TEXT=1` / `CLASS=2` / `STYLE=4` / `PROPS=8` / `FULL_PROPS=16` / `NEED_HYDRATION` 等），运行时按标记**只比对变化的那类属性**，跳过其余。
- **Block Tree + dynamicChildren**：`openBlock()` 收集嵌套的动态子节点成扁平数组，diff 时直接遍历它，跳过整棵静态层级 —— 更新复杂度从 O(树节点数) 降到 O(动态节点数)，与组件模板大小基本解耦。
- **事件缓存（cacheHandlers）**：`@click="fn"` 内联箭头函数被缓存，避免每次渲染生成新函数导致子组件无谓更新。
- 其他：`v-once`、`v-memo`（3.2）、`v-if/v-for` 结构优化、`shapeFlag` 位运算替代类型判断。

### 2. 响应式系统重写
- Proxy 替代 `Object.defineProperty`：**懒递归**（初始化不再全量遍历大对象）、支持新增/删除/Map/Set/数组索引、`reactiveMap` 缓存代理、`WeakMap` 依赖映射；
- 3.4 引入版本号短路（computed 值未变不惊动下游）、位标记清理；3.5 用双向链表 `Link` 重构依赖存储，降低内存与清理成本。

### 3. 运行时 / diff
- 子节点 diff 用**最长递增子序列（LIS）**替代 Vue2 双端指针，多数乱序场景 DOM 移动次数最少；
- 同层比较时先做前缀/后缀快速同步，减少进入复杂分支的概率；
- `queueJob` 去重 + id 排序 + 微任务批量 flush，一个 tick 多次改数据只渲染一次；
- Fragment / Teleport / Suspense 减少无意义包装节点；VNode 结构精简、`applyOptions` 改为编译期处理。

### 4. 包体积
Tree-shaking（具名导出 + `/*#__PURE__*/` + `sideEffects:false`），核心运行时约 10~13 KB gzip；`<script setup>` 产物更紧凑。

### 数据表述要谨慎
Vue 官方 benchmark 曾给出「相对 Vue2 首渲/更新约 1.3~2 倍、内存占用减半」的量级，但**具体数字强依赖场景**，面试里说「量级提升」并强调「来自编译期信息 + 更细的更新范围」比背数字更稳。

---

## 24. Vue3.0 的设计目标是什么？做了哪些优化？

### 设计目标（官方 RFC 归纳）
1. **更快**：响应式与编译期双重优化；
2. **更小**：Tree-shaking、核心运行时瘦身；
3. **更易维护**：TypeScript 重写、monorepo 分层、模块解耦、内部 API 清晰；
4. **更好的 TS 支持**：类型即文档，`defineComponent` / `<script setup>` / `defineProps` 泛型；
5. **更好的逻辑复用**：Composition API 取代 mixins；
6. **面向未来**：Fragment / Teleport / Suspense、暴露 `createRenderer` 自定义渲染器（小程序 / Canvas / Native）、放弃 IE11 拥抱现代浏览器。

### 架构优化
```
packages/
  reactivity          # 可独立使用（甚至脱离 Vue）
  runtime-core        # 平台无关：组件、VNode、scheduler、renderer 创建器
  runtime-dom         # 浏览器 DOM 操作
  compiler-core       # 平台无关编译
  compiler-dom        # DOM 相关编译（v-html、事件、指令）
  compiler-sfc        # SFC 编译
  server-renderer     # SSR
```
`runtime-core` 通过 `createRenderer({ createElement, insert, ... })` 注入平台节点操作 → 可派生出小程序渲染器、Canvas 渲染器；这是 Vue3 架构上最重要的解耦。

**编译器 ↔ 运行时协同**：编译器生成带 `patchFlag` / `dynamicChildren` 的「提示」，运行时按提示走快路径 —— 这是 Vue3 性能提升最本质的设计。

### API 与特性优化
- Composition API、`<script setup>`、`defineProps/defineEmits/defineExpose/defineOptions` 编译宏；
- `createApp()` 应用实例隔离（Vue2 全局 `Vue` 被所有测试/多实例污染）；
- Fragment 多根节点、Teleport、Suspense、`v-model` 支持多个参数与自定义修饰符、`emits` 选项；
- `v-model` 默认 prop 从 `value` → `modelValue`，`.sync` 合并进 `v-model:xxx`；
- 自定义指令生命周期与组件对齐（`created/beforeMount/mounted/beforeUpdate/updated/beforeUnmount/unmounted`）；
- 生态升级：Pinia、Vue Router 4、Vite、Volar。

### 破坏性变更（答出来很加分）
| 变更 | 说明 |
| --- | --- |
| 移除 `$on/$off/$once` | 不再内置 EventBus，用 `mitt` / Pinia |
| 移除 `$children`、过滤器 `filter` | 用 `ref`、computed/方法替代 |
| 移除 `$set/$delete` | Proxy 天然支持 |
| 移除 `keyCode` 修饰符、`v-on.native` | 用 `@keyup.enter`、非 `emits` 声明的属性会透传为原生事件 |
| 生命周期改名 | `beforeDestroy→beforeUnmount`、`destroyed→unmounted` |
| 全局 API 改实例 API | `Vue.component/directive/mixin/use` → `app.*` |
| 异步组件 | `defineAsyncComponent` |
| Transition class | `v-enter → v-enter-from`、`v-leave → v-leave-from` |
| 函数式组件 | `functional` 选项移除，用普通函数组件 |
| 不支持 IE11 | Proxy 无法 polyfill；Vue 2.7 是最后支持 IE11 的版本 |

---

## 25. 你是怎么处理 vue 项目中的错误的？

### 一句话结论
分「**捕获 → 分类处理 → 上报 → 预防**」四层，前端统一兜底、后端错误码统一映射、上报带上下文并能还原堆栈。

### 1. 捕获层（多种入口全覆盖）

```ts
// Vue3 全局错误处理（组件渲染、生命周期、事件处理器抛出的错误）
app.config.errorHandler = (err, instance, info) => {
  report(err, { component: instance?.type?.name, hook: info, url: location.href })
  message.error('页面出现异常，请刷新重试')
}

// 父组件捕获子孙错误，渲染降级 UI（错误边界）
onErrorCaptured((err, instance, info) => {
  hasError.value = true
  report(err, { info })
  return false          // 阻止继续向上传播（否则仍会到 errorHandler）
})

// 全局兜底：同步错误、资源加载失败、未处理的 Promise
window.addEventListener('error', (e) => {
  if (e.target instanceof HTMLScriptElement || e.target instanceof HTMLImageElement) {
    report(new Error('资源加载失败'), { src: (e.target as HTMLElement).getAttribute('src') })
  }
}, true)   // 资源错误不冒泡，必须 capture
window.addEventListener('unhandledrejection', (e) => report(e.reason))

// 路由懒加载 chunk 失败
router.onError((err) => { if (/Failed to fetch dynamically imported module/.test(err.message)) location.reload() })

// 请求层统一 catch（拦截器里）
try { ... } catch (e) { handleApiError(e) }
```

### 2. 分类处理
- **HTTP 层**：超时 / 网络断开 → 提示重试；401 → 清 token 跳登录（并发请求只跳一次）；403 → 无权限页；5xx → 提示 + 上报；
- **业务层**：后端 `code !== 0` → 按错误码表映射中文文案（`config.errorCodeUrl` 加载 `errorJson`），区分「需要提示用户」与「静默记录」；
- **chunk 加载失败**：提示并自动 reload 一次（带上防死循环标记）；
- **错误边界**：局部组件失败不应白屏，渲染降级 UI + 重试按钮；
- **敏感信息**：请求体、token、手机号脱敏后再上报。

### 3. 上报层
Sentry / Fundebug / 自建 `navigator.sendBeacon` 批量上报。上报字段：`message / stack / component / route / 用户与租户 / 环境 / 应用版本（git SHA）/ 面包屑（最近 N 步操作与请求）/ 设备与浏览器`。要点：
- 构建时上传 **source map** 到监控平台并从公网移除，才能还原压缩后的堆栈；
- 采样率 + 指纹去重（fingerprint），避免同一错误刷屏；
- 与版本标记关联，方便定位是哪个发布引入的。

### 4. 预防层
TypeScript + ESLint、接口返回值运行时校验（zod）、`defineProps` 校验、关键路径单测 + E2E、灰度发布与快速回滚、`EffectScope` / 卸载清理避免「已卸载组件仍 setState」。

### 加分点
- 说清 `errorHandler` **捕获不到**的东西：`window` 上的异步回调、未被 `await` 的 Promise、资源加载错误 → 必须靠 `window.onerror` / `unhandledrejection` 补；
- 区分「用户可见错误」和「静默上报」，避免每个请求失败都弹一堆 toast。

---

## 26. Vue 项目如何进行部署？是否有遇到部署服务器后刷新 404 问题？

### 部署流程
1. `npm run build` → `dist/`；子路径部署要先配 `base`（Vite `base: '/app/'`、Vue CLI `publicPath`）与 `createWebHistory('/app/')`；
2. 静态资源上 CDN / 对象存储 / Nginx；`index.html` 不缓存（或 `no-cache` 协商），带 contenthash 的 js/css 强缓存 `max-age=31536000, immutable`；
3. Nginx 配置 HTTPS、gzip/brotli、HTTP/2、`try_files`；
4. **环境配置分离**：`VITE_*` 是构建期变量（会打进产物，**绝不能放密钥**）；多环境部署推荐运行时 `public/setting.json` 或接口下发配置，做到「一次构建、多处部署」；
5. CI/CD：构建 → 冒烟 → 灰度 → 回滚；注入版本号（git SHA）便于排障；source map 单独上传不对外；
6. SSR/SSG 另需 Node 服务或边缘运行时。

### 刷新 404 的根因
使用 `history` 模式时，站内跳转由 `pushState` 只改 URL、不发请求；但**直接刷新 / 新标签打开 / 分享链接**访问 `/user/detail` 时，浏览器会向服务器请求这个路径对应的真实文件，而 SPA 只有 `index.html` 一个文件 → 静态服务器返回 404。`hash` 模式因为 `#` 后的内容不会发给服务器，天然没有这个问题。

### 解决方案

```nginx
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;

  # 1) API 与静态资源要放在 SPA fallback 之前
  location /api/ { proxy_pass http://backend; }
  location ~* \.(js|css|png|jpg|svg|woff2?)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    try_files $uri =404;                 # 静态资源 404 就真 404，别 fallback 成 HTML
  }

  # 2) 核心：找不到文件就回退到 SPA 入口，交给前端路由
  location / { try_files $uri $uri/ /index.html; }
}

# 子路径部署
location /app/ {
  try_files $uri $uri/ /app/index.html;
}
```

其他平台等价配置：
- Apache：`.htaccess` 的 `FallbackResource /index.html` 或 `mod_rewrite`；
- Caddy：`try_files {path} /index.html` + `rewrite`；
- Express：`connect-history-api-fallback` 中间件；
- Netlify `_redirects`：`/*    /index.html   200`；Vercel `rewrites`；
- OSS / COS / S3：把「错误页面」配成 `index.html` 且**返回 200**（返回 404 状态码会让浏览器正常展示但 SPA 路由仍可工作，SEO 与监控不友好）；
- GitHub Pages：把 `index.html` 复制成 `404.html` 的 hack；
- 或改用 `createWebHashHistory()` 规避（URL 带 `#`，美观与 SEO 差）。

### 高频坑
- fallback 后**所有未知路径都返回 200 的 index.html** → 真 404 也变成前端 200，必须在前端路由表末尾配 `404` 通配路由；
- 静态资源被 fallback 成 HTML → 浏览器报 `Unexpected token '<'` / MIME 类型错误，要排除资源路径；
- 子路径部署忘了同步 `base`、router base、Nginx `try_files` 三者，导致资源 404；
- `try_files` 里 `/index.html` 要用**绝对路径**。

---

## 27. Vue 项目中如何解决跨域问题？

### 一句话结论
跨域是**浏览器同源策略**限制，只能由「服务端放行」或「同源代理」解决；**开发期用 dev server 代理，生产期用 Nginx 反代或后端 CORS**。

### 开发期：Vite / Webpack 代理

```ts
// vite.config.ts
server: {
  proxy: {
    '/api': {
      target: 'http://10.1.10.186:8080',
      changeOrigin: true,                      // 改 Host 头（后端按 Host 做虚拟主机/校验时必须开）
      rewrite: (p) => p.replace(/^\/api/, ''), // 去掉前缀
      secure: false,                           // 允许自签名 https 目标
      ws: true,                                // 同时代理 WebSocket
      bypass(req) { return req.headers.accept?.includes('text/html') ? req.url : undefined },
      configure(proxy) { /* 可改 req.headers，注入测试 token 等 */ }
    }
  }
}
```
**原理**：浏览器请求的是同源的 dev server（Node 进程），由 Node 转发给后端 —— **服务端之间通信不受同源策略限制**。Webpack 用的是 `devServer.proxy`（底层 `http-proxy-middleware`），配置同理。

### 生产期：三种主流方案

| 方案 | 做法 | 适用 |
| --- | --- | --- |
| **Nginx 反向代理（最推荐）** | 前端与 API 同域不同路径：`location /api/ { proxy_pass http://backend; }` | 绝大多数前后端分离项目，前端零改动、无预检开销 |
| **后端开启 CORS** | 响应头 `Access-Control-Allow-Origin: https://your.domain`、`Allow-Methods`、`Allow-Headers`；预检 `OPTIONS` 直接返回 204 | 前端与 API 必须不同域、或多前端复用同一 API |
| **网关 / BFF** | 统一网关转发，前端只与网关同源 | 微服务架构 |

其他（了解即可）：JSONP（仅 GET、需后端配合、已淘汰）；`postMessage`（iframe 间通信，不是接口跨域）；`document.domain`（同主域，已废弃）；图片/字体跨域需在 CDN 配 CORS 头，canvas 不被污染还要 `img.crossOrigin = 'anonymous'`。

### 携带凭证的三件套
```ts
// 前端
axios.defaults.withCredentials = true     // 或 fetch: credentials: 'include'
// 后端
Access-Control-Allow-Origin: https://your.domain   // 不能是 *
Access-Control-Allow-Credentials: true
// 跨站 Cookie
Set-Cookie: ...; SameSite=None; Secure
```
还需后端对 `OPTIONS` 预检放行、加 `Vary: Origin`（避免 CDN 把某个 Origin 的响应缓存给所有源）。

### 排查清单
预检 403 / `OPTIONS` 被网关拦截、自定义请求头（`x-auth-token`）触发预检、`changeOrigin` 未开导致后端拒绝、`rewrite` 写错路径、axios `baseURL` 写了绝对地址而没走代理、生产环境误用了只在 dev 生效的 `server.proxy`（**这是最常见的"本地好好的上线就跨域"**）、CDN 缓存了带 `Access-Control-Allow-Origin` 的响应。

---

## 28. Vue 怎么实现权限管理？控制到按钮级别的权限怎么做？

### 一句话结论
分「**认证 → 路由/页面权限 → 按钮/数据权限**」三层，权限数据由后端统一下发；**前端权限只是体验，安全边界必须在后端**。

### 1. 认证层
登录拿 token，`useStorage('token')` / HttpOnly Cookie 保存；请求拦截器统一注入 `x-auth-token` / `Authorization`；401 触发 refreshToken 无感刷新（并发请求排队 + 只刷新一次），失败清 token 跳登录。支持 SSO ticket、iframe `implantToken`、分享 token 等旁路。

### 2. 路由 / 页面权限
两种模式：
```ts
// A) 静态路由表 + meta + 守卫（适合权限组合固定）
router.beforeEach((to) => {
  const user = useUser()
  if (to.meta.requiresAuth && !user.token) return '/login'
  if (to.meta.permission && !user.buttons.includes(to.meta.permission)) return '/403'
})

// B) 动态路由：后端返回菜单/权限 → 过滤后 addRoute（适合权限高度可配）
const accessRoutes = filterRoutes(asyncRoutes, user.menus)
accessRoutes.forEach(r => router.addRoute(r))
router.addRoute({ path: '/:pathMatch(.*)*', component: NotFound })  // 404 必须最后加
```
注意点：刷新后要**重新拉取权限并重新 addRoute**；`router.options.routes` 不会自动更新；用 `router.hasRoute/removeRoute` 管理；404 通配路由要最后注入，否则动态路由会被它提前拦截；`next()` 与 `return` 不要混用；权限变更后要清理已注册路由。

菜单用**同一份权限数据**生成，保证「菜单可见 ⇔ 路由可达」。

### 3. 按钮级权限

```ts
// 方案 A：自定义指令（无权限直接移除 DOM，比 v-show 更难被绕过）
app.directive('permission', {
  mounted(el, binding) {
    const { buttons } = useUser()
    const need = binding.value as string | string[]
    const ok = Array.isArray(need) ? need.some(p => buttons.includes(p)) : buttons.includes(need)
    if (!ok) el.parentNode?.removeChild(el)
  }
})
// <a-button v-permission="'device.drone.edit'">编辑</a-button>

// 方案 B：composable + v-if（更推荐，参与编译期条件渲染、可组合与/或逻辑）
const { has } = usePermission()
// v-if="has('device.drone.edit')" 或 has(['a','b'], 'every')
```
权限码统一规范为 `模块.资源.操作`（如 `device.drone.edit`、`fly.device.voiceCall`），由后端 `funcPermit` 列表下发，避免前端硬编码；可叠加部署级开关（`config.hasVoiceCall && has('fly.device.voiceCall')`）与套餐/产品级权限（`ProductEnum.KITEBEAM`）。

### 4. 数据权限
组织 / 项目维度（`oidChain`、`projectId`）作为请求参数，配合组织筛选器。**后端必须对每次请求做二次校验**——前端隐藏按钮不等于接口安全，直接调 API 仍要能被拦截。

### 加分点
- 说清指令方案的缺陷：`mounted` 只执行一次，权限动态变化后不会重新渲染 → 需要 `updated` 钩子或改用响应式的 `v-if`；
- 提「路由守卫里的逐路由白名单校验若被注释掉，只剩 token + 产品级校验」这类真实风险；
- 提测试环境如何 mock 权限、多租户下权限缓存的失效策略。

---

## 29. 大型项目中，Vue 项目怎么划分结构和划分组件比较合理呢？

### 一句话结论
**按业务域纵向切分（feature-based），而不是按技术类型横向切分**；组件分层遵循「页面 → 容器 → 展示组件 → composable」，并严格保持依赖单向。

### 推荐目录

```
src/
├── api/              # 按后端微服务分目录：xxx.api.ts + xxx.type.ts 成对
├── assets/ styles/   # 全局资源与主题变量
├── components/       # 全局通用组件（无业务语义）
├── composables/ hooks/   # 可复用逻辑（按域分子目录，带 index.ts 汇总）
├── stores/           # 全局状态（按域，避免一个巨型 store）
├── router/  layouts/ types/ enums/ constants/ utils/ directives/ plugins/
├── views/ pages/     # 路由级页面：薄壳，只做布局与子组件组合
└── modules/ features/
    └── flight/
        ├── components/   # 仅本业务复用
        ├── views/        # 业务子页面（数据获取与编排）
        ├── api/ store/ types/ hooks/
        └── index.ts      # 对外统一出口
```

大型项目可进一步上 **monorepo**（pnpm workspace）：`packages/` 放业务无关、可跨项目复用的包，`biz/`（或 `features/`）放业务包，`src/` 放应用壳与历史代码；配合路径别名与 `package.json` 的 `exports` 约束跨包引用。

### 组件划分原则

1. **容器 / 展示分离（Smart / Dumb）**：
   - `pages` 路由入口保持**薄壳**（只写布局 + 组合）；
   - `containers/views` 负责取数、状态编排、副作用（可含业务）；
   - `components` 是展示型：props in / emits out，不请求数据、不直接依赖全局 store → 易复用、易测试、易抽成包。
2. **单一职责 + 控制粒度**：一个组件只做一件事；props 精简且语义化，避免透传整个大对象；超过 300~400 行就该拆；用 `v-model` / 具名插槽 / `provide-inject` 控制深层传参复杂度。
3. **复用判定三级火箭**：
   - 只在本业务内复用 → 放该业务的 `components/`；
   - 跨业务复用 → 上提到 `shared/`；
   - 跨项目复用 → 抽成独立 npm 包（`packages/`）。
   「复用三次再抽象」，避免过早抽象出难用的万能组件。
4. **依赖单向**：上层可依赖下层，`shared` **不能反向 import 业务模块**；用 `eslint-plugin-import` / `dependency-cruiser` 在 CI 里强制约束，防止循环依赖。
5. **一致性**：目录结构、命名、`index.ts` 桶导出规则、别名（`@/`、`@biz/xxx`）全项目统一；桶导出要谨慎（会拖慢 tree-shaking、易引入循环依赖）。
6. **按需加载与状态隔离**：路由级 `() => import()` 分包；状态按域拆 store；类型/枚举集中管理；公共组件避免全部 `app.component` 全局注册（破坏 tree-shaking、命名冲突）。

### 反模式清单
全局组件滥用、mixin 层层堆叠、把所有状态塞进一个 store、组件里直接操作 DOM 或硬编码接口地址、`shared` 反向依赖业务包、路径别名与实际目录不一致、页面组件既是路由又承载全部业务逻辑。

### 结合真实项目的答法
可举例：一个大型 Vue3 无人机管理平台采用 `src`（历史主体）+ `biz`（12 个业务包）+ `packages`（6 个可发包公共库）的 monorepo；页面是薄壳、由 `unplugin-vue-components` 按目录自动注册容器组件；hooks 按域分组；跨包共享 `useUser/useSystem` 通过 `dedupe: ['pinia']` 保证单实例；别名由构建脚本自动生成。同时指出它暴露的真实问题——渐进式改造期间 `biz/shared` 反向引用了业务包、别名 `@material` 指错目录、`tsconfig.paths` 缺映射——说明「结构规范需要 lint 与 CI 保障，否则会随迁移腐化」。

---

## 30. Vue 项目中有封装过 axios 吗？怎么封装的？

### 一句话结论
按「**实例 → 请求拦截 → 响应拦截 → 业务 API 层**」四层封装，拦截器只做横切关注点，业务逻辑留在 API 层。

### 完整骨架

```ts
// http.ts
import axios, { type AxiosError, type InternalAxiosRequestConfig } from 'axios'

const service = axios.create({
  baseURL: runtimeConfig.apiUrl,   // 运行时配置注入，避免构建期写死
  timeout: 15000,
  withCredentials: false
})

/* ---------- 请求拦截 ---------- */
service.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = useStorage('token', '').value
  if (token) config.headers.set('x-auth-token', token)
  config.headers.set('x-product-code', 'KITEBEAM')
  // 防重复提交：同 method+url+data 的请求先 abort 旧的
  dedupe(config)
  return config
}, (e) => Promise.reject(e))

/* ---------- 响应拦截 ---------- */
service.interceptors.response.use(
  (res) => {
    const body = res.data as BaseResponse
    if (body.code === 0) return body.data          // 拆包，业务层直接拿 data
    if (body.code === 1200 || body.code === 2) {   // 登录态失效
      onlyLoginOut()                               // 并发只跳一次
      return Promise.reject(new BizError(body.code))
    }
    if (!res.config.headers['X-Silent']) message.error(errorMap[body.code] ?? body.msg)
    return Promise.reject(new BizError(body.code, errorMap[body.code]))
  },
  async (err: AxiosError) => {
    if (axios.isCancel(err)) return Promise.reject(err)   // 主动取消不提示
    const status = err.response?.status
    if (status === 401) onlyLoginOut()
    else if (status === 403) router.replace('/403')
    else if (!status || status >= 500) {
      message.error('网络异常，请稍后重试')
      report(err)                                  // 上报监控
    }
    return Promise.reject(err)
  }
)

/** 泛型请求函数：统一入参与返回类型 */
export function request<T>(config: AxiosRequestConfig): Promise<T> {
  return service.request(config) as Promise<T>
}

// api/airservice-device/device.api.ts —— 业务层只描述「调哪个接口、什么类型」
export const deviceGetPage = (p: PageParams) =>
  request<BaseTResponse<DeviceVO[]>>({
    url: '/airservice-device/device/getPage',
    method: 'POST',
    data: p
  })
```

### 必须覆盖的横切能力

| 能力 | 实现要点 |
| --- | --- |
| 竞态与取消 | `AbortController`（axios ≥ 0.22）；路由切换 / `watch` 的 `onCleanup` 里 abort；用 `Map<string, AbortController>` 管理 pending |
| Token 无感刷新 | `isRefreshing` 标志 + `requestsQueue` 队列，刷新中请求排队，成功后用新 token 重放；失败统一登出 |
| 错误码映射 | 后端错误码表 → 中文文案（可由 `config.errorCodeUrl` 运行时加载），业务层不用关心文案 |
| 重试 | 仅对**幂等请求**（GET）且网络类错误做指数退避重试，最多 2~3 次，可配置 |
| 防重复提交 | 相同 method+url+body 的 pending 请求直接 abort 或复用 Promise |
| 上传 / 下载 | `onUploadProgress`、FormData 自动设 Content-Type、分片与断点续传、Blob 下载并从 `content-disposition` 解析文件名 |
| Loading | 全局计数器 vs 局部 loading 由配置项控制，避免每个页面弹全屏遮罩 |
| 可配置 | `silent` 关提示、`skipAuth`、`retry`、`mock` 开关，通过自定义 header 或 `config` 扩展字段传入 |
| 多实例 | 不同 baseURL / 不同后端（如地图服务、对象存储）创建独立实例，避免拦截器互相污染 |
| SSR | 不要直接读 `localStorage`，token 从请求上下文取 |

### 设计原则
- **拦截器只做横切逻辑**：鉴权、错误映射、取消、上报；业务判断（如「这个接口失败要跳某页」）留在业务层或专门的 `handleApiError`。
- 类型贯穿：`BaseResponse<T>` 泛型 + 每个 API 的入参/出参类型，配合 `*.type.ts` 与后端 OpenAPI 生成。
- 可测试：把实例注入而非全局单例，单测里用 `axios-mock-adapter`。

### 加分点
对比 `@vueuse/core` 的 `createFetch` / `useFetch`（响应式 URL、自动 abort、SSR 友好）与原生 `fetch` + `ky`：axios 的优势是拦截器生态、取消、进度、浏览器兼容性；劣势是体积与默认不带响应式。

---

## 31. 说说 vue 中的 diff 算法

### 一句话结论
**同层比较 + key 复用 + 最小移动**：Vue2 用双端指针，Vue3 用「首尾快速同步 + 最长递增子序列（LIS）」，配合 `patchFlag` / `dynamicChildren` 只比对动态节点。

### 共同前提
1. **只做同层比较**：不做跨层级节点移动（真实 UI 中极少），把树编辑距离从 O(n³) 降到 O(n)。若 tag/type 不同或 `key` 不同，直接**销毁重建**整棵子树。
2. **key 的作用**：在同级子节点中建立「旧节点 → 新节点」的稳定映射，实现复用。禁止用数组 `index` 作 key —— 在列表中间插入/删除/排序时，index 会整体错位，导致输入框内容串位、组件状态错乱、产生大量本可避免的 DOM 操作。
3. **无 key 时**：Vue 采用「就地复用」策略，按位置逐一 patch，可能出现状态错位。

### Vue2：双端指针 `updateChildren`

```
oldStart / oldEnd、newStart / newEnd 四个指针 + oldKeyToIdx（旧节点 key→index 映射）

while (oldStart <= oldEnd && newStart <= newEnd):
    ① sameVnode(oldStart, newStart)  → patchVnode，双指针右移
    ② sameVnode(oldEnd,   newEnd)    → patchVnode，双指针左移
    ③ sameVnode(oldStart, newEnd)    → patchVnode + 把 oldStart 节点 insertBefore 到 oldEnd 之后
    ④ sameVnode(oldEnd,   newStart)  → patchVnode + 把 oldEnd 节点 insertBefore 到 oldStart 之前
    ⑤ 都不命中：用 newStart.key 查 oldKeyToIdx
         找到      → patchVnode + 移动到 oldStart 之前，旧位置置 undefined
         找不到    → createElm 新建
结束后：old 有剩余 → removeVnodes 删除；new 有剩余 → addVnodes 新增
```
对「头尾插入/删除、整体反转」这类场景命中率很高。

### Vue3：快速路径 + 最长递增子序列

```
patchKeyedChildren(oldChildren, newChildren):
  1) 从头同步相同前缀（同 type + 同 key → patch，直到不同）
  2) 从尾同步相同后缀
  3) old 已耗尽 → mount 剩余 new；new 已耗尽 → unmount 剩余 old
  4) 未知序列：
       a. 建 keyToNewIndexMap（新节点 key → 新索引）
       b. 遍历 old：可复用 → patch 并记录 newIndexToOldIndexMap[newIndex] = oldIndex+1
                     不可复用 → unmount
       c. 对 newIndexToOldIndexMap 求「最长递增子序列」(getSequence，贪心 + 二分，O(n log n))
          → LIS 中的节点相对顺序没变，保持原位不动
       d. 倒序遍历其余新节点：LIS 命中则跳过，否则 insertBefore 移动（或 mount 新节点）
```
**为什么用 LIS**：它找出「不需要移动的最长节点序列」，从而让 DOM 移动次数最少；相比双端指针，在随机乱序、大量重排的场景更优。Vue3 还额外做了：
- `patchFlag` 只比对变化的属性类别（TEXT/CLASS/STYLE/PROPS）；
- `dynamicChildren` 只遍历编译期收集的动态节点，静态层级整体跳过；
- `shapeFlag` 位运算快速判断 VNode 类型；`v-memo` 直接整棵子树跳过。

### 复杂度
最好 O(n)（前后缀同步即结束），一般 O(n log n)（LIS）；Vue2 双端在头尾互换等特定场景可能更快，但整体移动次数不如 LIS 稳定。

### 常追问
- 为什么 diff 不跨层？→ 跨层移动在实际 UI 极少，收益不抵复杂度。
- `key` 用 `index` 有什么问题？→ 状态错位 + 复用错误节点 + 性能劣化；但「纯静态展示、不会重排」的列表用 index 也可以。
- Vue3 为什么换算法？→ 配合编译器的 block/动态子节点收集，LIS 在扁平动态数组上实现更简单、移动更优。

---

## 32. 什么是虚拟 DOM？如何实现一个虚拟 DOM？说说你的思路

### 一句话结论
虚拟 DOM 是**用普通 JS 对象描述 UI 结构的轻量抽象层**；实现分四步：`h()` 创建 VNode → `mount()` 递归生成真实 DOM → `patch()` 对比新旧 VNode 并最小更新 → 用响应式 `effect` 把数据变化与 patch 串起来。

### 价值与边界（先定性，别只讲代码）
- ✅ 价值：声明式 UI、跨平台（DOM / Canvas / 小程序 / SSR 字符串）、批量更新、diff 最小 DOM 操作、组件化与测试友好；
- ⚠️ 边界：VDOM **不是「比原生 DOM 更快」**，它多了一层 VNode 构建与 diff 成本；真正的收益是**在可维护性与性能之间取平衡**，避免手写 DOM 时粗暴地全量重建；
- 演进方向：Vue3 用编译期信息让 diff 更便宜；Solid/Svelte 干脆在编译期生成精确更新语句，取消 VDOM。

### 实现思路

```js
/* 1) VNode 结构 */
// { tag, props, children, key, el }
// 文本节点：tag = null，children 为字符串
function h(tag, props, ...children) {
  const key = props?.key
  if (key !== undefined) delete props.key
  return {
    tag,
    props: props ?? {},
    key,
    children: children.flat().map(c =>
      typeof c === 'string' || typeof c === 'number'
        ? { tag: null, props: {}, children: String(c), key: null, el: null }
        : c
    ),
    el: null
  }
}

/* 2) 挂载：VNode → 真实 DOM */
function mount(vnode, container, anchor = null) {
  const el = vnode.el = vnode.tag
    ? document.createElement(vnode.tag)
    : document.createTextNode('')

  if (vnode.tag) {
    patchProps(el, {}, vnode.props)
    vnode.children.forEach(child => mount(child, el))
  } else {
    el.nodeValue = vnode.children
  }
  container.insertBefore(el, anchor)
}

/* 3) props 对比（class / style / 事件 / 普通属性） */
function patchProps(el, oldProps, newProps) {
  for (const k in newProps) {
    if (newProps[k] === oldProps[k]) continue
    if (k.startsWith('on')) {                       // onClick → click
      const ev = k.slice(2).toLowerCase()
      if (oldProps[k]) el.removeEventListener(ev, oldProps[k])
      el.addEventListener(ev, newProps[k])
    } else if (k === 'class') el.className = newProps[k] ?? ''
    else if (k === 'style') Object.assign(el.style, newProps[k] ?? {})
    else if (k in el) el[k] = newProps[k]
    else el.setAttribute(k, newProps[k])
  }
  for (const k in oldProps) if (!(k in newProps)) {
    if (k.startsWith('on')) el.removeEventListener(k.slice(2).toLowerCase(), oldProps[k])
    else el.removeAttribute(k)
  }
}

/* 4) patch：同类型复用 el，不同类型重建 */
function patch(n1, n2) {
  if (n1.tag !== n2.tag) {
    const parent = n1.el.parentNode
    mount(n2, parent, n1.el)
    unmount(n1)
    return
  }
  const el = n2.el = n1.el
  if (!n2.tag) {                                   // 文本节点
    if (n1.children !== n2.children) el.nodeValue = n2.children
    return
  }
  patchProps(el, n1.props, n2.props)
  patchChildren(n1, n2, el)
}

/* 5) 子节点 diff：简化版按索引；生产级用 key + LIS（见第 31 题） */
function patchChildren(n1, n2, el) {
  const oldCh = n1.children, newCh = n2.children
  const len = Math.min(oldCh.length, newCh.length)
  for (let i = 0; i < len; i++) patch(oldCh[i], newCh[i], el)
  if (newCh.length > len) newCh.slice(len).forEach(c => mount(c, el))
  else oldCh.slice(len).forEach(unmount)
}

function unmount(vnode) { vnode.el?.parentNode?.removeChild(vnode.el) }

/* 6) 与响应式串联：数据变 → effect 重跑 → 生成新 VNode → patch */
function createApp(rootComponent) {
  return { mount(container) {
    let prev, isMounted = false
    effect(() => {
      const next = rootComponent.render()          // render 内部用 h()
      if (!isMounted) { mount(next, container); isMounted = true }
      else patch(prev, next)
      prev = next
    })
  }}
}
```

### 生产实现还要补的东西
- **keyed diff**：`key → index` 映射 + LIS 最小移动（否则列表重排会全量重建）；
- **组件 VNode**：`tag` 为组件对象 → 创建实例、执行 setup/render、递归挂子树、处理 props/emits/slots；
- **调度器**：`queueJob` + `Promise.resolve().then(flushJobs)` 合并同一 tick 的多次变更，实现 `nextTick`；用组件 id 排序保证父先于子；
- **特殊节点**：Fragment（多根）、Text/Comment、Teleport（挂载到别的容器）、Suspense、keep-alive；
- **hydrate**：SSR 时复用已有 DOM、只绑定事件，而不是重新创建；
- **清理**：卸载时移除事件监听、ref、effect、子组件，避免内存泄漏；
- **优化**：静态提升、patchFlag、事件 invoker 缓存（用 `_value` 挂到 DOM 上，避免反复 remove/add listener）。

### 加分点
主动说明「简化版按索引 diff 的缺陷」：无法复用移动过的节点，插入一条数据会导致后续全部 patch；引出 `key` 与 LIS 的必要性，能把这题和第 31 题串成一个完整故事。

---

## 33. 说说你对 Vue 中 `keep-alive` 的理解

### 一句话结论
`keep-alive` 缓存的是**组件实例（不是 DOM 节点、也不是 VNode）**，切换时不销毁重建，从而保留状态、避免重复请求；内部用 `Map` 缓存 + LRU 淘汰 + `activated/deactivated` 钩子。

### 基本用法

```vue
<!-- 基础 -->
<keep-alive :include="['UserList', 'UserDetail']" :exclude="['HeavyChart']" :max="10">
  <component :is="currentTab" />
</keep-alive>

<!-- 配合 Vue Router 4（必须用 v-slot，老写法已失效） -->
<router-view v-slot="{ Component, route }">
  <keep-alive :include="cachedNames">
    <component :is="Component" :key="route.name" />
  </keep-alive>
</router-view>
```

### 实现原理

1. **抽象组件**：Vue2 中 `abstract: true`（不建立父子关系、不渲染 DOM）；Vue3 用 `ShapeFlags.COMPONENT_SHOULD_KEEP_ALIVE / COMPONENT_KEPT_ALIVE` 位标记。它自身只返回被包裹的子组件 VNode。
2. **缓存结构**：
   ```ts
   const cache = new Map<CacheKey, VNode>()
   const keys = new Set<CacheKey>()       // 维护访问顺序，实现 LRU
   // key 默认取 vnode.key ?? vnode.type（组件构造器/对象）
   ```
3. **命中缓存**：`render` 时查 `cache.get(key)`，命中就把 `cachedVNode.component` 直接挂到当前 VNode，标记 `COMPONENT_KEPT_ALIVE`，**跳过 mount**，patch 阶段把之前搬走的 DOM 从 `storageContainer`（脱离文档的隐藏 div）移回容器，然后触发 `activated`。
4. **未命中**：正常 mount，渲染后写入 `cache`；超过 `max` 时按 LRU 淘汰 `keys.values().next().value`（最久未使用），对被淘汰的 VNode 执行真正的 `unmount`。
5. **卸载不等于销毁**：`unmount` 检测到 keepAlive 标记时，不删 DOM、不停 effect，而是把组件「**移入**」`storageContainer` 并调用 `deactivate`。
6. **include / exclude / max**：按组件 **`name`** 匹配（支持字符串逗号分隔、正则、数组），因此被缓存的组件必须有 `name`；`<script setup>` 组件需 `defineOptions({ name: 'Xxx' })`（或依赖 Vite 插件按文件名自动推导）。`max` 防止无限缓存导致内存膨胀。

### 生命周期变化

| 钩子 | 行为 |
| --- | --- |
| `onMounted` | **只在首次**执行 |
| `onBeforeUnmount` / `onUnmounted` | 缓存期间**不会**触发（组件没被销毁） |
| `onActivated` | 每次从缓存激活时触发（含首次） |
| `onDeactivated` | 每次离开缓存时触发 |

⚠️ 因此：定时器、事件监听、WebSocket 订阅若只在 `mounted` 注册，切走后仍在后台跑 —— 必须在 `onDeactivated` 里暂停/清理，或改为在 `onActivated` 里恢复。

### 路由实践
- 用 `route.meta.keepAlive` 动态维护 `cachedNames` 数组，实现「标签页缓存管理」；
- `:key` 决定是否复用：同一组件不同参数（`/detail/1`、`/detail/2`）**必须用不同的 key**，否则两个路由共用一个缓存实例，数据串台；
- `onActivated` 里恢复滚动位置、按需刷新数据（比每次重挂载更省）；
- 嵌套路由 / 嵌套 keep-alive 时，`include` 匹配的是当前被包裹的那一层组件名。

### 高频坑
缓存过多内存上涨（设 `max`）、`<script setup>` 缺 `name` 导致 include 失效、`activated` 里重复发起请求、与 `v-if` 混用导致缓存键不稳、Teleport 内容不会随缓存搬移、`onDeactivated` 未清理副作用导致后台任务泄漏。

### 加分点
「缓存的是组件实例」这句话很关键 —— 所以 `data`、`ref`、DOM 状态、滚动位置、甚至未提交的表单都会原样保留；这也是它比「把 DOM 隐藏起来」更强的地方。

---

## 34. `Vue.observable` 是什么？

### 一句话结论
Vue 2.6 提供的全局 API：**把一个普通对象变成响应式对象**（内部就是 `observe(obj)`），用于在没有组件实例的地方创建可共享的响应式状态，是 Vue2 时代「不引入 Vuex 的极简 store」方案；Vue3 中已被 `reactive()` 取代并移除。

### 用法

```js
// store.js
import Vue from 'vue'
export const state = Vue.observable({ count: 0, user: null })
export const mutations = {
  inc() { state.count++ },
  setUser(u) { state.user = u }
}

// 任意组件
import { state, mutations } from './store'
export default {
  computed: { count() { return state.count } },   // 读它 → 组件渲染 Watcher 被收集
  methods:  { inc: mutations.inc }
}
```

### 原理与特性
- `Vue.observable(obj)` 内部调用 `observe(obj)`：给对象挂 `__ob__`（Observer 实例），递归对每个已有属性执行 `defineReactive` 装 getter/setter；
- **返回的是原对象本身**（不是副本，也不是代理），所以 `Vue.observable(o) === o` 为 `true`；
- 在组件外修改它不会「触发副作用」，只是让所有读取过它的渲染 Watcher 重新渲染 —— Vue2 的响应式系统依赖组件的 Watcher 才能生效；
- 依旧受 `Object.defineProperty` 限制：**新增属性要用 `Vue.set(state, 'k', v)`**、数组下标赋值要用 `Vue.set`，删除属性不会被拦截；
- 不能传 Vue 实例或根 `data`；2.6 之前常用 `new Vue({ data: { ... } })` 变相实现同样的效果 —— 事实上 **Vuex 2/3 内部就是用 `new Vue({ data: { state } })` 让 state 响应式的**，再通过 `Vue.mixin` 把 `$store` 注入所有组件。

### Vue3 的对应物

```ts
import { reactive, ref, readonly, effect, computed } from 'vue'
export const state = reactive({ count: 0 })
export const double = computed(() => state.count * 2)
effect(() => console.log(state.count))   // 组件外也能驱动副作用
```
差异：
| | `Vue.observable` (Vue2) | `reactive()` (Vue3) |
| --- | --- | --- |
| 底层 | `Object.defineProperty` | `Proxy` |
| 返回值 | 原对象 | **Proxy 代理对象**（`reactive(o) !== o`） |
| 新增/删除属性、数组索引 | 需 `$set` | 天然支持 |
| 组件外副作用 | 不支持（只能驱动组件重渲染） | 支持（`effect` / `watch` 可在任意位置） |
| 现状 | 2.6+ 可用，Vue3 已移除 | Vue3 标准 API |

### 加分点
把这条线讲通：`Vue.observable` → `reactive` → **Pinia**。Pinia 之所以能脱离组件树工作、不需要 `Vue.use(Vuex)` 那种全局 mixin 注入，正是因为 Vue3 的 `reactive + effectScope + app.provide/inject` 让响应式状态本身成为独立的 JS 对象；Vue2 的 Vuex 必须借助一个隐藏的 Vue 实例承载 `data` 才能获得响应式能力。

---

## 附录 A：一页速查（面试前 5 分钟）

| 主题 | 必须记住的关键词 |
| --- | --- |
| 响应式 | Proxy + Reflect、`track/trigger`、`targetMap: WeakMap`、懒递归、Vue3.4 版本标记 / 3.5 双向链表 |
| 更新调度 | `effect.scheduler` → `queueJob`（去重 + id 排序）→ 微任务 `flushJobs` → `nextTick` |
| 编译优化 | 静态提升、patchFlag、block tree / dynamicChildren、事件缓存、`shapeFlag`、`v-memo` |
| diff | 同层比较、key 复用、Vue2 双端指针、Vue3 前后缀同步 + LIS |
| computed | dirty 缓存、既订阅又被订阅、依赖链逐层标脏、必须同步纯净 |
| Vue2 缺陷 | defineProperty 逐属性、需 `$set`、数组重写 7 个方法 + `ob.dep` |
| 生命周期 | 子 mounted 先于父、父 updated 晚于子、`setup` 即 created 时机、SSR 不执行 mounted |
| 通信 | props/emits、provide/inject、事件总线（Vue3 用 mitt）、Pinia、`$attrs` 透传 |
| 工程 | 路由懒加载、tree-shaking、history 模式 `try_files`、dev proxy / 生产 CORS、按钮级 `v-permission`、错误边界 + 监控上报 |
| 版本差异 | 移除 `$on/$off/$once`、filter、`$children`、`$set`；`modelValue`、`createApp`、Fragment/Teleport/Suspense；不支持 IE11 |

## 附录 B：回答架构题的通用框架

1. **先给一句话结论**（面试官最想先听到判断，而不是过程）；
2. **拆层次**：设计目标 → 数据结构/流程 → 关键代码 → 边界与权衡；
3. **主动对比**：Vue2 vs Vue3、Vue vs React、Options vs Composition、开发期 vs 生产期；
4. **说坑与权衡**：任何方案都有代价，能讲出「什么时候不该用」比背 API 更值钱；
5. **落到项目**：用自己项目里的真实场景收尾（例如 monorepo 分层、运行时配置、按钮级权限指令、history 模式 404）。

---

*本文档由图片题目逐条整理，答案结合 Vue2/Vue3 源码机制与工程实践编写；部分代码示例为便于说明做了精简，生产使用需补充边界处理。*



