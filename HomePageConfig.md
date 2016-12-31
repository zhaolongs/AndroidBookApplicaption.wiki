welcome scan homepageconfig page.
### 主页面配制说明 
采用 activity 承载不同的fragment 来切换显示tab页面
<ul>
<li>
首先是
```
//获取 fragmentManager 
FragmentManager fm = getFragmentManager();
//开启 transcaton
FragmentTransaction ft = fm.beginTransaction();

```
</li>
<li>
可以为fragment 的切换设置属性动画
```
//设置切换动画
if (TextUtils.equals(tag, mHeaderTagHomeBookList)) {
    ft.setCustomAnimations(
            R.animator.home_book_list_show,
            R.animator.home_book_list_hide,
            R.animator.back_from_in,
            R.animator.back_from_out);
} else if (TextUtils.equals(tag, mTagHomeBookClass)) {
    ft.setCustomAnimations(
            R.animator.from_right,
            R.animator.to_left,
            R.animator.back_from_in,
            R.animator.back_from_out);
} else {
 }
```
在这里是 给不用的Frament 设置了不同的进入与退出的动画 
</li>
<li>
接下来就是从frament管理 栈中取出固定标签的frament 
```
Fragment mHomeBookListFrament = fm.findFragmentByTag(mHeaderTagHomeBookList);
Fragment mHomeBookClassFrament = fm.findFragmentByTag(mTagHomeBookClass);
Fragment mFindMainFrament = fm.findFragmentByTag(mTagFindFrament);
Fragment mForumMainFrament = fm.findFragmentByTag(mTagFroumFrament);
Fragment personMainFrament = fm.findFragmentByTag(mTagPersonFrament);
Fragment mLoginFrament = fm.findFragmentByTag(mLoginFramentTag); 
```
我这里是取出了 五个 frament
</li>
<li>
将其全部隐藏
```
if (mLoginFrament != null) {
    ft.hide(mLoginFrament);
}
if (mHomeBookListFrament != null) {
    ft.hide(mHomeBookListFrament);
}
if (mHomeBookClassFrament != null) {
    ft.hide(mHomeBookClassFrament);
}
if (mFindMainFrament != null) {
    ft.hide(mFindMainFrament);
} if (mForumMainFrament != null) {
    ft.hide(mForumMainFrament); }
if (personMainFrament != null) {
    ft.hide(personMainFrament);
}

```
</li>
<li>
接下来就是判断显示当前的Frament页面
``` if (TextUtils.equals(tag, mHeaderTagHomeBookList) )) {     
    if (mHomeBookListFrament == null) {         
        mHomeBookListFrament = new HomeBookListFrament();         
        ft.add(R.id.id_fl_main_content, mHomeBookListFrament, mHeaderTagHomeBookList)
        .addToBackStack(mHeaderTagHomeBookList);     
    } else {         
        ft.show(mHomeBookListFrament);     
    } 
}
  ... ... ... 
 
    } else if (TextUtils.equals(tag, mLoginFramentTag)) {     
            if (mLoginFrament == null) {         
            mLoginFrament = new LoginFrament("person");         
            ft.add(R.id.id_fl_main_content, mLoginFrament, mLoginFramentTag).addToBackStack(mLoginFramentTag);     
        } else {         
            ft.show(mLoginFrament);     
        }  
    }
         ft.commit();

```
最后 commit 
</li>
</ul>

