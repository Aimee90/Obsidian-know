# 飞书前端整理 - React（34 题详解）

> 来源：图片《飞书前端整理-React》面试题清单，共 34 题。
> 整理方式：逐题给出「一句话结论 → 原理拆解 → 代码/流程 → 面试加分点」，按面试口述顺序组织。
> 题目文字按原图转录（第 1 题原图未附代码、第 7 题题干截断，已按常见考法补全并在题内标注）；原图存在多组重复/近似题（25/28/34、13/12、18/19），均保留独立题号并补增量角度。
> 结论以 React 18（createRoot / 自动批处理 / 并发渲染）为准，涉及 16/17 差异处单独说明。
> 整理日期：2026-12-03

---

## 目录

| # | 题目 | # | 题目 |
| --- | --- | --- | --- |
| 1 | 点击「+3」后 age 的值 | 18 | Fiber 如何让更新可控 |
| 2 | Portals 的作用 | 19 | Fiber 为何是性能飞跃 |
| 3 | react 与 react-dom | 20 | setState 同步还是异步 |
| 4 | 为何不用 requestIdleCallback | 21 | 事件代理机制 |
| 5 | 为何需要 Fiber 而 Vue 不用 | 22 | 生命周期全览 |
| 6 | Portal 事件能冒泡吗 | 23 | Hooks 调用限制 |
| 7 | 废弃旧生命周期 | 24 | useContext |
| 8 | render 原理与触发时机 | 25 | useMemo |
| 9 | 合成事件与原生事件顺序 | 26 | 自定义 Hook |
| 10 | 受控 / 非受控组件 | 27 | useEffect 支持 async |
| 11 | Redux 项目结构 | 28 | useMemo / useCallback 场景 |
| 12 | Redux 中间件 | 29 | 闭包陷阱 |
| 13 | Redux 原理 | 30 | React 18 新特性 |
| 14 | immutable | 31 | 父调子方法 |
| 15 | JSX → 真实 DOM | 32 | 常用 Hooks |
| 16 | 错误捕获 | 33 | useReducer |
| 17 | SSR 原理 | 34 | useMemo vs useCallback |

---

## 1. 下面代码中，点击"+3"按钮后，age 的值是什么？
> 注：原题配图/源码未随题干提供。此处按社区流传的经典版本还原：点击「+3」按钮的处理函数里连续调用三次 setAge，分别讨论「值写法」与「函数式写法」。

### 一句话结论
**`setAge(age + 1)` 连调三次最终只 +1，`setAge(a => a + 1)` 连调三次最终 +3；根因是闭包快照与更新队列的求值时机不同，React 18 的自动批处理只影响渲染次数，不影响这个最终值。**

### 原理拆解
- **闭包快照**：函数组件每次渲染都有自己的 props/state 快照。本次事件处理函数里 `age` 是一个固定常量（假设初始 0），三次 `setAge(age + 1)` 入队的是三个相同的「值 1」，而不是三条累加指令，因此结果是 1。
- **更新队列**：setState 并不立即改 state，而是把更新对象或 updater 函数挂到该 Hook 的 updateQueue 链表上，随后由 `scheduleUpdateOnFiber` 触发调度，在 render 阶段统一遍历队列计算新 state。
- **函数式更新**：`setAge(a => a + 1)` 入队的是函数，reducer 阶段按队列顺序链式调用 `state = updater(state)`，每次拿到上一个 updater 的结果，所以三次累加为 3。这也是需要基于旧值连续更新时的标准写法。
- **版本差异（批处理）**：React 16/17 只在合成事件处理函数内批处理，放到 `setTimeout`/Promise/原生监听里会渲染三次（但最终值仍是 1，因为快照相同）；React 18 在 `createRoot` 下对所有来源自动批处理，三次调用合并为一次渲染。`flushSync` 可强制同步刷新、跳出批处理。
- **权衡**：声明式「入队 + 重算」让并发渲染可中断可丢弃，代价是必须理解「state 是快照」，否则极易写出 `+1` 当 `+3` 的 bug。类组件 `this.setState` 同理：对象形式浅合并、函数形式链式累加。

### 代码示例
```jsx
import { useState } from 'react';
import { createRoot } from 'react-dom/client';
import { flushSync } from 'react-dom';

function Counter() {
  const [age, setAge] = useState(0);

  // 写法 A：三次「值更新」，都基于本次渲染的同一个 age 快照 -> 结果 +1
  function handleByValue() {
    setAge(age + 1);
    setAge(age + 1);
    setAge(age + 1);
  }

  // 写法 B：三次「函数式更新」，updater 链式累加 -> 结果 +3
  function handleByFn() {
    setAge(a => a + 1);
    setAge(a => a + 1);
    setAge(a => a + 1);
  }

  // 写法 C：跳出自动批处理，同步刷新并能立刻读到新 DOM
  function handleFlushSync() {
    flushSync(() => setAge(a => a + 1));
    console.log('after flushSync:', document.getElementById('age').textContent);
  }

  return (
    <div>
      <span id="age">{age}</span>
      <button onClick={handleByValue}>+3（值写法，实际 +1）</button>
      <button onClick={handleByFn}>+3（函数式，实际 +3）</button>
      <button onClick={handleFlushSync}>flushSync +1</button>
    </div>
  );
}

createRoot(document.getElementById('root')).render(<Counter />);
```

### 面试加分点
- 追问：把三次调用放进 `setTimeout`，React 17 与 18 分别渲染几次？答：17 三次、18 一次，但最终 state 值都是 +1（值写法）。
- 易错：把「渲染次数」和「最终 state 值」混为一谈；误以为批处理会改变结果。
- 加分：提到 updateQueue 链表、`Object.is` 判等带来的 eagerState 提前 bailout、以及 `useState` 的 dispatch 本质就是 `useReducer` 的基础版本。

---

## 2. React Portals 有什么用？
### 一句话结论
**Portal 让子节点渲染到父组件 DOM 层级之外的任意容器，同时保留 React 组件树中的逻辑父子关系（事件冒泡、Context、生命周期、卸载清理都不变）。**

### 原理拆解
- **API 与定位**：`ReactDOM.createPortal(children, domNode)` 把 children 挂到指定 DOM 容器，但 Fiber 树里它仍是调用方组件的后代节点。改变的只是「宿主挂载点」，不是组件层级。
- **解决的核心痛点**：Modal / Dialog / Tooltip / Popover / 全局 Loading 等需要覆盖全屏的 UI，若写在父容器里会被 `overflow: hidden`、`transform`、`position`、`z-index` 造成的层叠上下文裁剪或盖住；Portal 把节点挂到 `document.body` 下的独立容器即可摆脱这些限制。
- **逻辑层级不变带来的便利**：事件沿 React 树冒泡（详见第 6 题）、Context 正常透传、父组件卸载时 Portal 内容一起清理、受父组件 state 控制显隐。这让「视觉层级」与「组件层级」解耦。
- **版本与边界**：React 16 正式引入 Portal（此前只有 `unstable_renderSubtreeIntoContainer`）；React 18 `createRoot` 下行为一致。注意 Portal 节点在服务端没有 DOM 容器，`document` 不存在，SSR 需判空或放到 `useEffect` 后再挂载。
- **权衡**：需额外维护挂载容器、处理无障碍（focus trap、`aria-modal`、`role="dialog"`）、焦点返回与滚动锁定；样式上要注意它脱离了原父级作用域，CSS 变量/继承属性可能不生效。

### 代码示例
```jsx
import { useState } from 'react';
import { createPortal } from 'react-dom';

// index.html: <div id="root"></div><div id="modal-root"></div>
function Modal({ children, onClose }) {
  return createPortal(
    <div className="backdrop" onClick={onClose}>
      <div className="modal" onClick={e => e.stopPropagation()}>
        {children}
        <button onClick={onClose}>关闭</button>
      </div>
    </div>,
    document.getElementById('modal-root')
  );
}

function App() {
  const [open, setOpen] = useState(false);
  return (
    <div style={{ overflow: 'hidden', position: 'relative' }}>
      <button onClick={() => setOpen(true)}>打开弹窗</button>
      {open && <Modal onClose={() => setOpen(false)}>我是弹窗内容</Modal>}
    </div>
  );
}
```

### 面试加分点
- Portal 内的事件能冒泡到 React 父组件，但原生 DOM 事件不会冒泡到父组件所在的 DOM 节点（两套冒泡路径不同）。
- SSR 下 `document` 不存在，需要用 `useEffect` 拿到容器后再 `createPortal`，否则 `renderToString` 会报错。
- 与 `Fragment` 的区别：Fragment 不产生额外 DOM 节点但仍在原父节点下，改不了层叠上下文；Portal 是换挂载点。

---

## 3. react 和 react-dom 是什么关系？
### 一句话结论
**`react` 是与平台无关的核心（组件、Hooks、Element 定义、调度与协调），`react-dom` 是把它落地到浏览器 DOM 的宿主渲染器；二者通过 `react-reconciler` 解耦，同一套核心可对接不同渲染目标。**

### 原理拆解
- **react 包负责什么**：定义组件与 JSX 产物（`createElement` / `jsx-runtime`）、Hooks、Context、Ref、以及并发调度的入口与 Lane 模型。它完全不碰 `document` 等宿主 API，因此不依赖浏览器。
- **react-dom 包负责什么**：实现 HostConfig（宿主配置）——如何 `createElement`/`appendChild`/`setAttribute`/`removeChild`、事件委托、属性与样式处理、`createRoot`/`hydrateRoot`。它是 Reconciler 与真实 DOM 之间的适配层。
- **分层的价值**：正因为渲染器可替换，同一份 `react` 核心能对接 `react-native`（原生视图）、`react-test-renderer`（纯对象快照）、`react-three-fiber`（WebGL）、`ink`（命令行）、`react-dom/server`（HTML 字符串）。`react` 与 `react-dom` 版本必须严格一致，因为 Hooks 依赖二者共享的内部 `ReactCurrentDispatcher`。
- **版本差异**：React 16 引入 Fiber Reconciler；React 18 必须用 `react-dom/client` 的 `createRoot` 才能开启并发特性，旧的 `ReactDOM.render` 会退化为 legacy 模式并告警；`react-dom/server` 的 `renderToPipeableStream` 提供流式 SSR。
- **权衡**：抽象清晰、跨端复用强；代价是包体积拆分、版本强绑定，以及 Hooks 规则（只能在顶层调用）本质上由 renderer 内部的 dispatcher 与调用顺序决定。

### 代码示例
```jsx
// react：只描述 UI，不含任何 DOM API
import React, { useState } from 'react';
// react-dom/client：浏览器宿主渲染器
import { createRoot, hydrateRoot } from 'react-dom/client';
// react-dom/server：同一份组件在服务端输出 HTML
import { renderToString } from 'react-dom/server';

function App() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{n}</button>;
}

// 浏览器 CSR
createRoot(document.getElementById('root')).render(<App />);

// 服务端：const html = renderToString(<App />);
// 客户端激活：hydrateRoot(document.getElementById('root'), <App />);
```

### 面试加分点
- 为什么 Hooks 不能写在条件/循环里：依赖 `react` 与 renderer 共享的 dispatcher 以及每次渲染稳定的调用顺序。
- `react-dom` 与 `react-native` 共用的是 `react-reconciler` 包，只是 HostConfig 不同。
- React 18 `createRoot` 与旧 `ReactDOM.render` 的并发能力差异，以及 `hydrate` 与 `render` 的区别（复用已有 DOM vs 全量重建）。

---

## 4. React 中为什么不直接使用 requestIdleCallback？
### 一句话结论
**requestIdleCallback 的触发时机、频率、优先级表达能力都不可控，无法支撑 UI 框架的可中断并发调度；React 因此自研 Scheduler，用 Lane 优先级 + MessageChannel 宏任务实现了可中断、可恢复、可插队、可过期的调度。**

### 原理拆解
- **触发频率不稳定**：rIC 只在浏览器判定「帧空闲」时回调，规格里还有约 50ms 的超时兜底；60Hz 下理想也只有约 20fps 的空闲机会，且受 vsync、后台标签页节流、长任务影响，空闲不可预测。用户输入这种高优先级更新绝不能等空闲。
- **兼容性与语义不一致**：Safari 等浏览器支持较晚、各厂商 idle period 策略不同；rIC 语义本就是「有空才做」，只能承载最低优先级任务，无法表达「同步 > 用户交互 > 过渡 > 空闲」多档优先级，也没有过期机制防止低优先级任务饿死。
- **无法中断/恢复**：rIC 给的是一段连续空闲时间，回调内部若要让出主线程，必须自己把任务切片、保存现场、下次续跑；没有标准化机制。而 Fiber 需要「每帧约 5ms 时间片，用完即让出」的工作循环。
- **React 的方案**：`scheduler` 包维护按 expirationTime 排序的小顶堆优先队列，配 5 档优先级（Immediate / UserBlocking / Normal / Low / Idle）；React 内部用 31 位 Lane 位掩码表达更新的优先级与「批」，便于合并、插队、回退；调度用 `MessageChannel` 的 `port.postMessage` 发宏任务，因为宏任务在每帧绘制之后执行、不受 `setTimeout` 嵌套 4ms 钳制、也不像 `rAF` 只在绘制前触发。
- **权衡**：自研换来跨浏览器一致性与完全可控，代价是包体积与复杂度，且要求每个 fiber 都是可拆分的工作单元、render 阶段必须纯净无副作用。

### 代码示例
```jsx
import { useState, useTransition } from 'react';

function App() {
  const [input, setInput] = useState('');
  const [list, setList] = useState([]);
  const [isPending, startTransition] = useTransition();

  function onChange(e) {
    const value = e.target.value;
    setInput(value); // 高优先级 lane：输入框必须立刻响应
    startTransition(() => { // 低优先级 lane：可被中断、可被后续输入打断
      setList(Array.from({ length: 10000 }, (_, i) => value + '-' + i));
    });
  }

  return (
    <>
      <input value={input} onChange={onChange} />
      {isPending && <span>渲染中...</span>}
      <ul>{list.map(item => <li key={item}>{item}</li>)}</ul>
    </>
  );
}
```
```js
// Scheduler 核心思路（简化示意）
const channel = new MessageChannel();
let scheduledCallback = null;

channel.port1.onmessage = () => {
  const cb = scheduledCallback;
  scheduledCallback = null;
  if (!cb) return;
  const hasMore = cb({ timeRemaining: () => 5 });
  if (hasMore) channel.port2.postMessage(null); // 让出主线程，下一帧续跑
};

function scheduleCallback(cb) {
  scheduledCallback = cb;
  channel.port2.postMessage(null); // 宏任务：绘制之后执行，无 4ms 钳制
}

// Fiber workLoop：以每个 fiber 为一个工作单元
function workLoop() {
  while (workInProgress && !shouldYieldToHost()) {
    workInProgress = performUnitOfWork(workInProgress);
  }
  return workInProgress !== null; // 还有活就继续调度
}
```

### 面试加分点
- 为什么选 MessageChannel 而不是 `setTimeout` 或 `requestAnimationFrame`（4ms 嵌套钳制、rAF 只在绘制前、宏任务能让出绘制）。
- Lane（React 内部更新的优先级位掩码）与 Scheduler 优先级（任务时间调度）是两层概念，别混为一谈。
- `startTransition` / `useDeferredValue` 如何把一次更新标记为低优先级 lane 并允许被高优先级更新插队。

---

## 5. 为什么 react 需要 fiber 架构，而 Vue 却不需要？
### 一句话结论
**React 没有细粒度依赖追踪、更新默认从根重跑整棵组件树，必须靠 Fiber 把递归改成可中断的链表遍历来实现时间切片与并发；Vue 靠组件级响应式依赖追踪 + 编译期优化把更新范围天然压得很小，单帧同步即可完成，无需可中断架构。**

