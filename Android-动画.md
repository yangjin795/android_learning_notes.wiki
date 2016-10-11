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
可以使用 ValueAnimator, ObjectAnimator，AnimatorSet，ViewPropertyAnimator 或者 XML

####直接使用ValueAnimator
创建一个ValueAnimator, 制定初始值，终止值和Duration，然后 start

    ValueAnimator animation = ValueAnimator.ofFloat(0f, 1f);
    animation.setDuration(1000);
    animation.start();

可以看出来，这时，这个动画并没有和任何对象的任何参数关联。需要自己实现ValueAnimator 的 Listener（），监听事件，然后再改变对象的参数值，并刷新，常用的Listener有 ValueAnimator.AnimatorUpdateListener，示例：

    ValueAnimator va = ValueAnimator.ofInt(0, height);
    va.setDuration(700);
    va.setInterpolator(new LinearInterpolator());
    va.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
        public void onAnimationUpdate(ValueAnimator animation) {
            Integer value = (Integer) animation.getAnimatedValue();
            v.getLayoutParams().height = value.intValue();
            v.requestLayout();
        }
    });
    va.start()

#### 使用ObjectAnimator
ObjectAnimator 可以直接将 动画和 对象的属性关联起来：

    ObjectAnimator anim = ObjectAnimator.ofFloat(foo, "alpha", 0f, 1f);
    anim.setDuration(1000);
    anim.start();

ObjectAnimator会调用对象的 Setter方法来set行的value，如果setter 函数没有实现刷新屏幕的操作，则还是需要自己去实现Listener来刷新屏幕。

#### 使用 AnimatorSet 同时执行多个动画
AnimatorSet可以实现：
* Set内部动画的先后顺序
* Set内部动画同时执行
* Set之间的先后顺序

如下面的示例：
1. 先执行 bounceAnim
2. 再同时执行 squashAnim1，squashAnim2，stretchAnim1
3. 执行 bounceBackAnim
4. 最后执行 fadeAnim

    AnimatorSet bouncer = new AnimatorSet();
    bouncer.play(bounceAnim).before(squashAnim1);
    bouncer.play(squashAnim1).with(squashAnim2);
    bouncer.play(squashAnim1).with(stretchAnim1);
    bouncer.play(bounceBackAnim).after(stretchAnim1);
    ValueAnimator fadeAnim = ObjectAnimator.ofFloat(newBall, "alpha", 1f, 0f);
    fadeAnim.setDuration(250);
    AnimatorSet animatorSet = new AnimatorSet();
    animatorSet.play(bouncer).before(fadeAnim);
    animatorSet.start();

#### 使用 ViewPropertyAnimator
ValuePropertyAnimator使得同时改变一个对象的多个View属性更加方便，示例，下面的代码同时修改myView的 x 和 y 坐标：

    myView.animate().x(50f).y(100f);

#### 使用 XML 定义动画
XML 支持以下动画：

* ValueAnimator : <animator>
* ObjectAnimator : <objectAnimator>
* AnimatorSet : <set>

下面的例子完成的动画是，先执行第一个set中的动画，然后再执行第二个set中的动画，第一个 set 中包含两个动画，x和y坐标的变化：

    <set android:ordering="sequentially">
        <set>
            <objectAnimator
                android:propertyName="x"
                android:duration="500"
                android:valueTo="400"
                android:valueType="intType"/>
            <objectAnimator
                android:propertyName="y"
                android:duration="500"
                android:valueTo="300"
                android:valueType="intType"/>
        </set>
        <objectAnimator
            android:propertyName="alpha"
            android:duration="500"
            android:valueTo="1f"/>
    </set>   
