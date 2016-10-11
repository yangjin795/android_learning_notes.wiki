##分类：
Android Animation 分为 **Property Animation**, **View Animation** 和 **Drawable Animation** 三种。

##Property Animation
###介绍
这种类型的动画，是通过在一段时间内改变某个对象的某个属性，比如：位置，尺寸，颜色等等。
![](https://developer.android.com/images/animation/animation-linear.png)

在使用Property Animation的时候，我们需要指定：
* 属性是什么：位置，尺寸，颜色等等
* 属性变化的区间：From , To
* 属性变化的时间：Duration

还能够指定：
* 属性值经过时间如何变化，也就是变化的函数，可以是：线性变化，加速变化，减速变化等
* 重复的次数
* 多长时间变化一次，比如每10秒钟，每分钟等。
###相关的类
* ValueAnimator: 这个类记录了动画进行过程中的时间，以及在某个时间，属性值是多少。
* TimeInterpolator: 是一个 Interface, 继承这个接口的类 描述属性值随着时间变化的函数：线性，减速，加速等。实现类如：AccelerateDecelerateInterpolator
* TypeEvaluator: 也是一个 Interface, 继承这个接口的类描述了属性值如何计算。实现类如：IntEvaluator

###如何使用
####直接使用ValueAnimator