### 原理拆解
- **React 的困境**：state 变化后，从该组件向下递归重新执行整棵子树（重算 vdom / Element）。JS 单线程下递归调用栈一旦开始就无法暂停、无法插队、无法丢弃，长任务超过一帧就会掉帧。React 16 之前的 Stack Reconciler 正是如此。
- **更关键的是没有依赖追踪**：React 不知道「哪个组件依赖了哪个 state」，父组件更新默认带动所有子组件重渲染（除非 `React.memo` / `shouldComponentUpdate` 手动挡）。「更新范围大」与「不可中断」两个问题叠加，才逼出 Fiber。
- **Vue 为什么不需要**：Vue 3 用 Proxy 在组件 render effect 执行时收集依赖，每个组件只订阅自己读到的数据，state 变化精确通知到对应组件；再加编译期 `patchFlag`、静态提升、Block Tree，diff 被压到动态节点级别。更新本就小而快，一帧内同步做完即可，没有「必须中断」的压力，调度用 `nextTick` 微任务批量合并就够了。
- **Fiber 不只是性能优化，更是并发基础设施**：可中断/恢复的工作单元、双缓冲（current / workInProgress）、Lane 优先级、Suspense、Transition、Offscreen 都建立在 Fiber 链表之上。Vue 没有也不需要对标的并发语义。
- **权衡**：Fiber 换来并发上限，代价是架构复杂度、每个节点两份 fiber 的内存、以及需要用户用 `memo/useMemo` 控制重渲染；Vue 用编译期优化换运行时，模板表达力略低于 JSX。即便未来 React Compiler（React Forget）自动加 memo 补足细粒度，并发架构仍需 Fiber。

### 代码示例
```jsx
import { useState, memo } from 'react';

// React：父组件 state 变化，整棵子树默认重跑 render（无细粒度依赖追踪）
const ExpensiveChild = memo(function ExpensiveChild() {
  return <div>{/* 大量计算，需 memo 手动挡 */}</div>;
});

function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <ExpensiveChild />
      <OtherChild />
    </>
  );
}
```
```js
// Vue 3 组件级依赖追踪（简化示意）：只有被读取的数据才订阅当前 render effect
const state = reactive({ count: 0, title: 'hi' });
effect(() => {
  // 该组件只读了 count，改 title 不会触发它重渲染
  render('<div>' + state.count + '</div>');
});
state.title = 'changed'; // 不触发上面的 effect
```

### 面试加分点
- 追问：Vue 完全没调度吗？答：有 `nextTick` 微任务批处理与 Vue 3 的 `queueJob` 去重，但没有时间切片、优先级抢占与可中断渲染。
- 易错：把 Fiber 简单理解成「虚拟 DOM 的链表版」或「单纯的性能优化」；它首先是并发特性的载体。
- 加分：双缓冲、Lane、Suspense 与 Fiber 的关系，以及「React 若补上细粒度追踪是否还需要 Fiber」的辨析。

---

## 6. 子组件是一个 Portal，发生点击事件能冒泡到父组件吗？
### 一句话结论
**React 合成事件能——它沿 React 组件树（Fiber 树）冒泡，与真实 DOM 层级无关；而附加在真实 DOM 上的原生事件不会冒泡到父组件所在的那个 DOM 节点。**

### 原理拆解
- **Portal 改的是 DOM 挂载点，不是 Fiber 关系**：Portal 节点在 React 树里仍是父组件的后代，`return` 指针依旧指向父 Fiber，因此逻辑父子关系完整保留。
- **合成事件的派发机制**：React 16/17 起把所有合成事件委托到单一根监听点（React 17+ 挂 `root container`，16 挂 `document`）。真实事件到达根时，React 由 `event.target` 反查对应 Fiber 实例，沿 `return` 链向上收集所有 listener，构造 SyntheticEvent 依次触发，形成「逻辑冒泡」。所以 Portal 里的按钮点击会依次触发：按钮 → Portal 内子组件 → Portal 外层 React 父组件。
- **原生 DOM 事件走另一条路**：真实 DOM 冒泡从 `body` 下的按钮向上到 `body → html → document`，根本不经过 `#app` 里的父节点，因此绑在父 DOM 上的 `addEventListener('click')` 收不到。
- **捕获位置**：React 17+ 在 root container 上同时注册 capture 与 bubble 两类监听；合成捕获沿 Fiber 树自顶向下（同样包含 Portal 的逻辑父链），与 DOM 捕获顺序并不一致（详见第 9 题）。
- **实践意义与权衡**：好处是弹窗内部点击能触发外层关闭逻辑/埋点，组件封装不受 DOM 位置影响；坏处是常出现「点弹窗内容却触发了外层遮罩关闭」的 bug，需在 Portal 内 `e.stopPropagation()`。DOM 层与 React 层两套冒泡规则并存，调试时必须分清当前处理的是哪一套。

### 代码示例
```jsx
import { useEffect, useRef } from 'react';
import { createPortal } from 'react-dom';

function PortalChild() {
  return createPortal(
    <button id="portal-btn">点我（真实 DOM 在 body 下）</button>,
    document.body
  );
}

function Parent() {
  const ref = useRef(null);

  useEffect(() => {
    const node = ref.current;
    const onNative = () => console.log('原生：绑在父 DOM 上的监听');
    node.addEventListener('click', onNative);
    return () => node.removeEventListener('click', onNative);
  }, []);

  return (
    <div
      ref={ref}
      onClickCapture={() => console.log('React 合成捕获：父组件 onClickCapture')}
      onClick={() => console.log('React 合成冒泡：父组件 onClick 被触发')}
    >
      父组件（真实 DOM 在 #root 内）
      <PortalChild />
    </div>
  );
}
// 点击按钮：React 父组件的 onClickCapture / onClick 都会打印；
// 绑在 #root 内父 div 上的原生 addEventListener 不会打印。
```

### 面试加分点
- `e.stopPropagation()` 是合成事件的方法，只阻断 React 沿 Fiber 的派发链；要拦真实 DOM 链得用 `e.nativeEvent.stopPropagation()` / `stopImmediatePropagation()`。
- 在 React 16 委托到 `document` 时，`e.stopPropagation()` 曾会意外阻断 document 上其他原生监听，React 17 把委托移到 root 后这类问题明显减少。
- 追问：直接把原生 `addEventListener` 绑在 Portal 的挂载容器（`modal-root`）上会怎样？答：能收到原生冒泡，但仍与 React 组件树无关。

---

## 7. React 为什么要废弃 componentWillMount、componentWillReceiveProp..（原题截断）
> 注：原题题干末尾被截断。按常见完整题「为什么废弃 componentWillMount / componentWillReceiveProps / componentWillUpdate 这三个生命周期」作答。

### 一句话结论
**这三个钩子都处于可中断、可重入、可丢弃的 render phase，并发渲染下放在里面的副作用会重复执行或执行了却没提交，且常被误用来 setState / 派生 state；React 用 getDerivedStateFromProps、componentDidUpdate、getSnapshotBeforeUpdate 替代，并加 `UNSAFE_` 前缀过渡。**

### 原理拆解
- **时间线**：React 16.3 起标记 `UNSAFE_` 并给出告警，16.4 修正 `getDerivedStateFromProps` 语义，17 起只保留 `UNSAFE_` 别名，18 仍可用但不推荐。根本原因是 Fiber 把 render phase 变成「纯计算」阶段：为时间切片，React 可能暂停一次更新、先处理高优先级更新、然后丢弃或重跑低优先级的 render。
- **为什么危险**：在 willXXX 里发请求、订阅、写外部 store、操作 DOM，会因中断重入而重复执行，或因更新被丢弃而「副作用发生了但没提交」；StrictMode 开发期还会故意双调用 render phase 函数主动暴露这类问题。
- **逐个看**：`componentWillMount` 常被误用来「渲染前拿数据」（异步根本拿不到），SSR 也会调用它，初始化应放 constructor/state 初始化，副作用放 `componentDidUpdate` 对应的 `componentDidMount`（commit 后只执行一次）。`componentWillReceiveProps` 常被用来「根据 props 改 state」，把「派生 state」和「响应变化」混在一起，易产生互相覆盖、多来源驱动的状态。`componentWillUpdate` 常在此读 DOM 布局（scrollHeight 等），但 render phase 读取可能在提交前被中断，拿到旧值。
- **替代方案**：`static getDerivedStateFromProps(props, state)` 是纯函数、每次 render 前调用、只做 props→state 同步；响应变化放 `componentDidUpdate(prevProps)`；需要在 DOM 变更前同步读布局用 `getSnapshotBeforeUpdate(prevProps, prevState)`，返回值作为 `componentDidUpdate` 第三参。
- **迁移路径与权衡**：加 `UNSAFE_` 过渡 → 用 getDerivedStateFromProps 重写派生 state → 副作用迁到 commit 阶段 / `useEffect` → 更推荐「完全受控」或「用 `key` 强制重建」而非派生 state。新 API 更受限（static 拿不到 this、不能写副作用），换取可中断安全与状态可预测。

### 代码示例
```jsx
// 旧写法：并发下会重复请求，render phase 有副作用
class ProfileOld extends React.Component {
  UNSAFE_componentWillReceiveProps(nextProps) {
    if (nextProps.userId !== this.props.userId) {
      this.setState({ userId: nextProps.userId });
      this.props.fetchUser(nextProps.userId);
    }
  }
  render() { return <div>{this.state.userId}</div>; }
}

// 新写法：纯派生 state + commit 阶段副作用
class ProfileNew extends React.Component {
  state = { userId: this.props.userId, profile: null };

  static getDerivedStateFromProps(props, state) {
    if (props.userId !== state.userId) return { userId: props.userId };
    return null; // 不更新时必须返回 null
  }

  componentDidUpdate(prevProps) {
    if (prevProps.userId !== this.props.userId) {
      this.props.fetchUser(this.props.userId); // 提交后只执行一次
    }
  }

  render() { return <div>{this.state.userId}</div>; }
}
```
```jsx
// 替代 componentWillUpdate：在 DOM 变更前读快照，保留滚动位置
class ChatList extends React.Component {
  getSnapshotBeforeUpdate() {
    if (!this.listRef) return null;
    return this.listRef.scrollHeight - this.listRef.scrollTop;
  }
  componentDidUpdate(prevProps, prevState, snapshot) {
    if (snapshot != null) this.listRef.scrollTop = this.listRef.scrollHeight - snapshot;
  }
  render() {
    return <div ref={r => (this.listRef = r)}>{this.props.messages.map(m => <p key={m.id}>{m.text}</p>)}</div>;
  }
}
```

### 面试加分点
- `getDerivedStateFromProps` 是 static、每次 render 前都会调用（包括 setState 引起的），在里面写 setState 或无条件返回新对象极易死循环。
- 派生 state 反模式：constructor 里根据 props 初始化又在 willReceiveProps 里同步，导致「props 与 state 两个真相源」；优先用完全受控组件或改 `key`。
- StrictMode 的双调用如何帮你定位 render phase 里的副作用。

---

## 8. 说说 React render 方法的原理？在什么时候会被触发？
### 一句话结论
**render 的职责是「根据 props/state 纯计算并返回该组件的 React 元素（UI 描述）」，不直接操作 DOM；它在初次挂载、自身 state 更新、父组件重渲染、Context 变化、外部 store 变化、key 改变以及强制更新时被触发。**

### 原理拆解
- **本质**：函数组件的 render 就是函数体执行，类组件是 `render()` 方法。JSX 经编译变成 `React.createElement` / `jsx()`，产出轻量的 React Element 描述对象（`$$typeof / type / key / ref / props`），此时既不碰 DOM，也还没执行子组件。
- **协调与提交分离**：Reconciler 拿新 Element 与 current Fiber 按 `type + key` 对比，决定复用/新增/删除，打上 flags，生成 workInProgress 树（双缓冲）；commit 阶段才由 react-dom 应用真实 DOM 变更。因此 render 必须是纯函数：无副作用、不操作 DOM、不发请求，因为并发下可中断/重入/丢弃，且 StrictMode 下会双调用。
- **触发时机**：① 初次挂载 / hydration；② `setState` / `useState` dispatch / `useReducer` / `forceUpdate`；③ 父组件重渲染——默认带着子组件全部重渲染（无论 props 是否变），除非 `React.memo` / `PureComponent` / `shouldComponentUpdate` 拦截；④ Context value 变化，所有消费该 context 的后代重渲染（会穿透 memo）；⑤ 祖先 `key` 变化导致整棵子树卸载重建；⑥ 并发特性：`startTransition`、Suspense 数据到达、`useSyncExternalStore` 外部 store 变化；⑦ React 18 自动批处理把多次更新合并为一次 render。
- **不触发/提前退出**：`Object.is` 判定 state 未变化时可 eagerState bailout；`React.memo` 浅比较命中可跳过。但注意父更新仍会让子组件「进入 render 流程」，只是被挡在执行前。
- **版本差异**：16 引入 Fiber 可中断 render；16/17 仅合成事件内批处理，18 `createRoot` 下所有来源都自动批处理，且 render 可被高优先级更新打断后重来。
- **权衡**：声明式重跑整棵子树换来了心智简单，代价是需要 `memo/useMemo/useCallback` 手动控制重渲染。

### 代码示例
```jsx
import { useState, memo } from 'react';

let childRenders = 0;
const Child = memo(function Child({ label }) {
  childRenders += 1;
  console.log('Child render 次数:', childRenders);
  return <span>{label}</span>;
});

function Parent() {
  const [count, setCount] = useState(0);
  console.log('Parent render');
  return (
    <div>
      <button onClick={() => {
        // React 18 自动批处理：三次 setState 合并为一次 render
        setCount(c => c + 1);
        setCount(c => c + 1);
        setCount(c => c + 1);
      }}>{count}</button>
      <Child label="固定文案" />
    </div>
  );
}
// Child 被 memo 且 props 未变 -> 不重渲染；去掉 memo 则每次父 render 都带着子重跑
```

### 面试加分点
- 追问：父组件 setState 但传给子组件的 props 没变，子组件会重新 render 吗？答：会进入 render 流程，除非 `React.memo` / `shouldComponentUpdate` 拦截，或子组件是以 `props.children` 形式传入且 element 引用未变。
- render phase 与 commit phase 的区别，以及为什么副作用只能放 commit 后的 `useEffect` / `componentDidMount`。
- `key` 改变导致整棵子树重建、React 18 的 eagerState bailout、以及 Context 变化为何能穿透 `React.memo`。

---

## 9. 说说 React 事件和原生事件的执行顺序
### 一句话结论
**整体是「原生捕获 → 根容器上的合成事件委托（React 17+ 挂 root、16 挂 document，内部再分合成捕获与合成冒泡两次派发）→ 原生冒泡」；同一真实节点上直接 `addEventListener` 的原生监听早于委托点触发的合成事件，混用时两类 `stopPropagation` 会互相截断。**

### 原理拆解
- **委托机制**：React 合成事件（SyntheticEvent）是跨浏览器包装，绝大多数事件不逐个绑在节点上，而是注册在单一根监听点。React 16 及之前委托到 `document`；React 17 起改为委托到 `createRoot` 传入的 `root container`（React 18 沿用），目的就是解决多版本 React 共存、嵌套应用、以及 Portal / 原生混用时事件被错误冒泡的问题。
- **一次点击的顺序**：真实 DOM 事件先走捕获（document → ... → target）、再冒泡（target → ... → document）。React 在 root 上同时挂 capture 与 bubble 两类 listener：捕获阶段经过 root 时沿 Fiber 树自顶向下执行 `onClickCapture` 等；冒泡阶段回到 root 时沿 Fiber 树自底向上执行 `onClick` 等。因此可记为「原生捕获 → 合成捕获 + 合成冒泡 → root 之上的原生冒泡」。精确顺序会受 root 在 DOM 树中的位置影响，这是 17 改挂 root 后比 16 更易被忽略的细节。
- **同一节点**：直接 `node.addEventListener('click', fn)` 在真实事件到达该节点时立即执行，而合成 onClick 要等事件回到 root 才派发，所以同节点原生监听先于合成事件。
- **stopPropagation 相互影响**：合成 `e.stopPropagation()` 只停止 React 沿 Fiber 收集 listener 的过程；而原生 `e.nativeEvent.stopPropagation()` / `stopImmediatePropagation()` 若发生在事件到达 root 之前（如原生捕获阶段），会让 root 收不到事件，导致所有 React 合成事件都不触发。反过来在合成事件里调 `e.nativeEvent.stopImmediatePropagation()` 可拦掉同一 root 上后续原生监听。
- **版本细节**：React 17 移除事件池（event pooling），不再需要 `e.persist()`；`onScroll` 等部分事件不委托、不冒泡；`e.target` 是真实 DOM target，`e.currentTarget` 由 React 派发时动态赋值。
- **权衡**：委托省内存、统一跨浏览器语义，代价是与 jQuery / 第三方原生库混用时顺序与阻断容易出 bug。

