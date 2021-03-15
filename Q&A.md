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

## 2. 使用拓展函数的方式出现了布局未加载出来的情况

因为用了委托，所以用到 binding 对象时才会设置布局。对于这种不会第一时间用到 binding 对象的情况，比如点击按钮后才使用 binding 对象，可以在构造函数传入布局 id。

这是用委托进行封装的一个不那么完美的地方，有的情况还需要用到布局 id。如果比较强迫症觉得用了绑定类就不应该再出现布局 id，二者应该只存在其一，那么可选择[改造基类](https://github.com/DylanCaiCoding/ViewBindingKtx/wiki/%E6%94%B9%E9%80%A0%E5%9F%BA%E7%B1%BB-(Kotlin))的方式。
