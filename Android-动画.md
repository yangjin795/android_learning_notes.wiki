##分类：
Android Animation 分为 **Property Animation**, **View Animation** 和 **Drawable Animation** 三种。

##Proper Animation
###介绍
这种类型的动画，是通过在一段时间内改变某个对象的某个属性，比如：位置，尺寸，颜色等等。
![](https://developer.android.com/images/animation/animation-linear.png)

在使用Property Animation的时候，我们需要指定：
* 参数是什么：位置，尺寸，颜色等等
* 参数变化的区间：From , To
* 参数变化的时间：Duration

还能够指定：
* Value 经过时间如何变化，也就是变化的函数，可以是：线性变化，加速变化，减速变化等
* 重复的次数
* 多长时间变化一次，比如每10秒钟，每分钟等。
###相关的类

