大家如果看完了 Wiki 还有疑问可以提 [issues](https://github.com/DylanCaiCoding/ViewBindingKtx/issues/new)，我会把一些常见的问题收录进来。

## 1. include 的布局怎么使用 ViewBinding？

以下是 ViewBinding 本身的用法，有两种使用情况：

- #### include 的布局不含 merge 标签。

首先要给 include 的布局增加一个 id。

```xml
<include
    android:id="@+id/toolbar"
    layout="@layout/layout_toolar" />
```

这样就可以通过父布局的绑定对象拿到子布局的绑定对象了。

```kotlin
binding.apply {
  toolbar.tvTitle.text = title
}
```

- #### include 的布局包含 merge 标签。

这和前面用法有点不一样，不能给 include 标签增加 id。

要用子布局绑定类的 bind() 方法传入父布局的根布局去获取绑定对象。

```kotlin
val mergeBinding = LayoutMergeBinding.bind(binding.root)
```

## 2. 为什么在 Fragment 使用 ViewBinding 时，要在 onDestroyView() 清理绑定对象？

因为 Fragment 的存在时间比其视图长，就是 onDestroyView() 把视图销毁了，Fragment 可能还没走 onDestroy()，此时绑定对象还持有着视图，而这个本该被释放回收的 View 在 onDestroyView() 后还存在内存中，并未及时的释放，这是不合理的。

那么不释放会导致什么问题呢？其实大多数情况下不释放绑定对象也不会报错，个人目前想到的是未及时释放内存，在性能方面有一丢丢影响，不知道会不会还有其它隐患，后续遇到的话再进行补充。反正在 onDestroyView 释放了总没错，官方也是这么要求的。本库的 Fragment 拓展函数会按照官方要求自动释放绑定对象。

## 3. 使用拓展函数的方式出现了布局未加载出来的情况

因为委托会延时加载，只有用到了 binding 对象时才会设置布局。对于这种不会第一时间用到 binding 对象的情况，比如点击按钮后才使用 binding 对象，可以在构造函数传入布局 id 或者手动设置布局。

这是用委托进行封装的一个不那么完美的地方，有的情况还需要用到布局 id。如果比较强迫症觉得用了绑定类就不应该再出现布局 id，二者应该只存在其一，那么可选择[改造基类](https://github.com/DylanCaiCoding/ViewBindingKtx/wiki/%E6%94%B9%E9%80%A0%E5%9F%BA%E7%B1%BB-(Kotlin))的方式。
