welcome scan the pages

### Activity 转场动画 
#### 方式一  设置Activity的打开与退出的样式方式

activity 中的样式
```
<activity
    android:name=".main.person.activity.MyReadHistoryActivity"
    android:theme="@style/AnimActivityTheme"
    />
```
定义 style  AnimActivityTheme 
```
<style name="FeelyouWindowAnimTheme" parent="@android:style/Animation.Activity">
    <!-- 当我们从 A1 启动 A2 时，A2 出现在屏幕上 -->
    <item name="android:activityOpenEnterAnimation">@anim/a1_a2_a2_in_open</item>     
    <!-- 当我们从 A1 启动 A2 时，A1 从屏幕上消失-->
    <item name="android:activityOpenExitAnimation">@anim/al_a2_a1_out</item>     
    <!--当我们从 A2 退出回到 A1 时，A2 从屏幕上消失-->
    <item name="android:activityCloseEnterAnimation">@anim/al_a2_a2_out</item>     
    <!--当我们从 A2 退出回到 A1 时，A1 出现在屏幕上-->
    <item name="android:activityCloseExitAnimation">@anim/al_a2_a1_in</item>
</style> 
 <style name="AnimActivityTheme">
    <item name="android:windowAnimationStyle">@style/FeelyouWindowAnimTheme</item>
</style> 

```
在anim文件夹中定义动画文件
```

<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="830">     
    <translate
        android:duration="830"
        android:fromXDelta="00%"
        android:fromYDelta="0"         android:toXDelta="100%"
        android:toYDelta="0">
    </translate>     
    <alpha
        android:duration="830"
        android:fromAlpha="1.0"
        android:toAlpha="0.0"/>
</set>

```