### 代码示例
```jsx
import { useEffect, useRef } from 'react';

function EventOrder() {
  const outer = useRef(null);

  useEffect(() => {
    const node = outer.current;
    const onNative = () => console.log('原生冒泡：绑在父 DOM 上的 addEventListener');
    node.addEventListener('click', onNative);
    return () => node.removeEventListener('click', onNative);
  }, []);

  return (
    <div
      ref={outer}
      onClickCapture={() => console.log('合成捕获：沿 Fiber 树自顶向下')}
      onClick={() => console.log('合成冒泡：沿 Fiber 树自底向上，父组件在这里')}
    >
      <button onClick={e => {
        console.log('合成冒泡：按钮先触发');
        // e.stopPropagation()          只拦 React 沿 Fiber 的派发链
        // e.nativeEvent.stopImmediatePropagation() 连同一 root 上的原生监听一起拦
      }}>点击</button>
    </div>
  );
}
// 点击：真实 DOM 捕获到 target -> 冒泡经过 root 时，React 一次派发整条 Fiber 链
// （按钮 onClick -> 父 div onClick）；绑在 #root 内父 div 上的原生监听按真实 DOM 冒泡路径触发。
```

### 面试加分点
- React 17 把事件委托从 `document` 移到 `root container` 的原因：多版本 React 共存、`e.stopPropagation` 不再意外阻断原生事件、Portal/嵌套应用行为更可预期。
- event pooling 在 17 被移除，`e.persist()` 成为历史；`e.target` 与 `e.currentTarget` 的区别。
- 混用 jQuery / 原生库时，为什么在原生捕获阶段 `stopPropagation` 会让整个 React 事件「失灵」。

---

## 10. 说说对受控组件和非受控组件的理解，以及应用场景？
### 一句话结论
**受控组件由 React state 作单一数据源（`value` + `onChange`）驱动，非受控组件由 DOM 自己保存状态、用 `ref` / `defaultValue` 在提交时读取；需要实时校验与联选用受控，追求简单、集成第三方 DOM 库、文件上传或超大表单性能用非受控。**

### 原理拆解
- **受控**：`value={state}` 且 `onChange={e => setState(...)}`，每次输入都触发 setState → 重渲染，React 完全掌握当前值。好处是可即时校验、格式化、联动禁用、动态改值、重置与条件提交、把值同步到 URL/全局 store。代价是每次按键都重渲染，超大表单有成本；且 `value` 不能是 `undefined`（否则退化为非受控并告警）。
- **非受控**：`defaultValue` / `defaultChecked` 只在挂载时生效，之后 DOM 自管状态；用 `ref.current.value` 或 `FormData` 在提交时一次性读取。`<input type="file">` 的 value 只读，只能非受控。
- **实现要点**：受控输入配 `name` 用统一 handler `setForm(f => ({...f, [e.target.name]: e.target.value}))`；传给子组件的 onChange 用 `useCallback` 保持引用稳定，避免 `React.memo` 失效；checkbox/radio 用 `checked` 而非 `value`，`<select>` 把 `value` 放在 select 上。
- **场景对照**：受控用于即时搜索、表单校验、密码强度、字段联动、可撤销/重置、动态表单；非受控用于文件上传、与 jQuery 插件/富文本/地图等第三方 DOM 库集成、一次提交无需实时反馈的简单表单、成千上万输入框的超大表格。
- **权衡与趋势**：官方总体推荐受控（可预测、单一数据源），但 React 19 的 `useActionState` / 表单 action 与 FormData 在回归服务端表单语义；实际项目常用 react-hook-form 这类「非受控 + 订阅式局部重渲染」的库兼顾性能与校验。常见坑还有中文输入法（IME composition）下 onChange 的处理。

### 代码示例
```jsx
import { useRef, useState } from 'react';

function Controlled() {
  const [form, setForm] = useState({ name: '', age: '' });
  const onChange = e => setForm(f => ({ ...f, [e.target.name]: e.target.value }));
  const valid = form.name.length >= 2;
  return (
    <form onSubmit={e => { e.preventDefault(); console.log(form); }}>
      <input name="name" value={form.name} onChange={onChange} />
      <input name="age" value={form.age} onChange={onChange} />
      {!valid && <span>姓名至少 2 个字</span>}
      <button disabled={!valid}>提交</button>
      <button type="button" onClick={() => setForm({ name: '', age: '' })}>重置</button>
    </form>
  );
}

function Uncontrolled() {
  const fileRef = useRef(null);
  return (
    <form onSubmit={e => {
      e.preventDefault();
      const data = new FormData(e.currentTarget);
      console.log(data.get('name'), fileRef.current.files[0]);
    }}>
      <input name="name" defaultValue="tom" />
      <input name="file" type="file" ref={fileRef} />
      <button>提交时一次性读取</button>
    </form>
  );
}
```

### 面试加分点
- 为什么 `value` 从有值变成 `undefined` 会报「A component is changing a controlled input to be uncontrolled」。
- 中文输入法下 `onChange` 与 `compositionstart/compositionend`（`e.nativeEvent.isComposing`）的处理，避免拼音过程中误校验。
- react-hook-form 用非受控却仍能做校验的原理（ref 注册 + 订阅式局部重渲染，而非全表单重渲染）。

---

## 11. 你在 React 项目中是如何使用 Redux 的？项目结构是如何划分的？
### 一句话结论
**现在基本用 Redux Toolkit + React-Redux Hooks，按「功能域（feature）」纵向切分目录，全局只一个 store，组件只通过 `useSelector` / `useDispatch` 访问，异步用 `createAsyncThunk`，服务端缓存优先交给 RTK Query。**

### 原理拆解
- **技术选型**：Redux Toolkit（RTK）是官方推荐，取代手写 action type 常量 / reducer switch / 手工 thunk 样板；React-Redux 用 `Provider` + `useSelector` / `useDispatch` / `useStore`，少用 `connect`。`configureStore` 默认内置 thunk 与开发期的不可变/可序列化检查。
- **目录两种流派**：按类型横向分（actions/ reducers/ selectors/ 各一个总目录）小项目直观，但一个功能要跳多个目录；按 feature 纵向分（`ducks` / 单文件 slice）把 reducer、actions、selectors、thunk 内聚在一个文件里，中大型协作更推荐。
- **典型结构**：`app/store.js`（configureStore）、`app/hooks.js`（类型化的 `useAppDispatch` / `useAppSelector`）、`features/<name>/<name>Slice.js` 与 `<name>Api.js`（RTK Query endpoints）、`components/`（通用展示组件）、`services/`（请求封装）。
- **划分原则（什么进 Redux）**：只放全局共享状态——登录态/权限、购物车、全局配置、跨路由数据。组件本地 UI 状态（弹窗开关、输入框、tab）留在 `useState`；服务端缓存数据优先 RTK Query（自带 loading/error/缓存/失效/重取），不要手工把接口响应同步进 slice，避免「服务端状态」与「客户端状态」混淆。
- **数据流与规范**：dispatch → middleware → reducer（Immer 草稿，内部仍生成不可变新 state）→ store 通知订阅 → `useSelector` 用 `===`/浅比较决定是否重渲染；派生计算用 `createSelector` 记忆化；异步用 thunk 的 `pending/fulfilled/rejected` 三段；TS 下从 store 反推 `RootState` / `AppDispatch`。
- **权衡**：Redux 样板多、学习成本高，但换来可预测、可回溯、DevTools 时间旅行与多人协作的一致性；小项目用 Context + useReducer 或 zustand 更轻。

### 代码示例
```js
// app/store.js
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from '../features/cart/cartSlice';
import authReducer from '../features/auth/authSlice';
export const store = configureStore({
  reducer: { auth: authReducer, cart: cartReducer },
});

// features/cart/cartSlice.js
import { createSlice, createAsyncThunk, createSelector } from '@reduxjs/toolkit';
export const fetchCart = createAsyncThunk('cart/fetch', async (uid) => {
  const res = await fetch('/api/cart?uid=' + uid);
  return res.json();
});
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [], status: 'idle' },
  reducers: {
    addItem(state, action) { state.items.push(action.payload); },
    clearCart(state) { state.items = []; },
  },
  extraReducers: builder => {
    builder.addCase(fetchCart.fulfilled, (state, action) => {
      state.items = action.payload;
      state.status = 'succeeded';
    });
  },
});
export const { addItem, clearCart } = cartSlice.actions;
export default cartSlice.reducer;
export const selectTotal = createSelector(
  [state => state.cart.items],
  items => items.reduce((sum, i) => sum + i.price, 0)
);
```
```jsx
// features/cart/Cart.jsx
import { useSelector, useDispatch } from 'react-redux';
import { addItem, fetchCart, selectTotal } from './cartSlice';

export default function Cart() {
  const dispatch = useDispatch();
  const items = useSelector(state => state.cart.items);
  const total = useSelector(selectTotal);
  return (
    <div>
      <button onClick={() => dispatch(fetchCart(1))}>加载</button>
      <button onClick={() => dispatch(addItem({ id: 1, price: 9 }))}>加一项</button>
      <p>共 {items.length} 项，合计 {total}</p>
    </div>
  );
}

// index.jsx: <Provider store={store}><App /></Provider>
```

### 面试加分点
- RTK 的 Immer 为什么能「直接改 state」却仍满足不可变（Proxy 草稿 + 结构共享 + autoFreeze）。
- `useSelector` 的引用相等陷阱：返回新对象/新数组会导致每个 action 都重渲染，需用 `createSelector` 或 `shallowEqual`。
- RTK Query 相比「把接口数据塞进 slice」解决了什么：请求去重、缓存与失效、轮询、乐观更新、自动 loading/error 状态。

---

## 12. 说说对 Redux 中间件的理解？常用的中间件有哪些？实现原理？
### 一句话结论
**中间件是插在 `dispatch` 到 `reducer` 之间、用柯里化函数组合包装 dispatch 的拦截增强层，专门承接 reducer 不能做的副作用、异步、日志、鉴权；常用 thunk / saga / logger 以及 RTK 内置的检查中间件。**

### 原理拆解
- **为什么需要**：reducer 必须纯同步，不能发请求、打日志、写 localStorage，但真实应用有异步与副作用。中间件把这些非纯逻辑从组件和 reducer 里挪到 dispatch 管道，让 reducer 保持可预测。
- **核心签名**：`store => next => action => { ...; const r = next(action); ...; return r; }`。`store` 提供 `getState` / `dispatch`；`next` 是链条中下一个 dispatch；返回 `next(action)` 的结果使 dispatch 的返回值可透传（thunk 派发后能拿到 Promise 就靠它）。
- **applyMiddleware 实现**：先用不含 dispatch 完整版的 `middlewareAPI` 注入每个中间件，得到 `next => action` 链，再用 `compose` 从右到左串联，最后用增强后的 dispatch 覆盖 `store.dispatch`，整体约十几行。关键在于注入的 `dispatch` 用闭包指向「增强后的 dispatch」，因此 thunk 里 `dispatch(...)` 会重走整条链（可递归派发、可被 logger 记录），而 `next` 只走当前之后的链，避免死循环。
- **常用中间件**：`redux-thunk`（action 可为函数 `(dispatch, getState) => {}`，拦截函数直接执行，RTK 默认启用，适合简单异步）；`redux-saga`（Generator + Effect，takeEvery/takeLatest、取消、竞态、重试，可测试性强但概念多）；`redux-observable` / `redux-promise`（RxJS 或自动把 Promise 展开成 pending/fulfilled/rejected）；`redux-logger`（开发期打印 action 前后 state）；RTK 默认还带 `immutableStateInvariant` / `serializableStateInvariant`（开发期检测误改与不可序列化值），RTK Query 自身也是一个管理缓存生命周期与订阅的中间件。
- **权衡**：thunk 简单但复杂流程易回调地狱与竞态；saga 强大但样板多；现代 RTK Query 已把「数据获取」这类副作用整体接管，很多场景不必再手写 thunk/saga。

### 代码示例
```js
const compose = (...fns) => fns.reduce((a, b) => (...args) => a(b(...args)));

// 1) 中间件签名：store => next => action
const logger = store => next => action => {
  const prev = store.getState();
  const result = next(action); // 只走「当前之后的链」
  console.log('prev', prev, 'action', action, 'next', store.getState());
  return result;               // 透传返回值
};

// 2) 极简 redux-thunk：action 是函数就执行，不再传给 reducer
const thunk = ({ dispatch, getState }) => next => action =>
  typeof action === 'function' ? action(dispatch, getState) : next(action);

// 3) applyMiddleware 骨架
function applyMiddleware(...middlewares) {
  return createStore => (reducer, preloadedState) => {
    const store = createStore(reducer, preloadedState);
    let dispatch = () => { throw new Error('dispatching while constructing'); };
    const api = {
      getState: store.getState,
      dispatch: (...args) => dispatch(...args), // 闭包：始终指向增强后的 dispatch
    };
    const chain = middlewares.map(m => m(api));
    dispatch = compose(...chain)(store.dispatch);
    return { ...store, dispatch };
  };
}

// 4) 使用：thunk 里再 dispatch，会重走整条链（再次经 thunk -> logger -> reducer）
const store = createStore(rootReducer, applyMiddleware(thunk, logger));
store.dispatch(async (dispatch, getState) => {
  dispatch({ type: 'FETCH_START' });
  const data = await fetch('/api/data').then(r => r.json());
  dispatch({ type: 'FETCH_OK', payload: data });
});
```

### 面试加分点
- `next(action)` 与 `dispatch(action)` 的区别（只走后续链 vs 重走整链），以及误用 `dispatch` 造成死循环的场景。
- 为什么注入的 `dispatch` 必须用闭包变量而不是 `store.dispatch`（因为 dispatch 会被增强覆盖）。
- `redux-thunk` 源码只有十几行，如何判断 action 是否为函数；RTK 默认启用它的原因。

---

## 13. 说说你对 Redux 的理解？其工作原理？
### 一句话结论
**Redux 是「单一 store + 只读 state + 纯 reducer + 显式 action」的可预测状态容器，核心是单向数据流：View dispatch action → reducer 算出新 state → store 通知订阅者 → View 按新 state 重渲染。**

### 原理拆解
- **三大原则**：单一数据源（整应用一棵 state 树）；state 只读（唯一修改方式是 dispatch action）；变更由纯函数 reducer 执行（无副作用、相同输入必得相同输出）。
- **核心角色**：`store` 暴露 `getState / dispatch / subscribe / replaceReducer`；`action` 是带 `type` 的普通对象（Flux Standard Action 约定 `payload/meta/error`）；`reducer` 是 `(state = init, action) => newState`，必须返回新引用，未知 action 返回原 state；`combineReducers` 按 key 把多个 reducer 组合成切片树，每次只让对应 slice 计算。
- **工作流程**：① `dispatch(action)` 先经 middleware；② root reducer 调 `combineReducers`，逐 slice 调子 reducer，未变化的 slice 返回原引用；③ 若 root state 引用变化则更新 `currentState` 并遍历 listeners；④ React-Redux 的订阅用 `useSyncExternalStore` 重新执行每个 `useSelector`，用 `===` / `shallowEqual` 比较，只有变化的组件才重渲染；⑤ 交互再 dispatch，形成闭环。
- **为什么可预测**：状态快照唯一、action 可序列化记录、DevTools 支持时间旅行/回放、reducer 易单测；代价是样板多、所有更新都要走 dispatch、大 state 树浅拷贝成本（靠结构共享与 Immer 缓解）。
- **与 React 的关系**：Redux 与框架无关（可配 Vue/纯 JS），React-Redux 是绑定层，用 Context 把 store 传下去避免逐层透传；它用 selector 精细订阅，弥补了裸 Context 「value 一变全部消费者重渲染」的短板。
- **生态演进**：2015 诞生 → 广泛用 thunk/saga → 2019 起 Redux Toolkit 成为官方推荐（`configureStore`、`createSlice` 用 Immer、`createAsyncThunk`、RTK Query），大幅减样板。注意区分「Redux 思想」与「RTK 实践」。适合中大型多人协作、需可回溯与复杂跨路由共享状态；本地 UI 状态与服务端缓存不必上 Redux。

