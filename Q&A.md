大家如果看完了 Wiki 还有疑问可以提 [issues](https://github.com/DylanCaiCoding/ViewBindingKtx/issues/new)，我会把一些常见的问题收录进来。

## include 的布局怎么使用 ViewBinding？

以下是 ViewBinding 本身的用法，有两种使用情况：

#### 1. include 的布局不含 merge 标签。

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

#### 2. include 的布局包含 merge 标签。

这和前面用法有点不一样，不能给 include 标签增加 id。

要用子布局绑定类的 bind() 方法传入父布局的根布局去获取绑定对象。

```kotlin
val mergeBinding = LayoutMergeBinding.bind(binding.root)
```