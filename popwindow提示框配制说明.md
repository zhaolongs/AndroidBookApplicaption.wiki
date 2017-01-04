welcome scan popwindow提示框配制说明

### 1 基本配制 
#### 1.1 加载主体View 
```
 private View getView(){
    return View.inflate(App.mContext,R.layout.pop2_main_layout,null);
}
```
#### 1.2 创建视图
```
View view = getView();
// 创建PopupWindow实例,200,LayoutParams.MATCH_PARENT分别是宽度和高度
mPopupWindow = new PopupWindow(view, ViewGroup.LayoutParams.MATCH_PARENT, 
ViewGroup.LayoutParams.MATCH_PARENT, true);

```
#### 1.3 基础配制 
```
//焦点设置
mPopupWindow.setFocusable(true);
//设置点击背景不消失
mPopupWindow.setOutsideTouchable(true);

```
#### 1.4 显示视图 
```
public void show(View view){
       if (mPopupWindow == null) {
           return;
       }

       //显示
       mPopupWindow.showAtLocation(view,Gravity.NO_GRAVITY, 0, 0);
}
```

### 2 pop提示框窗口进行与退出动画设置
#### 2.1 anim 目录创建popwindow弹入与弹出的动画
##### 2.1.1 pop_in.xml
这里是设置的pop窗口从视图的底部弹出来
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android" >
    <translate
        android:fromXDelta="0"
        android:fromYDelta="100%"
        android:toXDelta="0"
        android:duration="200"
        android:toYDelta="0" >
    </translate>
    <alpha
        android:duration="300"
        android:fromAlpha="0.2"
        android:toAlpha="1.0"/>
</set>

```

##### 2.1.2 pop_out.xml

这里是设置的pop窗口向视图的底部弹回去
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android" >
    <translate
        android:fromXDelta="0"
        android:fromYDelta="0%"
        android:toXDelta="0"
        android:duration="200"
        android:toYDelta="100%" >
    </translate>
    <alpha
        android:duration="300"
        android:fromAlpha="1.0"
        android:toAlpha="0.0"/>
</set>

```

#### 2.2 styles.xml中设置pop窗口弹出与弹入动画样式

```
    <style name="pop2_from_bottom_anim_style">
        <item name="android:windowEnterAnimation">@anim/pop_in</item>
        <item name="android:windowExitAnimation">@anim/pop_out</item>
    </style>
```

#### 2.3 加载pop视图时候，设置动画
```
// 设置透明背景
mPopupWindow.setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));
//设置动画
mPopupWindow.setAnimationStyle(R.style.pop2_from_bottom_anim_style);
```