### 代码示例
```js
// 手写极简 store，帮助理解原理
function createStore(reducer, preloadedState) {
  let state = preloadedState;
  const listeners = new Set();
  const getState = () => state;
  const subscribe = fn => { listeners.add(fn); return () => listeners.delete(fn); };
  const dispatch = action => {
    state = reducer(state, action); // 纯函数，返回新引用
    listeners.forEach(fn => fn());
    return action;
  };
  dispatch({ type: '@@INIT' });     // 初始化 state
  return { getState, dispatch, subscribe };
}

// combineReducers：按 key 切片，都没变则复用原引用
function combineReducers(reducers) {
  return (state = {}, action) => {
    const next = {};
    let changed = false;
    for (const key in reducers) {
      const prev = state[key];
      next[key] = reducers[key](prev, action);
      changed = changed || next[key] !== prev;
    }
    return changed ? next : state;
  };
}

const counter = (state = 0, action) =>
  action.type === 'INCREMENT' ? state + 1 : state;
const store = createStore(combineReducers({ counter }));
store.subscribe(() => console.log('state ->', store.getState()));
store.dispatch({ type: 'INCREMENT' }); // state -> { counter: 1 }
```
```jsx
// React-Redux 的本质：订阅 + selector 精细比较（React 18 useSyncExternalStore）
function useSelector(selector) {
  const store = useContext(ReduxContext);
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),
    () => selector(store.getState())
  );
}
```

### 面试加分点
- reducer 里直接 `state.push` 为什么 UI 不更新：引用未变，React-Redux 的 `===` 比较判定「没变化」，跳过重渲染。
- `combineReducers` 如何避免无关 slice 重算，以及未知 action 为什么要返回原 state（初始化与 `@@INIT` 依赖它）。
- Redux vs Context + useReducer（精细订阅 vs 全量消费者重渲染）；Redux 与 Flux 的区别（单一 store / 无 Dispatcher）。

---

## 14. 说说你对 immutable 的理解？如何应用在 react 项目中？
### 一句话结论
**Immutable 指状态创建后不可被修改、更新时返回新对象并复用未变部分的引用（结构共享）；React 依赖引用相等判断「是否变化」，因此不可变更新是正确渲染、memo、时间旅行与并发安全的基础。**

### 原理拆解
- **为什么 React 需要**：React、React-Redux、zustand 都用 `Object.is` / `===` 做浅比较决定是否更新；若直接 `obj.a = 1` 后传同一个引用，比较结果为「相等」，UI 不更新，这是最常见的 bug 来源。
- **手工写法**：对象 `{...prev, a: 1}`、数组 `[...prev, x]` / `map` / `filter` / `slice` / `concat`；嵌套要逐层展开。所谓结构共享是「只复制从根到变更节点的路径，其余分支引用复用」，不是把整棵树深拷贝一遍。
- **工具选型**：`Immer` 用 Proxy 记录草稿上的写操作，让你写 `draft.todos.push(x)`，产出仍是不可变新 state（RTK / zustand / use-immer 内置，带 autoFreeze 防误改）；`Immutable.js`（Map/List/trie）功能强、有值相等 `is()`，但数据变成非原生对象、与 TS/解构/生态互操作差、调试不直观，新项目已少用；`Object.freeze` 只是浅冻结，`structuredClone`/`JSON.parse(JSON.stringify(x))` 是深拷贝，会丢 `undefined`/Date/函数/循环引用并破坏结构共享，属于反模式。
- **在 React 中的落点**：① `useState/useReducer` 更新对象数组必须返回新引用；② `React.memo` / `PureComponent` / `useMemo` / `useCallback` 依赖引用稳定，避免每次渲染新建对象/函数导致 memo 失效；③ `useEffect` 依赖数组里放稳定字段或引用，避免无限循环；④ Redux reducer 必须返回新 state（RTK/Immer 自动保证）；⑤ 列表 `key` 用稳定 id；⑥ 并发渲染下 render phase 必须无副作用，不可变数据让「丢弃重跑」安全；⑦ 撤销重做 / DevTools 回放依赖历史快照不被篡改。
- **权衡**：不可变换来可预测与易调试，代价是拷贝开销与心智负担；用 Immer 在开发期写「可变语法」、生产期产出不可变结果，是当前甜点方案。

### 代码示例
```jsx
import { useState } from 'react';
import { produce } from 'immer';

// 反模式：原地修改，引用不变，setState 用 Object.is 判等后直接跳过渲染
function Bad() {
  const [user, setUser] = useState({ name: 'tom', tags: ['a'] });
  const addTag = () => {
    user.tags.push('b');
    setUser(user); // 同一引用，UI 不会更新
  };
  return <button onClick={addTag}>{user.tags.join(',')}</button>;
}

// 手工不可变：逐层展开，只复制变更路径，profile 引用被复用（结构共享）
function GoodManual() {
  const [user, setUser] = useState({ name: 'tom', tags: ['a'], profile: { city: 'sz' } });
  const addTag = () => setUser(u => ({ ...u, tags: [...u.tags, 'b'] }));
  return <button onClick={addTag}>{user.tags.join(',')}</button>;
}

// Immer：写起来像可变，产出仍是不可变新 state
function GoodImmer() {
  const [user, setUser] = useState({ name: 'tom', tags: ['a'] });
  const addTag = () => setUser(produce(draft => { draft.tags.push('b'); }));
  return <button onClick={addTag}>{user.tags.join(',')}</button>;
}
```

### 面试加分点
- 浅拷贝是不是把整棵树复制一遍？答：不是，结构共享只复制变更路径，未变分支引用复用。
- Immer 的 `autoFreeze` 如何帮你在开发期发现「reducer 之外修改 state」。
- 为什么 `JSON.parse(JSON.stringify(state))` 做不可变更新是反模式（丢类型、破坏结构共享、性能差）。

---

## 15. 说说 React jsx 转换成真实 DOM 过程？
### 一句话结论
**JSX 编译成 `createElement` / `jsx()` 调用生成 React Element 描述对象，再经 render/reconciliation 构造成 Fiber 树并 diff 打标记，最后在 commit 阶段由 react-dom 调用 DOM API 创建/更新真实节点并挂载。**

### 原理拆解
- **编译期（JSX 不是合法 JS）**：React 17 前的经典运行时把 `<div className="a"><span>hi</span></div>` 编译成 `React.createElement('div', {className:'a'}, React.createElement('span', null, 'hi'))`，所以每个文件必须 `import React`；React 17+ 的自动运行时（`react-jsx`）改为从 `react/jsx-runtime` 引入 `jsx` / `jsxs`，不再需要手写 import。
- **createElement 产出**：抽出 `key`/`ref`、处理 `defaultProps`、把 children 挂到 `props.children`，返回普通对象 `{ $$typeof: Symbol(react.element), type, key, ref, props, _owner }`。此时没有任何 DOM，也还没执行子组件函数，只是「描述」；`$$typeof` 用于防止服务端来的普通对象伪装成 element（XSS 防护）。
- **挂载入口**：`createRoot(container).render(element)` → `scheduleUpdateOnFiber` → 进入 workLoop。
- **协调（render phase，可中断）**：自顶向下为 Element 创建/复用 Fiber 节点（双缓冲 current ↔ workInProgress），执行组件函数/类 render 拿到子 Element，按 `type + key` diff：type 相同复用、不同则删除重建、列表用 key 匹配移动；给需变更的 Fiber 打 flags（Placement/Update/Deletion）。此阶段只算「要改什么」，不碰 DOM。
- **提交（commit phase，不可中断、同步）**：before mutation（`getSnapshotBeforeUpdate`、读 layout）→ mutation（react-dom 的 HostConfig 调 `document.createElement` / `appendChild` / `setAttribute` / `removeChild`、处理 ref 解绑）→ layout（`componentDidMount` / `useLayoutEffect` / 绑定 ref）→ 浏览器绘制 → 异步执行 `useEffect`。
- **SSR 分支**：同一套 Element 由 `react-dom/server` 输出 HTML 字符串/流，客户端 `hydrateRoot` 不重建 DOM、只复用并挂事件；不一致会降级重渲染该子树。
- **版本差异**：16 Fiber 化（可中断）、17 自动 JSX 运行时、18 `createRoot` 并发 + 流式 SSR + 自动批处理。Element → Fiber 两层抽象把「声明式描述」与「可中断调度 / 宿主渲染」解耦。

### 代码示例
```jsx
// 源码
const el = <div id="box" className="a"><span>hi</span></div>;

// React 17 前（经典运行时）编译结果：
// const el = React.createElement('div', { id: 'box', className: 'a' },
//   React.createElement('span', null, 'hi'));

// React 17+（react-jsx 自动运行时）编译结果：
// import { jsx as _jsx, jsxs as _jsxs } from 'react/jsx-runtime';
// const el = _jsxs('div', { id: 'box', className: 'a',
//   children: _jsx('span', { children: 'hi' }) });

// createElement 产出的只是描述对象，还没碰 DOM
console.log(el);
// { $$typeof: Symbol(react.element), type: 'div', key: null, ref: null,
//   props: { id: 'box', className: 'a', children: { type: 'span', props: { children: 'hi' } } } }
```
```js
// 极简示意：把 Element 递归翻译成真实 DOM
// 真实 react-dom 还要经过 Fiber(workInProgress) + diff(flags) + commit
function mount(element, container) {
  const node = typeof element.type === 'string'
    ? document.createElement(element.type)
    : document.createDocumentFragment(); // 函数组件需先执行拿到子 Element

  Object.keys(element.props).forEach(key => {
    if (key === 'children') return;
    node.setAttribute(key === 'className' ? 'class' : key, element.props[key]);
  });

  [].concat(element.props.children || []).forEach(child => {
    if (child == null || typeof child === 'boolean') return;
    if (typeof child === 'object') mount(child, node);
    else node.appendChild(document.createTextNode(String(child)));
  });

  container.appendChild(node);
  return node;
}
mount(el, document.getElementById('root'));
```

### 面试加分点
- `key` 为什么不要用数组下标：diff 按 key 复用节点，index 在插入/排序后会错位，导致状态串位与性能下降。
- render phase 与 commit phase 分离的意义：并发可中断、副作用只放 commit；Element 不等于 Fiber 也不等于 DOM 实例。
- `$$typeof` 的防注入作用、`jsx-runtime` 自动引入，以及为什么 `children` 是 props 的一个普通字段。

---

## 16. 说说你在 React 项目是如何捕获错误的？
### 一句话结论
**分层兜底：组件渲染/生命周期错误用 Error Boundary（`getDerivedStateFromError` / `componentDidCatch` 或 react-error-boundary），事件与异步错误用 try-catch + 全局 `error` / `unhandledrejection`，再接监控平台做上报与降级 UI。**

### 原理拆解
- **边界能捕什么**：其子树在 render、生命周期、构造函数里抛出的同步错误（含后代组件）。**不能捕**：事件处理函数、异步代码（setTimeout/Promise/fetch）、SSR、以及边界自身抛出的错误——因为这些不在 React 的 render/commit 调用栈里，React 无法用 try-catch 包住。
- **实现**：必须是 class 组件。`static getDerivedStateFromError(error)` 在 render phase 返回降级 state（纯、无副作用，只决定「显示什么」）；`componentDidCatch(error, info)` 在 commit 后调用，含 `componentStack`，用来上报日志。React 16 起引入，此前出错会整棵树卸载。
- **边界粒度**：不要只放一个顶层（一处崩就整页白屏），应按路由 / 功能模块 / 独立卡片分级包裹；`react-error-boundary` 提供 `FallbackComponent`、`onReset`、`resetKeys`、`useErrorBoundary` 的 `showBoundary`，让函数组件也能把异步错误交给边界。
- **React 18**：未被捕获的错误在 `createRoot` 下仍会卸载整棵树（避免展示不一致的半成品 UI）；18.3+/19 提供根级 `onUncaughtError` / `onRecoverableError` 上报 hydration 与渲染可恢复错误，开发期有红屏 overlay。
- **边界之外**：业务代码 try-catch、async 用 `.catch`、Promise 全局 `unhandledrejection`、同步 `window.error`、资源加载用捕获阶段监听；接口错误在请求拦截器统一处理（401/5xx）配 toast/重试；微前端子应用 + 主应用双兜底。
- **上报与体验**：接 Sentry / 自建监控，上报 message、stack、componentStack、React 版本、路由、用户、`error.cause`、breadcrumb，配 sourcemap 还原压缩堆栈；降级 UI 带重试按钮，关键表单本地缓存防丢失。边界是最后防线，不是替代参数校验。

### 代码示例
```jsx
import React from 'react';

class ErrorBoundary extends React.Component {
  state = { error: null };

  // render phase：纯函数，只负责返回降级 state
  static getDerivedStateFromError(error) { return { error }; }

  // commit phase：可写副作用，做上报
  componentDidCatch(error, info) {
    reportToSentry(error, { componentStack: info.componentStack });
  }

  render() {
    if (this.state.error) {
      return <button onClick={() => this.setState({ error: null })}>出错了，点此重试</button>;
    }
    return this.props.children;
  }
}

function reportToSentry(error, extra) {
  // 真实项目接 Sentry / 自建监控，带 sourcemap、路由、用户、breadcrumb
  console.error('captured', error, extra);
}

// 按功能/路由分级包裹，避免一处崩溃整页白屏
function App() {
  return (
    <ErrorBoundary>
      <Header />
      <ErrorBoundary><RouteA /></ErrorBoundary>
      <ErrorBoundary><RouteB /></ErrorBoundary>
    </ErrorBoundary>
  );
}
```
```jsx
// 事件 / 异步错误：边界抓不到，需手动交给边界 + 全局兜底
import { useErrorBoundary } from 'react-error-boundary';

function SaveButton() {
  const { showBoundary } = useErrorBoundary();
  async function onClick() {
    try { await save(); }
    catch (e) { showBoundary(e); } // 手动把异步错误交给最近的边界
  }
  return <button onClick={onClick}>保存</button>;
}

window.addEventListener('error', e => reportToSentry(e.error || e.message));
window.addEventListener('unhandledrejection', e => reportToSentry(e.reason));
```

### 面试加分点
- 为什么事件处理函数里的错误 Error Boundary 抓不到，怎么处理（try-catch 或 `useErrorBoundary` 的 `showBoundary`）。
- `getDerivedStateFromError` 与 `componentDidCatch` 的阶段差异（render vs commit），为什么前者不能写 setState 副作用。
- React 18 根级 `onUncaughtError` / `onRecoverableError` 与 hydration 错误上报，以及 StrictMode 双调用如何提前暴露副作用错误。

---

## 17. 说说 React 服务端渲染怎么做？原理是什么？
### 一句话结论
**SSR 是在服务端把 React 组件树渲染成 HTML 字符串/流直接返回以加速首屏并利于 SEO，再在客户端用 `hydrateRoot` 复用这份 DOM、绑定事件完成「激活（hydration）」；核心是同构代码 + 双端渲染 + 状态注入。**

### 原理拆解
- **完整流程**：① 请求到 Node 服务（Express/Nest 或 Next.js/Remix），按 URL 匹配路由与组件；② 服务端预取数据（await 接口/DB），用 `react-dom/server` 的 `renderToString` 或 React 18 `renderToPipeableStream` 把组件树输出为 HTML；③ 把 HTML 塞进模板，并把初始 state 序列化注入 `window.__INITIAL_STATE__`（必须转义 `<` 防 XSS），插入客户端 bundle 与样式；④ 浏览器立刻解析显示首屏（FCP 快、爬虫可读），但此时不可交互；⑤ 下载执行客户端 JS，`hydrateRoot(container, <App />)` 不重建 DOM，只按服务端结构生成 Fiber 树与现有节点比对复用、绑定事件委托与 ref、执行 `useLayoutEffect`/`useEffect`，接管交互；⑥ 之后进入 CSR，路由跳转都在客户端完成。
- **同构约束**：服务端没有 DOM、`window`、`useEffect`、`componentDidMount` 都不执行（render 只跑到生成 HTML 这一步），组件必须能在双端运行，浏览器 API 要放到 `useEffect` 或环境判断里。
- **hydration 一致性**：要求服务端与客户端首次渲染结果一致，否则报 mismatch 并降级为客户端重渲染该子树。常见坑：随机数、`Date.now()`、直接读 `window`、双端初始 state 不同步、非法 HTML 嵌套；React 18 的 `useId` 可生成双端稳定 id。
- **React 18 增强**：流式 SSR + Selective Hydration——用 `<Suspense>` 把页面分块，shell（含 fallback）先发出、慢数据就绪后补发 HTML 与脚本，并可优先 hydrate 用户正在交互的区域，解决传统 SSR「全有或全无」与 TTFB 阻塞。
- **权衡**：优点是首屏快（弱网/低端机尤甚）、SEO 友好、社交卡片可抓；缺点是服务端 CPU/内存压力、TTFB 变长、需 Node 运维、同构与数据预取/水合逻辑复杂、TTI 未必更快。
- **演进**：Next.js App Router 的 RSC（服务端组件）把组件本身留在服务端、只下发 RSC Payload，进一步减少客户端 JS；SSG/ISR 静态化；强交互后台类应用纯 CSR 往往更划算。

