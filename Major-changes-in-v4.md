
由于 `v4.x` 版本进行了较大更新，API 结构更加清晰，因此不兼容 `v3.x` 及之前的版本。请在升级时仔细阅读相关文档。

**重要变更如下：**

1. 移除了 `UnityWebgl` **构造函数**的第三个参数。
2. 新增了 `addUnityListener` 和 `removeUnityListener` 方法，用于注册和移除供 Unity 调用的监听器。
3. 在 Unity 端，使用 `window.dispatchUnityEvent` 方法调用 JS 函数。
4. `on` 和 `off` 方法仅用于监听 Unity 实例 **从创建到销毁** 过程中的事件。

> 📚 [v3.x Documents](https://github.com/Marinerer/unity-webgl/blob/v3.x/README.md)  
> 📚 [v2.x Documents](https://github.com/Marinerer/unity-webgl/blob/v4.x/README.md)
