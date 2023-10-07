# Thunk

### 1.0 什么是 Thunk

`Thunk` 代表需要延迟求值的一连串计算过程，可以将它理解为包裹计算及计算结果的一种容器。当 `Thunk` 被创建时，它会把需要延迟计算的计算过程以函数闭包的形式存储在容器内，并且在计算条件满足时对该闭包函数进行求值，而后存储该计算结果。

`Thunk` 被估值的顺序会是它的创建顺序。即 `Thunk` 创建的先后顺序会在它估值时正确进行。

因此，一个 `Thunk` 创建时需要传入代表一连串计算过程的函数 `codeFn` 与该函数所需要的参数 `args` 。

其中，`codeFn` 可能是构造函数。因此我们规定若 `args` 的最后一个参数为 `ThunkProxy` 的实例，那么该 `Thunk` 的结果会是一个构造函数生成的实例。

综上所述，`cuteTencentMap` 中的 `Thunk` 需要传入：

1. `codeFn`，需要延迟求值的计算过程的函数。
2. `args`，该函数所需的参数。若在末尾额外传入一个 `ThunkProxy` 类的实例，则表明 `codeFn` 是一个构造函数，计算结果会是一个用 `new` 生成的实例。

而`cuteTencentMap` 中的 `Thunk` 是一个具有以下属性的类：

1. `closure`，函数闭包，为一个匿名函数。当它被执行时，便会执行需要延迟求值的计算过程 `codeFn` 进行求值。它会把计算的结果存放至 `contextTarget.result`中。
2. `contextTarget`，`Thunk` 的所包裹的计算过程的最终计算结果。为保证引用传递性，它是一个形如`{result:true_result}` 的对象。也就是说若想径直获得计算结果，那么应该访问`contextTarget.result`。默认值为 `undefined`
3. `isEvaluated` 与 `evaluatedValue`。`isEvaluated` 用于指示该 `Thunk` 是否被估值了；`evaluatedValue` 同 `contextTarget`，代表计算的结果。这只是一个语义上的保留项，它与`contextTarget`指向同个对象。
4. `val` ，计算结果的纯净值。

### 2.0 为什么需要 Thunk

`Thunk` 首先能保证相应库的引用透明，但这不是引入 `Thunk` 的主要理由。引入 `Thunk` 主要是为了保证 `cuteTencentMap` 库的相应代码能够在 `TencentMapJavaScriptAPI` 正确且完成引入的情况下被正确执行。

### 3.0 Thunk 的注意事项

1.关于 `ThunkHook`

为了保证 `Thunk` 能按照它的创建顺序正确求值，每个 `Thunk` 创建时会被传入一个 `ThunkHook`。关于 `ThunkHook` ，可见 [`ThunkHook`]()

### 4.0 参考

更多信息可见这些参考

1. Thunk.Draft https://github.com/WendaoLee/cuteTencentMap/issues/5
2. ThunkHook.Draft https://github.com/WendaoLee/cuteTencentMap/issues/3