### 代码示例
```jsx
// server.jsx（Node + Express）
import express from 'express';
import { renderToString } from 'react-dom/server';
import App from './App';

const app = express();

app.get('*', async (req, res) => {
  const initialState = await fetchInitialData(req.url); // 服务端预取
  const html = renderToString(<App initialState={initialState} />);
  const state = JSON.stringify(initialState).replace(/</g, '\\u003c'); // 防 XSS
  res.send(`<!doctype html>
    <html><body>
      <div id="root">${html}</div>
      <script>window.__INITIAL_STATE__ = ${state};</script>
      <script src="/client.js"></script>
    </body></html>`);
});

app.listen(3000);
```
```jsx
// client.jsx：复用服务端已输出的 DOM，只绑定事件 / effect
import { hydrateRoot } from 'react-dom/client';
import App from './App';

hydrateRoot(
  document.getElementById('root'),
  <App initialState={window.__INITIAL_STATE__} />
);
```
```jsx
// React 18 流式 SSR + Suspense 分块（Selective Hydration）
import { renderToPipeableStream } from 'react-dom/server';

app.get('*', (req, res) => {
  const stream = renderToPipeableStream(<App />, {
    bootstrapScripts: ['/client.js'],
    onShellReady() {
      res.statusCode = 200;
      stream.pipe(res); // shell 先发出，慢数据后续补发
    },
    onError(err) { console.error('SSR error', err); },
  });
});
```

### 面试加分点
- hydration mismatch 的常见原因与排查：双端初始 state 不同步、随机数/时间、`window` 判断、`useId` 以及 `suppressHydrationWarning` 的适用边界（只抑制文本差异、不解决结构问题）。
- SSR 期间哪些生命周期/Hooks 不执行（`componentDidMount`、`useEffect`、ref 回调、事件绑定），为什么。
- React 18 流式 SSR + Selective Hydration 与 RSC 解决的传统 SSR 痛点：全有或全无、水合阻塞交互、客户端 JS 体积过大。

---

## 18. React Fiber 是如何实现更新过程可控？
### 一句话结论
**Fiber 把「递归不可中断」的栈式协调改写成基于链表、可切片、可中断、可恢复、可排优先级的工作单元循环，使 React 能自主决定一次更新做多少、先做谁、何时把主线程让给浏览器。**
### 原理拆解
- **旧架构的不可控**：React 15 及以前用 Stack Reconciler，diff 从根节点一路递归到叶子，调用栈深且无法中途暂停；组件树一大就长时间霸占主线程，超过 16.6ms 帧预算即掉帧、输入无响应。
- **Fiber 节点与链表**：每个组件/元素对应一个 Fiber，靠 `child`（首子）、`sibling`（下一兄弟）、`return`（父）三个指针连成链表树，把递归变成可迭代的 workLoop 循环，随时能记住「当前处理到哪个节点」这一断点。
- **双缓冲**：`current`（已提交、对应屏幕）与 `workInProgress`（内存中构建）两棵树通过 `alternate` 互指；所有计算在 workInProgress 上进行，构建完一次性切换指针，用户永远看不到半成品 UI。
- **两阶段拆分**：render 阶段跑 `beginWork`（向下递、生成子 Fiber、打 flags 标记）与 `completeWork`（向上归、创建 DOM、收集 effect list），纯计算、可中断、可丢弃重来；commit 阶段做 DOM 变更、执行生命周期与 layout effect，必须同步不可中断，否则 DOM 处于不一致状态。
- **让出与恢复**：每个工作单元结束经 Scheduler 的 `shouldYield()` 检查，超过约 5ms 帧预算或有高优任务到来就保存现场、交还主线程，下一帧从断点续跑，即时间切片。
- **Lane 优先级（React 18）**：用 31 位 Lane 位掩码区分 SyncLane、InputContinuousLane、DefaultLane、TransitionLane、IdleLane 等；高优更新可打断低优渲染，被中断的低优任务保留结果、之后复用或重做，而非简单丢弃。
- **「可控」的边界**：体现在可中断/恢复、可排优先级、可并发多棵树、可丢弃过期任务；注意这不是让单次渲染变快（总计算量甚至略增），而是把「调度权」从浏览器手里拿回 React 手里。

### 代码示例
```jsx
import { useState, useTransition } from 'react';

// 概念示意：可中断的 work loop（用桩函数补全，展示「让出 + 断点恢复」思想，非 React 源码）
let nextUnitOfWork = null;                              // 当前待处理的 Fiber，即断点
function performUnitOfWork(fiber) { return fiber.next || null; } // 桩：返回下一个单元
function commitRoot() { /* 一次性把 workInProgress 切换为 current 并提交 DOM */ }
function workLoop(deadline) {
  let shouldYield = false;
  while (nextUnitOfWork && !shouldYield) {
    nextUnitOfWork = performUnitOfWork(nextUnitOfWork); // beginWork/completeWork
    shouldYield = deadline.timeRemaining() < 1;          // 帧预算耗尽就让出
  }
  if (nextUnitOfWork) requestIdleCallback(workLoop);      // 下一帧从断点继续
  else commitRoot();                                      // 全部算完，一次性提交
}
// 真实 React 用自研 Scheduler + MessageChannel 而非 requestIdleCallback

// React 18 可运行侧：用 startTransition 把大列表更新标为低优，输入保持可控响应
function FilterableList({ items }) {
  const [query, setQuery] = useState('');
  const [deferredQuery, setDeferredQuery] = useState('');
  const [isPending, startTransition] = useTransition();
  const onChange = (e) => {
    const v = e.target.value;
    setQuery(v);                                   // 高优：输入框立即回显
    startTransition(() => setDeferredQuery(v));    // 低优：大列表过滤可被输入打断
  };
  const visible = items.filter((i) => i.includes(deferredQuery));
  return (<>
    <input value={query} onChange={onChange} />
    {isPending && <span>updating...</span>}
    <ul>{visible.map((i) => <li key={i}>{i}</li>)}</ul>
  </>);
}
```

### 面试加分点
- 追问：为什么 render 阶段可中断、commit 阶段不可中断？（render 是纯计算、无副作用、可丢弃重做；commit 会产生真实 DOM 变更与副作用，必须一气呵成，否则 UI 不一致）
- 易错：把"可控"答成"diff 算法变快"；实际总计算量几乎不变，飞跃在调度权与响应性，不在单次耗时。
- 追问：Lane 相比 React 17 的 expirationTime 好在哪？（位掩码能表达「优先级区间/批次」与多优先级叠加，expirationTime 只是单一到期时间，无法优雅处理高低优交错的批量更新与饥饿问题）

---

## 19. Fiber 为什么是 React 性能的一个飞跃？
### 一句话结论
**它把"一次递归 diff 霸占主线程到结束"变成"可中断、可恢复、按优先级调度、可并发"的增量渲染，飞跃体现在高负载下的交互响应与掉帧控制，而非单次渲染耗时下降。**
### 原理拆解
- **旧痛点**：Stack Reconciler 同步递归，大组件树 diff 动辄几十上百毫秒，超过一帧预算，浏览器既无法绘制也无法响应点击/输入，出现明显卡顿与输入延迟。
- **时间切片**：Fiber 把协调拆成一个个工作单元，每处理完一个就问 Scheduler `shouldYield()`，超时（约 5ms）即让出主线程给绘制与事件，剩余下一帧续做，长任务被切成小片，主线程不再被独占。
- **优先级调度**：用户输入、动画走 Sync/Continuous 高优 lane 立即执行，列表过滤、路由切换走 Transition 低优 lane，可被高优打断后搁置、空闲再续，保证"关键交互不必等长渲染"。
- **并发特性的地基**：正因为更新可中断、可丢弃、可在内存里维护多棵 workInProgress 树，React 18 才能落地 useTransition、useDeferredValue、Suspense、流式 SSR、选择性 hydration、Offscreen；这些在 Stack Reconciler 上根本无法实现，是架构级红利。
- **双缓冲保一致**：current/workInProgress 指针切换让用户永远看到完整的一帧，避免渲染到一半的 DOM 被提交。
- **权衡与澄清**：Fiber 增加了链表节点内存、调度与"重做"开销，单次渲染纯计算总量甚至略增；所谓"性能飞跃"是体感性能/响应性的飞跃——同硬件下高负载仍可交互、少掉帧。把它答成"虚拟 DOM diff 变快/复杂度降低"是典型误解。

### 代码示例
```jsx
// 同第 18 题的调度机制；这里用 useDeferredValue 看「体感」差异：输入始终跟手，重列表延后渲染
import { useState, useDeferredValue, memo } from 'react';
const HeavyList = memo(function HeavyList({ keyword }) {
  const rows = Array.from({ length: 5000 }, (_, i) => keyword + ' - ' + i);
  return <ul>{rows.map((r) => <li key={r}>{r}</li>)}</ul>;
});
function App() {
  const [text, setText] = useState('');
  const deferred = useDeferredValue(text);   // 低优：列表用稍旧的值先顶住，输入不被拖慢
  const stale = text !== deferred;
  return (<>
    <input value={text} onChange={(e) => setText(e.target.value)} />
    <div style={{ opacity: stale ? 0.5 : 1 }}><HeavyList keyword={deferred} /></div>
  </>);
}
```

### 面试加分点
- 易错：飞跃不是"算法复杂度降低"，而是调度模型变化；不要答成 Virtual DOM diff 优化。
- 追问：时间切片为何自研 Scheduler 用 MessageChannel/postMessage 而非 requestIdleCallback？（rIC 触发频率与优先级不可控、易被饿死；宏任务让出能让浏览器有机会绘制，也不被微任务队列卡住）
- 追问：可中断渲染为什么要求 render 阶段纯函数、无副作用？（可能被多次执行或丢弃重来，副作用会重复/错乱，这正是废弃 componentWill* 生命周期的根因，见第 22 题）

---

## 20. setState 是同步，还是异步的？
### 一句话结论
**setState 既非单纯同步也非真正异步，本质是「批量更新 + 延迟计算 + 延迟提交」：调用后不会立刻读到新值，是否立即刷新取决于调用所在上下文与 React 版本。**
### 原理拆解
- **机制**：setState 把更新（对象或 updater 函数）放进 fiber 的更新队列，并调度一次渲染；state 的真正计算在后续 render 阶段、DOM 更新在 commit 阶段完成，因此同一函数里连读 `this.state`/闭包变量仍是旧值。
- **React 18 之前（legacy ReactDOM.render）**：仅在合成事件、生命周期等 React 管理的上下文里批处理，多个 setState 合并为一次渲染，表现为"异步"；而在 setTimeout、Promise.then、原生 addEventListener 回调中脱离了 batch 上下文，每个 setState 都同步触发一次渲染、能立刻读到新值，表现为"同步"。这是最常考的版本坑。
- **React 18（createRoot）**：引入自动批处理（Automatic Batching），所有场景统一批处理——无论 setTimeout、Promise、原生事件还是 await 之后，多个 setState 都合并为一次渲染，行为彻底统一。
- **如何拿到新值**：①函数式更新 `setCount(c => c + 1)` 基于队列最新值计算，不依赖外部旧闭包；②类组件用 `setState(updater, callback)` 第二参或 componentDidUpdate；③函数组件用 useEffect 监听该 state；④强制同步刷新用 flushSync（逃生舱，慎用）。
- **为何这样设计**：批处理减少 render/commit 次数；延迟计算让 React 有机会合并、去重、按优先级调度；同时保证单次渲染内 state 一致，避免"半新半旧"的撕裂（tearing）。
- **澄清"异步"**：setState 本身是同步入队的普通函数，并不返回 Promise；"异步"只是对"拿不到即时结果、批量延迟提交"这一现象的描述。

### 代码示例
```jsx
import { useState } from 'react';
import { flushSync } from 'react-dom';
function Demo() {
  const [count, setCount] = useState(0);
  const batch = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);        // 自动批处理：基于同一旧值，合计只 +1
    console.log('after batch:', count); // 旧值，不是 3
  };
  const functional = () => {
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);     // 函数式：累计 +3
  };
  const urgent = () => {
    flushSync(() => setCount((c) => c + 1)); // 逃生舱：强制同步 commit
    console.log('DOM now:', document.querySelector('#val')?.textContent);
  };
  return (
    <div>
      <span id="val">{count}</span>
      <button onClick={batch}>batch</button>
      <button onClick={functional}>+3</button>
      <button onClick={urgent}>flushSync</button>
    </div>
  );
}
```

### 面试加分点
- 追问：React 18 里 setTimeout / await 之后的 setState 表现？（同样自动批处理，回调里读 state 仍是旧值；React 17 这些场景是同步多次渲染）
- 易错：`setCount(count + 1)` 连写三次只加 1，改函数式才加 3；类组件同理用 updater。
- 追问：flushSync 的代价？（绕过并发与批处理、强制同步渲染，滥用会抵消 Fiber 的响应性收益，仅用于必须同步读 DOM 的少数场景）

---

## 21. 简述下 React 的事件代理机制？
### 一句话结论
**React 不把事件逐个绑到真实 DOM 节点，而是在根容器上统一注册少量监听器，通过自研的合成事件（SyntheticEvent）系统做事件委派、沿 Fiber 链路派发与跨浏览器兼容。**
### 原理拆解
- **事件委派**：所有事件在顶层用一个（或少数）监听器统一捕获，DOM 事件触发后，React 依据 event.target 沿 Fiber 树向上收集对应的 onClick 等回调，按捕获到冒泡顺序构造合成事件并依次派发。好处是节点再多也只挂少量监听器、省内存，动态增删节点无需反复绑定解绑，且统一抹平浏览器差异。
- **SyntheticEvent**：对原生事件的跨浏览器包装，接口与原生一致（preventDefault / stopPropagation / target），并可用 nativeEvent 取回原生对象。
- **版本差异（重点）**：React 16 及以前委托到 document，且有「事件池」——SyntheticEvent 对象被复用、回调结束后属性被清空，异步里读 e.target 会失效，需 e.persist()；React 17 把委托点从 document 下移到 createRoot 的根容器，解决多版本 React 共存、portal 冒泡到 document 造成串台与 stopPropagation 语义异常，并移除了事件池，异步访问 event 不再需要 persist；React 18 延续 17 模型，与并发渲染、自动批处理协同。
- **捕获与冒泡**：支持 onClickCapture 等捕获阶段回调；由于监听点在根，React 的"冒泡"是自己沿 Fiber 链路模拟出来的，stopPropagation 同时作用于合成与原生。
- **与原生混用的坑**：addEventListener 注册的原生监听器按 DOM 路径先于合成事件执行，若在原生层 stopPropagation 会阻断事件到达根容器，React 合成事件就收不到；nativeEvent.stopImmediatePropagation 影响更直接。
- **权衡**：委派省内存但多一层派发与兼容开销；根容器委托下，portal 或手动插入的原生节点要特别留意冒泡路径。

### 代码示例
```jsx
import { useEffect, useRef } from 'react';
function EventDemo() {
  const btn = useRef(null);
  useEffect(() => {
    // 原生监听器：按 DOM 路径先于 React 合成事件执行
    const onNative = () => console.log('native (DOM path first)');
    btn.current.addEventListener('click', onNative);
    return () => btn.current.removeEventListener('click', onNative); // 清理，避免泄漏
  }, []);
  const onCapture = () => console.log('react capture');
  const onBubble = (e) => {
    // React 17+ 无事件池：异步里仍可安全访问 e.target（16 需 e.persist()）
    setTimeout(() => console.log('async target:', e.target?.tagName));
    console.log('react bubble');
  };
  return (
    <div onClickCapture={onCapture}>
      <button ref={btn} onClick={onBubble}>click me</button>
    </div>
  );
}
```

