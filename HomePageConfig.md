welcome scan homepageconfig page.
### 主页面配制说明 
采用 activity 承载不同的fragment 来切换显示tab页面

首先是
```
//获取 fragmentManager 
FragmentManager fm = getFragmentManager();
//开启 transcaton
FragmentTransaction ft = fm.beginTransaction();

```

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
接下来就是判断显示当前的Frament页面

```
 if (TextUtils.equals(tag, mHeaderTagHomeBookList) )) {     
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

### FragmentManager概述
#### FragmentManager  是管理activity中的fragments 
获取方法 getFragmentManager() 或者 getSupportFragmentManager()
#### FragmentManager常用的方法有

```
1.//根据ID来找到对应的Fragment实例，主要用在静态添加fragment的布局中，因为静态添加的fragment才会有ID 
	manager.findFragmentById();  
2.//根据TAG找到对应的Fragment实例，主要用于在动态添加的fragment中，根据TAG来找到fragment实例  
	manager.findFragmentByTag();
3. //获取所有被ADD进Activity中的Fragment
	manager.getFragments();
	
4.//是弹出默认的最上层的栈顶内容
	popBackStack();  
5.//参数int id是当提交变更时transaction.commit()的返回值
  //flags有两个取值：0或FragmentManager.POP_BACK_STACK_INCLUSIVE
  //    0 当取值0时，表示除了参数一指定这一层之上的所有层都退出栈，指定的这一层为栈顶层
  //      当取值POP_BACK_STACK_INCLUSIVE时，表示连着参数一指定的这一层一起退出栈
	popBackStack(int id, int flags);  
6. 
    popBackStack(String name, int flags); 
7.
   popBackStackImmediate() 
8.    
	popBackStackImmediate(String tag)  
9.	
	popBackStackImmediate(String tag, int flag)  
10.	
	popBackStackImmediate(int id, int flag) 
11.//回退栈监听
//添加监听器
addOnBackStackChangedListener(listener);
//移除监听器
removeOnBackStackChangedListener(listener);//移除监听器



```

### FragmentTransaction 
#### FragmentTransaction是对当前的Fragment来进行管理，包括add,remove,replace
#### FragmentTransaction 常用的方法有
```
1、
	//将一个fragment实例添加到Activity的最上层 
	//参数一 将要fragment盛装的container
	//参数二 所要使用的fragment
	//参数三 fragment的标识，可通过findragmentByTag(tag) 根据这个tag 来找到这个fragment
	add(int containerViewId, Fragment fragment, String tag);  
2、
	//将一个fragment实例从Activity的fragment队列中删除  
	remove(Fragment fragment);  
3、	
	//替换containerViewId中的fragment实例，注意，它首先把containerViewId中所有fragment删除，然后再add进去当前的fragment  
	/*
	*使用replace来切换页面，那么在每次切换的时候，Fragment都会重新实例化，重新加载一边数据，这样非常消耗性能和
	*用户的数据流量。
   *这是因为replace操作，每次都会把Container中的现有的fragment实例清空，然后再把指定的fragment添加进去，
   *就就造成了在切换到以前的fragment时，就会重新实例会fragment
	**/
	replace(int containerViewId, Fragment fragment); 
	
4、
    //将fragment添加到栈中，tag是这个fragment的一个标识
    addToBackStack(String tag); 
5、
   //将指定的fragment隐藏不显示
	hide(Fragment fragment); 
	//将以前hide()过的fragment显示出来 
	show(Fragment fragment);  
6、
    /*
     *detach() 方法会将view与fragment分离，将此将view从viewtree中删除！
     *而且将fragment从Activity的ADD队列中移除！所以在使用detach()后，
     *使用fragment:isAdded()返回的值是false；但此fragment实例并不会删除，
     *此fragment的状态依然保持着使用，所以在fragmentManager中仍然可以找到，即通过
     *FragmentManager::findViewByTag()仍然是会有值的。
     **/
    detach()
    
7、
    /**
    *这个方法与detach()所做的工作相反，
    *它一方面利用fragment的onCreateView()来重建视图，
    *一方面将此fragment添加到ADD队列中;
    *这里最值得注意的地方在这里：由于是将fragment添加到ADD队列，所以只能添加到列队头部，
    *所以attach()操作的结果是，最新操作的页面始终显示在最前面！
    *由于这里会将fragment添加到Activity的ADD队列中，所以在这里调用fragment::isAdded()将返回True
    **/
    attach()




```
### 案例
```
1.	FragmentManager manager = getSupportFragmentManager();  
2.	FragmentTransaction transaction = manager.beginTransaction();  
3.	Fragment1 fragment1 = new Fragment1();  
4.	transaction.add(R.id.fragment_container, fragment1);  
5.	transaction.commit(); 

```
Fragment的基本使用方法 
	•	1.获取到FragmentManager，在V4包中通过getSupportFragmentManager，在系统中原生的Fragment是通过getFragmentManager获得的。
	•	2.开启一个事务，通过调用beginTransaction方法开启。
	•	3.向容器内加入Fragment，一般使用add或者replace方法实现，需要传入容器的id和Fragment的实例。
	•	4.提交事务，调用commit方法提交

### getActivity() 引用问题
* 在Fragment中常常需要使用到content对象，大多数的时候可能你遇到过getActivity()返回null，或者平时运行完好的代码，在“内存重启”之后，调用getActivity()的地方却返回null，报了空指针异常。
* 大多数情况下的原因：你在调用了getActivity()时，当前的Fragment已经onDetach()了宿主Activity。比如：你在pop了Fragment之后，该Fragment的异步任务仍然在执行，并且在执行完成后调用了getActivity()方法，这样就会空指针;
#### 解决方法
* 用getContext()替代getActivity()
* 定义全局变量 Context ,在onAttach方法中进行初始化

```
  Context context;
  
  @Override
  
  public void onAttach(Activity activity) {
  
      super.onAttach(activity);
      
      this.context=activity;
      
  }
```

### 利用savedInstanceState来进行优化创建
* 1

```
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        FragmentManager fm = getSupportFragmentManager();
        FragmentTransaction ft = fm.beginTransaction();

        FirstFragment firstFragment;
        if (savedInstanceState==null) {
            firstFragment=new FirstFragment();
            ft.add(R.id.fl_fragment, firstFragment, "FirstFragment");
        }else {
            firstFragment = (FirstFragment) fm.findFragmentByTag("FirstFragment");
        }

    }
```

* 2 	在 Activity 提供的 onAttachFragment() 方法中处理

```
 @Override
 public void onAttachFragment(Fragment fragment) {
        super.onAttachFragment(fragment);
        if (fragment instanceof  FirstFragment){
            firstFragment = (FirstFragment) fragment;
        }
   }

```

* 3 创建Fragment时进行判断

```
		Fragment fragment = getSupportFragmentManager().findFragmentByTag("FirstFragment");
        if (fragment==null) {
            firstFragment =new FirstFragment();
            ft.add(R.id.fl_fragment, firstFragment, "FirstFragment");
        }else {
            firstFragment = (FirstFragment) fragment;
        }

```



