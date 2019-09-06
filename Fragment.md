##添加Fragment的方法
1.直接在xml中声明

2.

##abLayout+ViewPager+Fragment实现今日头条的效果
1.PagerAdapter是一个抽象类，它有两个实现子类供我们使用，分别是FragmentStatePagerAdapter和FragmentPagerAdapter。

### viewpaperq切换页面两种方法
1.myViewPager.setCurrentItem(0);
2.OnPageChangeListener这个接口需要实现三个方法：（onPageScrollStateChanged，onPageScrolled ，onPageSelected）滑动监听器OnPageChangeListener置一个ViewPager的侦听事件，当左右滑动ViewPager时菜单栏被选中状态跟着改变

1.onPageScrollStateChanged(int arg0) 此方法是在状态改变的时候调用。最后调用其中arg0这个参数有三种状态（0，1，2）

arg0 ==1的时表示正在滑动，arg0==2的时表示滑动完毕了，arg0==0的时表示什么都没做当页面开始滑动的时候，三种状态的变化顺序为1-->2-->0

2、onPageScrolled(int arg0,float arg1,int arg2) 当页面在滑动的时候会调用此方法，在滑动被停止之前，此方法回一直被调用。

其中三个参数的含义分别为：

arg0 :当前页面，及你点击滑动的页面

arg1:当前页面偏移的百分比

arg2:当前页面偏移的像素位置 

onPageSelected(int arg0) 此方法是页面跳转完后被调用，arg0是你当前选中的页面的Position（位置编号）

3.viewPager.setOffscreenPageLimit(int limit);上述函数则是设置缓存Fragment的数量