### 面试加分点
- 追问：React 17 为何把委托点从 document 改到 root？（多 React 版本共存、避免事件冒泡到 document 串台、修复 stopPropagation 与 portal 语义）
- 易错：React 16 异步里读 e.target 为 null，需 e.persist()；17+ 已移除事件池，别再画蛇添足。
- 追问：合成事件与原生事件执行顺序？（原生捕获/目标/冒泡按 DOM 路径先跑，合成事件在根容器的模拟冒泡阶段派发；混用时原生层 stopPropagation 会让 React 收不到事件）

---

## 22. 简述下 React 的生命周期？每个生命周期都做了什么？
### 一句话结论
**类组件生命周期分挂载、更新、卸载三阶段；React 16.3 起废弃三个不安全的 componentWill*、引入 getDerivedStateFromProps / getSnapshotBeforeUpdate，根因是并发渲染下 render 阶段可能被执行或中断多次，带副作用的旧钩子会被重复触发。**
### 原理拆解
- **挂载 Mount**：constructor（初始化 state、绑定方法）→ static getDerivedStateFromProps(props, state)（由 props 派生 state，返回对象或 null，替代 willReceiveProps，必须纯）→ render（产出虚拟 DOM，必须纯）→ componentDidMount（DOM 已就绪，发起请求/订阅/定时器/操作 DOM）。
- **更新 Update**：props/state 变化或 forceUpdate 触发 → getDerivedStateFromProps → shouldComponentUpdate(nextProps, nextState)（返回 false 跳过渲染，是 PureComponent/React.memo 的底层）→ render → getSnapshotBeforeUpdate(prevProps, prevState)（commit 前 DOM 未变时读取滚动位置等快照，返回值交给 didUpdate）→ componentDidUpdate(prevProps, prevState, snapshot)（DOM 已更新，基于新 DOM 操作/请求；在此 setState 必须加条件，否则死循环）。
- **卸载 Unmount**：componentWillUnmount（清定时器、取消请求、解绑订阅、移除监听，防内存泄漏）。
- **错误边界**：static getDerivedStateFromError（渲染降级 UI）+ componentDidCatch（上报日志），目前只能类组件实现。
- **废弃与更名**：16.3 把 componentWillMount、componentWillReceiveProps、componentWillUpdate 标 UNSAFE_ 前缀，17 起仅保留 UNSAFE_ 形式；它们处于 render 阶段，Fiber 并发下可中断/重入/丢弃，里面的副作用与 setState 会重复或错乱。替代者 getDerivedStateFromProps（静态纯函数）与 getSnapshotBeforeUpdate（commit 前、只执行一次）正是为此设计。
- **Hooks 映射**：useState/useReducer 对应 state；useEffect 约等于 componentDidMount + componentDidUpdate + componentWillUnmount（commit 后异步，靠依赖数组控制执行时机）；useLayoutEffect 对应 didMount/didUpdate 但同步、绘制前执行；useMemo/useCallback/React.memo 对应 shouldComponentUpdate 的跳过渲染；getSnapshotBeforeUpdate 无直接对应，可用 useLayoutEffect 加 ref 读旧值近似；错误边界暂无 Hook 等价物。

### 代码示例
```jsx
import React from 'react';
class Life extends React.Component {
  constructor(props) { super(props); this.state = { n: 0 }; }
  static getDerivedStateFromProps(props, state) { return null; }      // 由 props 派生 state
  shouldComponentUpdate(nextProps, nextState) { return nextState.n !== this.state.n; }
  getSnapshotBeforeUpdate() { return null; }                          // commit 前读快照
  componentDidMount() { /* 请求 / 订阅 */ }
  componentDidUpdate(prevProps, prevState, snapshot) {
    if (prevState.n !== this.state.n) { /* 基于新值再请求 */ }
  }
  componentWillUnmount() { /* 清理 */ }
  render() {
    return <button onClick={() => this.setState((s) => ({ n: s.n + 1 }))}>{this.state.n}</button>;
  }
}

// Hooks 映射：一个 effect 同时覆盖 mount / update / unmount
import { useState, useEffect } from 'react';
function LifeHook() {
  const [n, setN] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setN((c) => c + 1), 1000); // didMount + didUpdate 语义
    return () => clearInterval(id);                          // willUnmount 语义
  }, []);
  return <span>{n}</span>;
}
```

### 面试加分点
- 追问：为何废弃 componentWillMount 而保留 componentDidMount？（前者在 render 阶段、并发下可能多次执行或被打断，副作用不安全；后者在 commit 后只执行一次）
- 易错：componentDidUpdate 里无条件 setState 造成无限循环；useEffect 并不完全等于 didMount，默认每次更新后都跑，靠依赖数组约束。
- 追问：getSnapshotBeforeUpdate 为什么存在？（commit 前 DOM 尚未变更，可读取会被更新覆盖的信息如滚动高度，返回值传给 componentDidUpdate 使用）

---

## 23. 为什么不能在循环、条件或嵌套函数中调用 Hooks？
### 一句话结论
**Hooks 的状态不是按名字存储，而是按「调用顺序」挂在 fiber.memoizedState 单向链表上、靠第几个 Hook 一一对应；条件/循环/嵌套调用会改变每次渲染的顺序，导致状态与 Hook 错位串台，所以必须用规则与 lint 强制只在顶层调用。**
### 原理拆解
- **存储模型**：函数组件没有实例，无法像类组件用 this.state 命名存取。每次渲染时 React 把 useState/useEffect/useMemo 等依次挂到该 Fiber 的 memoizedState 链表，每节点存 memoizedState（值）、queue（更新队列）与 next 指针。挂载时按调用顺序建表，更新时按同样顺序遍历取旧值算新值，靠"这次第 2 个 useState = 上次第 2 个 useState"来识别。
- **错位的后果**：`if (cond) useState(...)` 中 cond 由 true 变 false，后续所有 Hook 前移一位，游标对不上，把 A 的状态读给 B，出现状态串台或直接抛 "Rendered fewer/more hooks than during the previous render"；for 里调用 Hook，循环次数变化同样错位；把 Hook 放进嵌套函数/回调（setTimeout、事件处理、普通函数）里，它不在组件顶层执行，React 无法登记到当前 Fiber。
- **规则**：只在 React 函数组件或自定义 Hook（以 use 开头）的顶层调用，不能在条件、循环、嵌套函数、try/catch、类组件里调用。注意"循环里渲染 JSX 列表"完全合法，违规的是"循环里调用 Hook"。
- **工具保障**：eslint-plugin-react-hooks 的 rules-of-hooks 静态检测违规调用，exhaustive-deps 检查依赖数组；CRA/Next 默认集成。
- **替代写法**：把条件逻辑移进 Hook 内部（写在 useEffect 回调里）而非包住 Hook 调用；循环产生的多个状态用单个 useState 存数组/对象或 useReducer 管理；确实要按 key 隔离，就把子项拆成独立组件——每个组件有自己的 Fiber 与独立 Hook 链表，天然互不干扰。

### 代码示例
```jsx
import { useState, useEffect } from 'react';
// 反例：条件调用 Hook，cond 变化即错位报错
function Bad({ cond }) {
  const [a, setA] = useState(0);
  if (cond) { useState('x'); }   // 违规：顺序随 cond 改变
  const [b] = useState(0);       // cond 切换后与旧链表对不上
  return <span>{a}{b}</span>;
}
// 正例一：条件放进 effect 内部，Hook 调用始终在顶层
function Good({ userId }) {
  const [data, setData] = useState(null);
  useEffect(() => {
    if (!userId) return;         // 条件写在 effect 里，不包住 Hook
    fetch('/api/' + userId).then((r) => r.json()).then(setData);
  }, [userId]);
  return <span>{data?.name}</span>;
}
// 正例二：循环数量不定，用单个数组状态而非循环里调用 Hook
function List({ items }) {
  const [selected, setSelected] = useState([]); // 一个 state 管全部，顺序稳定
  return <ul>{items.map((it) => <li key={it} onClick={() => setSelected((s) => [...s, it])}>{it}</li>)}</ul>;
}
```

### 面试加分点
- 追问：为什么自定义 Hook 必须以 use 开头？（lint 靠命名识别它含 Hook 以套用规则，也方便开发者一眼看出其持有状态）
- 易错：条件即便初值相同、或只在首次为 true，切换时仍会错位；循环渲染 JSX 没问题，违规的是循环调用 Hook。
- 追问：React 如何检测 Hook 数量不一致？（update 阶段遍历链表时发现节点缺失或多余 next，就抛出 rendered fewer/more hooks 错误）

---

## 24. 说说你对 useContext 的理解
### 一句话结论
**useContext 让函数组件跨层级直接读取 Context 的值，跳过逐层 props 传递（避免 prop drilling）；本质是组件订阅了该 Context，Provider 的 value 用 Object.is 判定变化时，会让所有消费组件重新渲染。**
### 原理拆解
- **用法**：`createContext(defaultValue)` 建 Context → 祖先用 `<Ctx.Provider value={...}>` 提供 → 后代用 useContext(Ctx) 读取（类组件用 static contextType 或 `<Ctx.Consumer>`）；参数是 Context 对象本身，返回最近的匹配 Provider 的 value，无 Provider 时返回 defaultValue。
- **机制**：React 维护 Context 到消费者的订阅关系，value 变化时标记所有消费组件需更新；比较用 Object.is（引用相等），因此 value 传对象/数组字面量时每次渲染都是新引用，会触发全体消费者无谓重渲染。
- **定位**：Context 只解决"传值/依赖注入"，本身不提供状态更新与细粒度订阅；常与 useState/useReducer 组合做轻量全局态（主题、语言、当前用户、鉴权）。它不是 Redux 替代品——value 一变广播给全部消费者，无法按 selector 精细订阅。
- **性能优化**：①用 useMemo/useCallback 缓存 value，避免引用抖动；②按更新频率/领域拆成多个小 Context；③把"状态"与"稳定的 dispatch/更新函数"拆成两个 Context（dispatch 引用稳定）；④消费者侧用 React.memo、或把值作为 props 传给被 memo 的子组件（children 提升模式）；⑤高频联动场景改用 use-context-selector、Zustand/Redux。
- **易忽视**：React.memo 挡不住 Context 变化——只要订阅的 value 变了，即使 props 没变，组件仍会重渲染（呼应第 28 题的引用稳定需求）。
- **适用**：低频、全局共享的数据（theme/locale/auth/路由）；高频、大范围联动更适合专门状态库。

### 代码示例
```jsx
import { createContext, useContext, useReducer, useMemo, memo } from 'react';
const StateCtx = createContext(null);
const DispatchCtx = createContext(null);          // 拆出稳定的 dispatch，避免广播
function reducer(s, a) { return a.type === 'inc' ? s + 1 : s; }
function Provider({ children }) {
  const [count, dispatch] = useReducer(reducer, 0);
  const state = useMemo(() => ({ count }), [count]); // 缓存 value，避免引用抖动
  return (
    <DispatchCtx.Provider value={dispatch}>
      <StateCtx.Provider value={state}>{children}</StateCtx.Provider>
    </DispatchCtx.Provider>
  );
}
const Display = memo(function Display() {
  const { count } = useContext(StateCtx);          // 仅订阅 state
  return <span>{count}</span>;
});
function Button() {
  const dispatch = useContext(DispatchCtx);         // 引用稳定，自己不因 count 变化被牵连
  return <button onClick={() => dispatch({ type: 'inc' })}>+</button>;
}
```

### 面试加分点
- 追问：Provider 的 value 直接写对象字面量有什么问题？（每次渲染新引用，Object.is 判变，所有消费者重渲染，应 useMemo 缓存）
- 易错：React.memo 拦不住 Context 变化引起的重渲染；多层 Provider 就近覆盖，读到的是"最近"那一个。
- 追问：Context 与 Redux 的核心差异？（Context 是传递机制加广播订阅，无 selector、无中间件、无时间旅行；Redux 是可预测状态容器加精细订阅，useSyncExternalStore 才保证并发下不撕裂，见第 30 题）

---

## 25. 说说你对 useMemo 的理解
### 一句话结论
**useMemo 在多次渲染之间缓存一个「计算出来的值」，仅当依赖数组变化时才重新执行 factory，用来跳过昂贵计算、并保持引用稳定以配合 React.memo；它是性能优化手段，不是语义保证。**（本题与第 28 题「使用场景」、第 34 题「与 useCallback 区别」同属缓存主题，本题聚焦 useMemo 自身机制。）
### 原理拆解
- **签名与机制**：`const v = useMemo(() => compute(a, b), [a, b])`。挂载时执行 factory，把结果与 deps 存入 Hook 节点；更新时用 Object.is 逐项比对 deps，全等则直接返回缓存值，否则重算并刷新缓存。
- **缓存的是值**：它返回 factory 的执行结果（对象/数组/数值/任意值）；若要缓存函数本身，用 useCallback（等价于 `useMemo(() => fn, deps)`，见第 34 题）。
- **非语义保证**：React 允许在并发渲染丢弃/重做、内存回收、Offscreen 等情况下丢掉缓存重算；因此 factory 必须是纯函数、无副作用（请求、订阅、改外部变量都别放这里），业务正确性不能依赖"一定命中缓存"。
- **两大用途**：①昂贵派生计算（大数组排序/过滤/分组、复杂转换、格式化），依赖不变就不重算；②保持引用稳定——新建的对象/数组/函数会击穿下游 React.memo 子组件或作为 effect 依赖导致反复执行，useMemo 让引用在 deps 不变时保持一致。
- **依赖数组**：factory 里用到的响应式值必须全部列入（由 exhaustive-deps 校验）；漏依赖拿到旧闭包值（见第 29 题），依赖是每次新建的对象/数组则缓存永远 miss、形同虚设。
- **代价与取舍**：每个 Hook 节点占内存、每次渲染要比较 deps、首次还多跑一次 factory；对廉价运算或简单值，缓存开销大于收益。原则：默认不写，先用 DevTools Profiler 定位到确实昂贵的计算或确实需要稳定引用的下游，再加 useMemo。与 React.memo 是"值引用"与"组件跳过渲染"的搭档关系。

### 代码示例
```jsx
import { useMemo, useState, memo } from 'react';
const Chart = memo(function Chart({ data }) {
  return <span>{data.points.length} points</span>;   // 仅当 data 引用变化才重渲染
});
function Dashboard({ items, keyword }) {
  const [theme, setTheme] = useState('light');        // 与图表数据无关的状态
  const sorted = useMemo(() => items.filter((i) => i.includes(keyword)).sort(), [items, keyword]);
  const data = useMemo(() => ({ points: sorted }), [sorted]); // 引用稳定
  return (
    <div className={theme}>
      <Chart data={data} />
      <button onClick={() => setTheme((t) => (t === 'light' ? 'dark' : 'light'))}>theme</button>
    </div>
  );
}
```

### 面试加分点
- 追问：useMemo 能保证一定不重算吗？（不能，只是性能提示，React 可丢弃缓存；所以 factory 必须纯、无副作用）
- 易错：依赖数组漏项导致闭包旧值；把 useMemo 当万金油给所有简单运算都加，反而更慢。
- 追问：useMemo 与 useCallback 的关系？（`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`，前者缓存函数、是后者的语法糖，详见第 34 题）

---

## 26. 说说你对自定义 hook 的理解
### 一句话结论
**自定义 Hook 是以 use 开头、内部可调用其他 Hooks 的普通函数，用来把组件里可复用的「状态逻辑」抽成可组合单元；它复用的是逻辑而不是 UI，也不是一种新运行时能力。**
### 原理拆解
- **本质**：没有特殊运行时、不是新 API，只是"命名 useXxx 加遵守顶层调用规则"的约定；React 不区分内置与自定义 Hook，都按调用顺序挂在同一条 memoizedState 链表上（见第 23 题）。use 前缀让 eslint-plugin-react-hooks 能对它套用 Hooks 规则。
- **解决什么**：类组件时代复用状态逻辑靠 HOC / render props，易形成嵌套地狱（wrapper hell）、props 命名冲突、组件层级臃肿；自定义 Hook 把逻辑平铺进组件，无额外层级，像普通函数一样自由组合。
- **能封装什么**：订阅类（窗口尺寸、在线状态、鼠标位置）、数据请求（loading/error/竞态取消）、表单与受控输入、定时器/动画、防抖节流、localStorage 同步、Context 消费（`useAuth = () => useContext(AuthCtx)`）、Reducer 逻辑复用等。
- **规则与约束**：①必须遵守 Hooks 规则（顶层、只在函数组件/自定义 Hook 中调用）；②每次调用拥有独立状态——两个组件用同一个自定义 Hook，state 互不共享，要共享得自己套 Context 或外部 store；③入参与返回值自由，可返回 `[value, actions]`、对象或单值。
- **设计要点**：单一职责、命名清晰；用 useCallback/useMemo 稳定对外引用，避免消费组件无谓重渲染；effect 务必返回 cleanup（清订阅/定时器），异步请求用 AbortController/标志位处理竞态（见第 27、29 题）。
- **与工具函数的区别**：是否用到了 Hooks 或 React 状态/上下文能力——普通工具函数不行，自定义 Hook 可以持有 state、effect、context。

### 代码示例
```jsx
import { useState, useEffect } from 'react';
// 自定义 Hook：封装「数据请求 + 竞态清理」，复用的是逻辑
function useFetch(url) {
  const [state, setState] = useState({ data: null, loading: true, error: null });
  useEffect(() => {
    const ctrl = new AbortController();
    let alive = true;
    setState({ data: null, loading: true, error: null });
    fetch(url, { signal: ctrl.signal })
      .then((r) => r.json())
      .then((data) => { if (alive) setState({ data, loading: false, error: null }); })
      .catch((e) => { if (alive && e.name !== 'AbortError') setState({ data: null, loading: false, error: e }); });
    return () => { alive = false; ctrl.abort(); };   // 卸载/依赖变化时取消旧请求
  }, [url]);
  return state;
}
function Profile({ id }) {
  const { data, loading } = useFetch('/api/user/' + id);   // 每次调用状态独立
  return loading ? <span>loading...</span> : <span>{data?.name}</span>;
}
```

### 面试加分点
- 追问：两个组件调用同一个自定义 Hook，状态共享吗？（不共享，每次调用是独立链表状态；要共享用 Context / 外部 store）
- 易错：不以 use 开头时 lint 不校验其 Hooks 规则；把 Hook 放进条件/普通函数里调用会违规。
- 追问：相比 HOC / render props 的优势？（无额外组件层级、无 props 命名冲突、逻辑组合更灵活、更易类型推导与单测）

---

## 27. 如何让 useEffect 支持 async/await？
### 一句话结论
**不能把 effect 回调直接声明为 async（它会返回 Promise，而 useEffect 要求返回 undefined 或清理函数）；正确做法是在 effect 内部定义并调用 async 函数或用 IIFE，并同步返回 cleanup、用 AbortController/标志位处理竞态与卸载后 setState。**
### 原理拆解
- **为何不行**：`useEffect(async () => {...})` 中 async 函数隐式返回 Promise，React 把 effect 的返回值当 cleanup 在卸载/依赖变化前调用；Promise 不是函数，React 无法调用，会警告 "destroy is not a function"，清理失效并带来泄漏与竞态。
- **方案一**：effect 内定义 `async function run(){...}` 再 `run()`，或 IIFE `(async () => {...})()`。
- **方案二**：把异步逻辑抽成自定义 Hook（useFetch/useAsync，见第 26 题），组件侧 effect 保持同步，统一处理 loading/error/竞态，最干净可复用。
- **方案三**：用 .then/.catch 链式，可读性不如 async/await。
- **必处理的三件事**：①竞态——id 快速切换时旧请求可能晚返回覆盖新数据，用 AbortController（cleanup 里 abort()）或布尔 cancelled 标志；②卸载后 setState——用同上的标志阻止，避免警告/泄漏；③错误捕获——try/catch 包住 await，设置 error 状态，别留下未处理的 rejection。
- **关键时序**：cleanup 必须是 effect 同步返回的那个函数，写在最外层；千万别把 `return () => {...}` 放进 async 函数内部——那只是 async 函数的返回值，React 拿不到。
- **上层解法**：Suspense 加支持 Suspense 的数据源、React Query/SWR 等把异步数据获取声明式化，是更上层的方向。

### 代码示例
```jsx
import { useEffect, useState } from 'react';
function User({ id }) {
  const [user, setUser] = useState(null);
  useEffect(() => {
    const ctrl = new AbortController();
    let cancelled = false;
    async function load() {                 // 在 effect 内定义 async 函数
      try {
        const res = await fetch('/api/user/' + id, { signal: ctrl.signal });
        const data = await res.json();
        if (!cancelled) setUser(data);     // 竞态/卸载保护
      } catch (e) {
        if (!cancelled && e.name !== 'AbortError') console.error(e);
      }
    }
    load();                                // 调用，但不把 Promise 作为 effect 返回值
    return () => { cancelled = true; ctrl.abort(); };  // 同步返回 cleanup，放最外层
  }, [id]);
  return <span>{user?.name}</span>;
}
```

### 面试加分点
- 追问：React 为何不允许 async effect？（返回值必须是 cleanup 函数或 undefined，async 返回 Promise 破坏约定且无法被调用）
- 易错：把 cleanup 写在 async 函数内部 return（无效，React 收不到）；忘记处理竞态，id 切换时旧数据覆盖新数据。
- 追问：AbortController 与布尔标志的区别？（abort 真正取消网络请求、省带宽；标志只忽略结果，请求仍会跑完）

---

## 28. 我们应该在什么场景下使用 useMemo 和 useCallback？
### 一句话结论
**同第 25 题对 useMemo 机制的结论，本题给出「何时该用」的判定标准：只在①计算确实昂贵且依赖稳定、②需要保持引用稳定以配合 React.memo 或稳定 effect 依赖这两类场景使用，且应先用 Profiler 证实瓶颈，不要默认到处加。**
### 原理拆解
- **三问判定框架（增量）**：①计算是否昂贵？大数组排序/过滤/分组、复杂转换、大量循环才值得，字符串拼接、简单算术、小数组 map 加了反而因 deps 比较加内存更慢；②依赖是否低频变化？deps 每次都变（依赖整个对象、或 props 每次新建引用）缓存永远 miss，等于白加；③下游是否真需要稳定引用？只有该值传给被 React.memo 包裹的子组件、作为另一 Hook 的依赖、或放进 Context value 时，引用稳定才有收益。
- **useMemo 典型场景（增量）**：①昂贵派生数据（表格排序/筛选、图表聚合）；②构造传给 memo 子组件的 object/array props；③Context 的 value（避免广播重渲染，见第 24 题）；④作为 useEffect/useMemo 的依赖，避免引用抖动引发连锁 effect。
- **useCallback 典型场景（增量）**：①把回调传给被 React.memo 包裹的子组件（否则每次新函数引用击穿 memo）；②回调作为 effect 依赖（避免 effect 反复执行）；③回调交给需要稳定引用的第三方库/自定义 Hook（防抖、订阅）。反例：只给普通 DOM 元素 `<button onClick={fn}>` 且子组件未被 memo，包 useCallback 没有收益。
- **关键前提**：二者必须配合 React.memo（或同等引用比较）才有意义；单独给未被 memo 的子组件传稳定回调，子组件照样因父渲染而重渲染，缓存白费。
- **滥用代价（增量）**：每个 Hook 节点占内存、每次渲染做 deps 比较；依赖数组维护成本（漏依赖导致闭包旧值 bug，见第 29 题）；首渲染多跑一次 factory；可读性下降。原则：默认不写，遇到实测性能问题或引用稳定需求再加，用 DevTools Profiler 验证。
- **一句话取舍**：这是"用空间换时间加用约束换稳定"，只在收益可测量处使用；与第 34 题的「缓存值 vs 缓存函数」互补。

### 代码示例
```jsx
import { useMemo, useCallback, useState, memo } from 'react';
const Row = memo(function Row({ item, onPick }) {   // 必须 memo，稳定 props 才有意义
  return <li onClick={() => onPick(item)}>{item}</li>;
});
function List({ items }) {
  const [sel, setSel] = useState(null);
  const visible = useMemo(() => items.filter(Boolean), [items]);       // 昂贵过滤 + 稳定数组
  const onPick = useCallback((it) => setSel(it), []);                   // 稳定函数引用
  return <><ul>{visible.map((i) => <Row key={i} item={i} onPick={onPick} />)}</ul><span>{sel}</span></>;
}
// 反例：未被 memo 的子组件 + 廉价计算，加缓存无收益
function Plain({ n }) {
  const doubled = useMemo(() => n * 2, [n]);   // 一次乘法，缓存得不偿失
  return <span>{doubled}</span>;
}
```

### 面试加分点
- 追问：只加 useCallback 但子组件没包 React.memo，有用吗？（基本没用，父渲染子组件仍重渲染）
- 易错：依赖数组里放每次新建的对象/数组导致缓存永远失效；给"所有函数"无脑包 useCallback。
- 追问：什么时候该反过来删掉 useMemo？（Profiler 显示计算廉价、依赖几乎每次都变、或没有下游 memo 消费者时，见第 25、34 题）

---

## 29. 说说你对 React Hook 的闭包陷阱的理解，有哪些解决方案？
### 一句话结论
**闭包陷阱指 effect / 回调 / 定时器捕获了"某一次渲染"的 props/state 快照，之后状态更新了函数里读到的仍是旧值；根因是函数组件每次渲染都有独立闭包，加上依赖数组未补全时 effect 不重新创建。**
### 原理拆解
- **根因**：函数组件每次 render 重新执行，产生一份新的 props/state 常量与新的函数闭包；Hook 回调（useEffect/useCallback/useMemo/事件处理）在创建时"冻结"了当次渲染的变量。若依赖是 `[]` 或漏了某个依赖，React 不会用新闭包替换旧 effect，里面引用的就永远是首次/旧渲染的值（与第 23 题的顺序链表、第 28 题的依赖数组一脉相承）。
- **典型现象**：①`setInterval(() => setCount(count + 1), 1000)` 配 `[]`，count 永远是 0、只加一次；②异步回调/事件监听读到旧 state；③effect 漏依赖导致请求用的是旧 id。
- **解决方案**：
  - ①补全依赖数组：把回调用到的响应式值全写进 deps，让 effect 随值重建（配合 exhaustive-deps）；对象/函数依赖要先用 useMemo/useCallback 稳定，否则 effect 每次重建。
  - ②函数式更新：`setCount(c => c + 1)` 基于队列最新 state 计算，彻底绕开旧闭包，最简洁，尤其适合定时器累加。
  - ③useRef 存最新值：`const latest = useRef(v)`，每次渲染 `latest.current = v`，异步回调读 `latest.current` 永远拿最新值；适合"只想读最新值、不想因值变化重建 effect/定时器"。
  - ④useReducer：dispatch 引用稳定、reducer 内拿到最新 state，适合多值互相依赖的复杂状态，避免一长串 deps（见第 33 题）。
  - ⑤useEvent / useEffectEvent（RFC/React 19 已稳定）：提供"引用稳定、内部总读最新 props/state"的回调，专门解决"既要稳定引用又不想闭包旧值"的两难；此前用 useRef 加 useCallback 模拟。
  - ⑥清理定时器/订阅：effect 返回 cleanup 清旧 interval/监听，依赖变化先清再建，避免叠加多个定时器读到不同旧值。
  - ⑦把值作为参数传入回调，而非从闭包捕获。

### 代码示例
```jsx
import { useState, useEffect, useRef } from 'react';
// 陷阱：[] 依赖的 effect 冻结了首次渲染的 count=0，永远只 +1
function Trap() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setCount(count + 1), 1000); // 闭包旧值
    return () => clearInterval(id);
  }, []);
  return <span>{count}</span>;
}
// 修法 A：函数式更新，不依赖外部 count
function FixA() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setCount((c) => c + 1), 1000);
    return () => clearInterval(id);
  }, []);
  return <span>{count}</span>;
}
// 修法 B：useRef 保存最新值，effect 不重建也能读最新
function FixB() {
  const [count, setCount] = useState(0);
  const latest = useRef(count);
  latest.current = count;
  useEffect(() => {
    const id = setInterval(() => console.log('latest:', latest.current), 1000);
    return () => clearInterval(id);
  }, []);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

### 面试加分点
- 追问：`[]` 依赖的 effect 为何能看见挂载时的 state 却看不见更新后的？（它捕获首次渲染闭包且不再重建）
- 易错：为消灭闭包陷阱乱加依赖，导致 effect 无限循环（依赖是每次新建的对象/函数）；或漏依赖埋 bug。
- 追问：函数式更新与 useRef 各适用什么？（前者用于"基于旧 state 算新值"最干净；后者用于"只读最新值、不希望重建 effect/订阅"，见第 27 题竞态处理）

---

## 30. React18 新特性
### 一句话结论
**React 18 的核心是并发渲染（Concurrent Rendering）正式落地：通过 createRoot 加自动批处理加 Lane 优先级调度加一组并发 Hooks 加 SSR 流式升级，让更新可中断、可分优先级、可不阻塞交互。**
### 原理拆解
- **渲染入口**：`createRoot(container).render(<App/>)` 取代 ReactDOM.render/hydrate，只有用它才启用并发能力（旧 API 退化为 legacy 同步模式，18 仍兼容）；新增 hydrateRoot 用于 SSR。
- **自动批处理（见第 20 题）**：18 起所有上下文（setTimeout/Promise/原生事件/await）的多个 setState 统一合并为一次渲染，之前仅合成事件内批处理。
- **并发渲染与优先级**：更新不再"一跑到底"，可被高优任务打断、丢弃、重做，是 useTransition/useDeferredValue 的底座（见第 18、19 题）。
- **新 Hooks**：useTransition 加 startTransition（把筛选大列表/切页标为低优过渡，isPending 做 loading，用户输入仍同步响应）；useDeferredValue（延迟某值更新，高优部分先渲染，类似"可中断的防抖"）；useSyncExternalStore（给 Redux/Zustand/浏览器 API 提供安全订阅，避免并发下"撕裂 tearing"，库作者必用）；useId（生成 SSR/客户端一致的稳定 id，解决 hydration 随机 id 不一致，用于 label/htmlFor）；useInsertionEffect（DOM 变更后、layout effect 前同步执行，专供 CSS-in-JS 注入 style 标签）。
- **Suspense / SSR 升级**：支持流式 HTML（renderToPipeableStream）——先回外壳，慢数据就绪再把片段推给浏览器并内联脚本插入；配合选择性 hydration（Selective Hydration），可优先 hydrate 用户正在交互的区域，不必等所有代码/数据加载完。
- **StrictMode 双调用**：开发模式故意"挂载到卸载到再挂载"，重复执行 effect（setup+cleanup+setup）与部分函数，用来暴露"缺少清理、依赖不规范"的不安全写法（呼应第 22、27 题）；生产不双调用。
- **其他**：移除事件池（延续 17，异步访问 event 不用 persist，见第 21 题）；ReactDOM.render/hydrate/unmountComponentAtNode 标废弃；移除 IE 支持；TS 类型中 children 需显式声明；新增 renderToReadableStream 等 SSR API。
- **升级要点**：多数应用平滑升级，但要留意 StrictMode 双调用暴露的 effect 清理问题、以及依赖"setState 同步可读"的旧代码（自动批处理改变行为）。

### 代码示例
```jsx
import { createRoot } from 'react-dom/client';
import { useState, useTransition, useDeferredValue, useId } from 'react';
function Search({ items }) {
  const [text, setText] = useState('');
  const [isPending, startTransition] = useTransition();
  const deferred = useDeferredValue(text);              // 列表用延迟值，输入跟手
  const id = useId();                                   // SSR 稳定 id
  const onChange = (e) => {
    setText(e.target.value);                           // 高优
    startTransition(() => {/* 触发低优的昂贵更新 */});
  };
  const rows = items.filter((i) => i.includes(deferred));
  return (<>
    <label htmlFor={id}>search</label>
    <input id={id} value={text} onChange={onChange} />
    {isPending && <span>pending...</span>}
    <ul>{rows.map((r) => <li key={r}>{r}</li>)}</ul>
  </>);
}
createRoot(document.getElementById('root')).render(<Search items={['a', 'ab', 'b']} />);
```

### 面试加分点
- 追问：不用 createRoot 会怎样？（退回 legacy 同步模式，享受不到并发与自动批处理）
- 易错：StrictMode 双 effect 调用不是 bug，是帮你查漏 cleanup，生产不会有；useTransition 不加快计算，只把更新降级让交互优先。
- 追问：useSyncExternalStore 解决什么？（并发渲染下的 tearing，保证一次渲染中所有组件读到一致的外部快照，见第 24 题 Context 广播局限）

---

## 31. React 中，怎么实现父组件调用子组件中的方法？
### 一句话结论
**函数组件首选 forwardRef 加 useImperativeHandle 让子组件按需暴露方法给父的 ref；类组件直接用 ref 拿实例；更符合 React 的范式是"状态提升 / 回调 props"（父改状态、子被动响应），全局事件总线等命令式方案不推荐。**
### 原理拆解
- **首选（函数组件）**：父 useRef 建 ref 传给 `<Child ref={ref}>`；子用 `forwardRef((props, ref) => ...)` 接收，再用 `useImperativeHandle(ref, () => ({ focus(){}, reset(){} }), [deps])` 精确暴露；优点是暴露面可控（不交出整个实例/DOM）、类型友好、可配 deps 与清理，父用 `ref.current.reset()` 调用。
- **类组件**：`<Child ref={r}>` 直接把 r.current 指向实例，可调实例方法/读 state；简单但耦合实现、拿到整个实例、不利重构。
- **更 React 的范式**：状态提升 / 回调 props——父持有一个"命令"状态或标志（resetKey 自增、open 布尔）作为 prop 传给子，子用 useEffect 监听该 prop 变化来执行动作；或父传回调 props 让子通知父。声明式、可预测、易测试，应优先考虑。命令式 ref 适合"必须触发一个 DOM/动画/焦点动作"的场景（focus、scroll、播放、表单校验、弹窗开关、组件库的 imperative API）。
- **其他方案**：①传"注册回调" prop，子挂载时把方法注册到父（本质是手动 ref，繁琐）；②全局 EventEmitter / 全局 store 派发命令——跨层级方便但破坏单向数据流、难追踪、易泄漏，不推荐；③Context 传命令 channel，本质仍是命令式。
- **注意**：useImperativeHandle 暴露的方法同样有闭包陷阱（见第 29 题），要配 deps 或用 useRef 读最新值；函数组件不能直接挂 ref（会警告 "Function components cannot be given refs"），18 必须 forwardRef；React 19 起 ref 可作普通 prop，forwardRef 逐渐不再必需。

### 代码示例
```jsx
import { forwardRef, useImperativeHandle, useRef, useState, useEffect } from 'react';
const Child = forwardRef(function Child(props, ref) {
  const input = useRef(null);
  const [value, setValue] = useState('');
  useImperativeHandle(ref, () => ({
    focus: () => input.current?.focus(),
    reset: () => setValue(''),
  }), []);                                   // 精确暴露，不交出整个 DOM
  return <input ref={input} value={value} onChange={(e) => setValue(e.target.value)} />;
});
function Parent() {
  const child = useRef(null);
  return (<>
    <Child ref={child} />
    <button onClick={() => child.current?.focus()}>focus</button>
    <button onClick={() => child.current?.reset()}>reset</button>
  </>);
}
// 声明式替代：父用命令标志，子监听 prop 执行动作
function ChildDeclarative({ resetKey }) {
  const [value, setValue] = useState('');
  useEffect(() => { setValue(''); }, [resetKey]);   // 父只需 resetKey + 1
  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}
```

### 面试加分点
- 追问：函数组件为什么不能直接接 ref？（没有实例，需 forwardRef 转发；React 19 起 ref 可作为普通 prop）
- 易错：忘写 forwardRef 报 "Function components cannot be given refs"；useImperativeHandle 不配 deps 暴露了旧闭包。
- 追问：为何更推荐状态提升而非命令式 ref？（声明式、单向数据流、易测试与回溯；ref 是必要的逃生舱而非默认手段）

---

## 32. 你常用的 React Hooks 有哪些？
### 一句话结论
**按用途分：状态（useState/useReducer）、副作用（useEffect/useLayoutEffect/useInsertionEffect）、性能与引用（useMemo/useCallback/React.memo）、引用与 DOM（useRef/useImperativeHandle/forwardRef）、上下文与订阅（useContext/useSyncExternalStore）、并发（useTransition/useDeferredValue）、标识调试（useId/useDebugValue）以及自定义 Hook。**
### 原理拆解
- **基础状态**：useState（简单独立状态）、useReducer（复杂/多值联动、dispatch 稳定、逻辑集中，见第 33 题）、useContext（跨层读值，见第 24 题）。
- **副作用**：useEffect（commit 后异步，请求/订阅/定时器，返回 cleanup）、useLayoutEffect（绘制前同步，读/改 DOM 布局、避免闪烁；阻塞绘制慎用）、useInsertionEffect（CSS-in-JS 注入样式，库作者用，见第 30 题）。
- **性能/引用**：useMemo（缓存值，见 25/28）、useCallback（缓存函数，见 28/34）、React.memo（组件级跳过渲染）、useRef（跨渲染存可变值 / 拿 DOM，改 .current 不触发渲染）。
- **并发/调度（React 18）**：useTransition 加 startTransition、useDeferredValue、useSyncExternalStore、useId。
- **暴露/调试**：useImperativeHandle（配合 forwardRef 暴露方法，见 31）、useDebugValue（DevTools 显示自定义 Hook 标签）。
- **自定义 Hook**：useFetch、useDebounce、usePrevious、useLocalStorage、useWindowSize 等（见第 26 题）。
- **选取原则**：优先语义清晰的内置 Hook；能用状态提升/派生值解决就别用 useEffect 去"同步"另一份 state（避免双份状态与额外渲染）；缓存类 Hook 只在有实测收益或引用稳定需求时用（见 28）；副作用务必写 cleanup 与完备 deps；遵守顶层调用规则（见 23）。

### 代码示例
```jsx
import { useState, useEffect, useMemo, useCallback, useRef } from 'react';
function Demo({ items }) {
  const [kw, setKw] = useState('');
  const inputRef = useRef(null);
  const total = useMemo(() => items.length, [items]);           // 缓存值
  const onChange = useCallback((e) => setKw(e.target.value), []); // 稳定函数
  useEffect(() => { inputRef.current?.focus(); }, []);         // 副作用 + 清理
  const matched = useMemo(() => items.filter((i) => i.includes(kw)), [items, kw]);
  return (<>
    <input ref={inputRef} value={kw} onChange={onChange} />
    <span>{matched.length}/{total}</span>
  </>);
}
```

### 面试加分点
- 追问：useEffect 与 useLayoutEffect 区别？（绘制后异步 vs 绘制前同步；后者阻塞绘制，仅用于需同步测量/改 DOM 避免闪烁）
- 易错：useRef 改值不触发渲染，别拿它当"会更新的 state"；effect 不写 cleanup 导致订阅/定时器泄漏。
- 追问：哪些是 React 18 新增？（useTransition/useDeferredValue/useSyncExternalStore/useId/useInsertionEffect，见第 30 题）

---

## 33. 说说你对 useReducer 的理解
### 一句话结论
**useReducer 用 `(state, action) => newState` 的 reducer 集中管理一组相关状态与更新逻辑，通过 dispatch(action) 触发，适合状态结构复杂、多个值相互依赖、或更新逻辑需要复用/测试的场景。**
### 原理拆解
- **签名**：`const [state, dispatch] = useReducer(reducer, initialArg, init?)`；第三个可选 init 用于惰性初始化（init(initialArg)，适合昂贵初始 state）。reducer 必须是纯函数：同样 (state, action) 返回同样结果、不修改原 state（返回新对象/数组）、不产生副作用（请求/日志放 effect 或外部逻辑）。
- **与 useState 关系**：useState 本质是 useReducer 的简化版（React 源码里用 basicStateReducer 实现）；能用 useState 清晰表达的，不必上 reducer。
- **适用信号**：①state 是对象/数组且多字段联动（表单多字段、分页加筛选加排序）；②下一个 state 依赖前一个且分支多（switch(action.type) 比散落多个 setState 清晰）；③多处回调改同一份状态、需统一入口；④更新逻辑要单独单测（纯函数 reducer 极易测）；⑤深层组件触发更新——dispatch 引用稳定，可一路传下去或放进 Context，避免逐层传多个 setState，也不因引用变化击穿 memo（见 24/28 题）。
- **缓解闭包陷阱**：dispatch 稳定加 reducer 内拿到最新 state，能避免 effect/定时器里"依赖旧 state"的闭包陷阱（见 29 题）；配合 Context 可搭轻量全局 store，但仍是广播订阅，细粒度控制不如 Zustand/Redux。
- **与 Redux 区别**：useReducer 只是组件内的状态组织方式，无全局 store、无中间件、无时间旅行、无跨组件共享（除非自己套 Context）；Redux 是独立状态容器。useReducer 加 Context 常被当"穷人版 Redux"。
- **注意**：action 一般用 `{ type, payload }`；若返回与当前 Object.is 相等的同一 state，React 可跳过渲染；千万别修改原 state 后返回原对象（引用不变不会更新）。

### 代码示例
```jsx
import { useReducer, createContext } from 'react';
const initial = { name: 'guest', age: 0, email: '' };
function reducer(state, action) {
  switch (action.type) {
    case 'field': return { ...state, [action.key]: action.value }; // 纯函数，返回新对象
    case 'reset': return initial;                                  // 不可变重置
    default: return state;                                         // 引用相等可跳过渲染
  }
}
function Form() {
  const [state, dispatch] = useReducer(reducer, initial);
  return (<>
    <input value={state.name} onChange={(e) => dispatch({ type: 'field', key: 'name', value: e.target.value })} />
    <input value={state.age} onChange={(e) => dispatch({ type: 'field', key: 'age', value: +e.target.value })} />
    <button onClick={() => dispatch({ type: 'reset' })}>reset</button>
  </>);
}
// dispatch 引用稳定，适合放进 Context 供深层组件调用，避免逐层传多个 setState
const DispatchCtx = createContext(null);
```

### 面试加分点
- 追问：reducer 为什么必须纯、且要返回新对象？（并发下可能多次调用、要靠引用变化判断是否更新、纯函数才可预测可测）
- 易错：直接 mutate state 后返回原对象导致不更新；把副作用（请求/日志）写进 reducer。
- 追问：何时用 useReducer 而非 useState？（多字段联动 / 更新逻辑复杂或多处复用 / 想把稳定 dispatch 往下传 / 逻辑需要单测，见第 29、31 题）

---

## 34. useMemo 和 useCallback 有什么区别？
### 一句话结论
**同第 25、28 题的核心结论——两者都是"带依赖的缓存 Hook"，唯一区别是缓存对象不同：useMemo 缓存「计算出来的值」，useCallback 缓存「函数本身」；且 `useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`。**
### 原理拆解
- **等价关系（最核心增量）**：`useCallback(fn, deps)` 等价于 `useMemo(() => fn, deps)`，useCallback 是 useMemo 针对"函数"的语法糖；内部都把结果存进 memoizedState、用 Object.is 比对 deps 决定复用还是重建。所以"区别"本质是"缓存值 vs 缓存函数"。
- **值 vs 函数（增量）**：useMemo 执行 factory 拿到返回值（对象/数组/数值/任意值）并缓存该值；useCallback 不执行 fn，只把函数引用缓存下来，调用方拿到后自己执行。缓存回调的目的不是"省一次函数创建的开销"（极小），而是"保持引用稳定"。
- **与 React.memo 配合（增量）**：二者常成对被用来给 React.memo 子组件传 props——useMemo 稳定 object/array props、useCallback 稳定 function props；没有 memo 消费者时，稳定引用几乎没有收益（见第 28 题）。
- **依赖数组与闭包（增量，呼应第 29 题）**：deps 决定何时重建；useCallback 漏依赖会把某次渲染的旧变量封进函数，产生闭包陷阱，可用函数式更新、useRef 读最新值、useEffectEvent 化解；useMemo 的 factory 同样要列全依赖且保持纯净、无副作用。
- **滥用代价（增量）**：每个都占一个 Hook 节点、每次渲染做 deps 比较；给"简单计算"或"只传给原生 DOM 的回调"无脑加缓存，收益为负（内存加比较加首次 factory 开销加维护 deps 心智负担）。以 Profiler 与 React.memo 的真实需求驱动。
- **非语义保证（增量，呼应第 25 题）**：二者都只是性能提示，React 允许丢弃缓存重算；一句话记忆——要缓存"算出来的数据"用 useMemo，要缓存"传给子组件/作依赖的函数引用"用 useCallback。

### 代码示例
```jsx
import { useMemo, useCallback, memo } from 'react';
// 等价对照：fn 既可由 useCallback 缓存，也可由 useMemo 返回
function Equiv() {
  const fnA = useCallback(() => console.log('hi'), []);
  const fnB = useMemo(() => () => console.log('hi'), []); // 等价于 fnA
  return null;
}
const Panel = memo(function Panel({ config, onAction }) {
  return <button onClick={onAction}>{config.title}</button>;
});
function Parent({ title }) {
  const config = useMemo(() => ({ title }), [title]);   // 缓存「值」：稳定对象 props
  const onAction = useCallback(() => alert(title), [title]); // 缓存「函数」：稳定回调 props
  return <Panel config={config} onAction={onAction} />;   // 配合 memo 才有意义
}
```

### 面试加分点
- 追问：useCallback 能提升性能吗？（它本身几乎不省计算，价值在引用稳定以配合 memo / 稳定 effect 依赖，单独用没意义）
- 易错：以为 useCallback 会"执行并缓存函数返回值"（不会，缓存的是函数本身）；两者 deps 漏项都会闭包旧值。
- 追问：依赖数组每次都变时还有用吗？（没有，缓存永远 miss 还多出比较开销，应先用 useMemo/useCallback 稳定依赖，见第 25、28 题）

---

## 附录 A：一页速查（面试前 5 分钟）

| 主题 | 必须记住的关键词 |
| --- | --- |
| 更新模型 | 状态不可变 → 调度更新 → render 阶段（可中断）→ commit 阶段（不可中断）→ 布局/副作用 |
| Fiber | 链表 child / sibling / return、双缓冲 current ↔ workInProgress、beginWork / completeWork、Lane 优先级、Scheduler + MessageChannel |
| 批处理 | React 18 `createRoot` 全场景自动批处理；函数式更新 `setX(x => x + 1)` 解决闭包快照；`flushSync` 强制同步 |
| 事件 | 合成事件委托到 root container（16 挂 document）、按 Fiber 树冒泡、17 移除事件池、`stopPropagation` 与原生监听的相互影响 |
| 生命周期 | 废弃 will* 因并发下 render 可重入；`getDerivedStateFromProps` / `getSnapshotBeforeUpdate` / `componentDidCatch` 替代 |
| Hooks | 靠调用顺序匹配 `memoizedState` 链表 → 禁止条件/循环调用；依赖数组、清理函数、闭包陷阱用 `useRef` / 函数式更新 / useReducer 解 |
| 缓存三件套 | `React.memo` 组件级浅比较、`useMemo` 缓存值、`useCallback` 缓存函数（等价 `useMemo(() => fn, deps)`） |
| 错误与 SSR | ErrorBoundary + `window.onerror` / `unhandledrejection` + 监控；SSR 同构 renderToString → hydrateRoot、流式 Suspense |
| React 18 | 自动批处理、并发渲染、useTransition / useDeferredValue、useSyncExternalStore、useId、useInsertionEffect、StrictMode 双调用 |
| Portal | DOM 挂载到任意容器，但 React 事件按组件树冒泡；适合 Modal / Tooltip / 全局浮层 |

## 附录 B：回答架构题的通用框架

1. **先给一句话结论**（例如「setState 不是异步，而是批量 + 延迟」）；
2. **拆阶段**：触发更新 → 调度（优先级/Lane）→ render（可中断、纯计算）→ commit（Mutation/Layout/Passive）；
3. **主动对比版本**：React 15 Stack Reconciler 递归不可中断 vs 16 Fiber 可中断；17 事件委托位置变化；18 自动批处理与并发；
4. **讲权衡**：Fiber 不是让单次渲染更快，而是让长任务可让出主线程 + 支撑并发特性；memo 系列也有比较成本，不要滥用；
5. **说坑**：闭包陷阱、依赖数组、effect 竞态、StrictMode 双调用、Portal 的原生事件与合成事件差异；
6. **落到项目**：错误边界 + 监控上报、Redux/状态库分层、虚拟列表与懒加载、SSR 同构与数据注水。

---

*本文档由图片题目逐条整理，答案结合 React 16~18 的 Fiber / Scheduler / Hooks 机制与工程实践编写；原图重复/近似题均保留独立题号并补增量角度，代码示例为便于说明做了精简，生产使用需补充边界处理。*

