
## Android初探之Activity

Android系统四大组件分别是活动（Activity），服务（Service），广播接收器（BroadcastReceiver）和内容提供器（ContentProvider)  
安卓App的开发，对于用户来说，最直接看到的就是Activity了。Activity作为四大组件之首，也是我们学习安卓App开发最先开始学习的。 

#### **开发环境**
一般现在我们使用的开发工具都是android-studio，可以在官网直接进行下载，也可以在它的中文社区进行下载：
http://www.android-studio.org/  
 怎么进行环境配置，请自行百度，这里就不多说了。


#### **如何启动一个Activity**
我们知道，当我们新建一个项目的时候，系统会为我们创建一个MainActivity，这是程序的开启展示的第一个界面。很多时候，只有一个界面是不够的，怎么启动第二个Activity呢？
有两种方法：显示启动和隐式启动
显示启动需要明确指定被启动对象的组件信息，包括包名和类型：

    startActivity(new Intent(MainActivity.this,Main2Activity.class));

我们可以看到这里我们使用了Intent。  
Intent是Android程序中各组件之间进行交互的一种重要方式，它不仅可以指明当前组件想要执行的动作，还可以在不同组件之间传递数据。Intent一般可以用于启动活动，启动服务以及放松广播。  
其实我们说的显示启动和隐式启动，就是Intent的显示Intent和隐式Intent。  
上面代码用的是显示Intent，用的是它的一个构造方法：

     @param packageContext A Context of the application package implementing
     * this class.
     * @param cls The component class that is to be used for the intent.
     *
     * @see #setClass
     * @see #setComponent
     * @see #Intent(String, android.net.Uri , Context, Class)
     */
    public Intent(Context packageContext, Class<?> cls) {
        mComponent = new ComponentName(packageContext, cls);
    }
    
第一个参数Context要求提供一个启动活动的上下文，其实也就是该应用程序包的Context的实现类。  
第二个参数Class则是指定想要启动的目标活动。  

隐式启动需要明确指定组件信息。  
隐式调用需要Intent能够匹配目标组件的IntentFilter中所设置的过滤信息，如果不匹配将无法启动目标组件。  
IntentFilter中的过滤信息有action，category，data。  
首先怎么使用隐式调用：  
首先我们在Mainfest中添加如下代码：  

    <activity android:name=".Main2Activity">

            <intent-filter>
                <action android:name="com.example.asusl.searchactivity.main2acitivity"/>
                <category android:name="android.intent.category.DEFAULT"/>
            </intent-filter>

        </activity>

在action标签中我们指明了当前活动可以响应的action，而category标签则包含了一些附加信息，更精确地指明了当前的活动能够响应的Intent中还可能带有的category。只有action和category中的内容能够同时匹配上Intent中指定的action和category，这个活动才能响应该activity。  

    startActivity(new Intent("com.example.asusl.searchactivity.main2acitivity"));

通过上面的代码，我们就可以隐式启动activity。  
上面我们说到，action和category必须同时匹配才可以，可以我们写的代码中并没有添加category，这是因为"android.intent.category.DEFAULT"是一种默认的category，在调用startActivity（）方法的时候会自动将这个category添加到Intent。

#### **IntentFilter的匹配规则**

     <activity android:name=".Main2Activity">

            <intent-filter>
                <action android:name="com.example.asusl.searchactivity.main2acitivity"/>
                <category android:name="android.intent.category.DEFAULT"/>
            </intent-filter>

            <intent-filter>
                <action android:name="android.intent.action.SEND_MULTIPLE"/>
                <action android:name="android.intent.action.SEND"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="com.example.asusl.searchactivity.category"/>
                <data android:mimeType="image/*"/>
                <data android:mimeType="video/*"/>
                <data android:mimeType="application/vnd.google.pane+jpg"/>
            </intent-filter>

        </activity>

上面我们说到在隐式启动Activity的时候，需要Intent能够匹配目标组件的IntentFilter才能成功启动Activity。  
只有一个Intent同时匹配action，category，data才能算完全匹配，只有完成匹配才能成功启动目标activity。  
一个activity中可以有多个IntentFilter，只要一个Intent可以和其中的任何一个IntentFilter完全匹配，就可以成功启动该activity。  
1. action匹配规则：  
action是一个字符串，系统预定义了一些action，同时我们也可以自己在应用中定义自己的action。action的匹配规则是Intent中的action必须和过滤规则中的action匹配，这里说的匹配是指action 的字符串值完全一样。一个过滤规则中可以有多个action，那么只要Intent中的action能够和过滤规则中的任何一个action相同即可匹配成功。根据上面代码，也就是只要Intent的值是android:name="android.intent.action.SEND_MULTIPLE"和android:name="android.intent.action.SEND"中的一个就可以。  
2. category匹配规则：  
category是一个字符串，同样系统预定义了一些category，同时我们也可以自己在应用中自己定义。它和action的匹配规则相似，相似是在Intent中添加的category必须和IntentFilter中的任何一个匹配，不同的是，action必须加在Intent中，category不用，上面我们说过，在startActivity（）的时候，会默认添加DEFUALT这个category，同时，为了目标activity可以接收隐式调用，就应该在IntentFilter中加上android.intent.category.DEFAULT。  
3. data匹配规则：  
data的匹配规则和action类似，如果过滤规则中定义了data，那么Intent中必须也要定义可匹配的data。  
首先我们先看看data的语法：  

![](http://img.blog.csdn.net/20171211210108305?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvcXFfMzYzOTEwNzU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)  
data由两部分组成，mimeType和URI，mineType媒体类型，比如image/jpeg，audio/mpeg4-geneic和video/*，可以表示图片，文本，视频等不同的媒体格式 。  
URI的结构：  
![](http://img.blog.csdn.net/20171212194808637?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvcXFfMzYzOTEwNzU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)  

例子：  
![](http://img.blog.csdn.net/20171212195338036?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvcXFfMzYzOTEwNzU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)  

- Scheme：URI的模式，比如http，file，content等，如果URI中没有指定scheme，那么整个URI是无效的。
- Host：URI的主机名，比如www.baidu.com
- Port：URI中的端口号，比如80，仅当URI中指定了schmee和host，port才有意义。
- Path，pathPattern，和pathPrefix，这三个参数表示路径信息，其中path表示完整信息，pathPattern也表示完整信息，但是它里面可以包含通配符“”，“”表示0个或者多个任意字符，需要注意的是，由于正则表达式的规范，如果想表示真实的字符串，那么“”要写成“\”，“\”要写成“\\”；pathPrefix表示路径的前缀信息

例子： 

	` <activity android:name=".SecondActivity">

            <intent-filter>
                <action android:name="com.vivian.fighting"/>
                <action android:name="com.vivian.world"/>
                <category android:name="com.vivian.f1"/>
                <category android:name="com.vivian.f2"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:mimeType="text/plain"
                      android:scheme="file"
                       android:host="www.baidu.com"
                    />
                <data android:mimeType="image/jpeg"
                    android:scheme="file"
                    android:host="www.baidu.com"
                    />
            </intent-filter>

 	Intent intent = new Intent();
	intent.setAction("com.vivian.fighting");
	intent.addCategory("com.vivian.f1");
	intent.setDataAndType(Uri.parse("file://www.baidu.com"),"text/plain");
	startActivity(intent);
`    

> 总结：
> action，category，data都是只要能和过滤规则中的任何一个匹配成功就可以，只是action是必须有的，如果过滤规则中有data，也是必须存在的。  category不是必须加的  
> 一个Activity要能接受隐式调试，就必须有DEFAULT那个category。  


#### **Activity声明周期**

![](http://img.blog.csdn.net/20170924154428729?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvcXFfMzYzOTEwNzU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

正常情况下，activity会经历上图的过程：


- onCreate（）：表示activity正在被创建，这是生命周期的第一个方法。在这个方法中，我们可以做一些初始化的操作，这个方法中使用setContentView（）去加载界面资源。
- onStart（）：表示activity正在被启动，这个activity已经可见了，但是还没有出现在前台，所以不能和用户进行交互。这个可以理解为activity已经可见了，但是我们看不到。
- onResume（）：表示activity已经可见了，并且出现在了前台并可以与之交互。
- onPause():表示activity正在停下，正常情况下，onStop会紧接着被调用。在特殊情况下，如果在这个时候，又重新返回了该activity，就会调用onResume。如果是新activity被启动，那么要该activity的onPause执行完后，新activity的onResume才会执行。
- onStop（）：表示activity即将停止，可以做一些回收工作。
- onDestroy（）：表示activity即将被销毁。这是activity的最后一个回调，我们可以在这里做一些资源的回收和释放。
- onRestart（）：表示activity正在被重启。一般情况下，当activity从不可见变成可见的时候，onRestart就会被调用。这种情况一般出现在用户用Home键切换到桌面或者打开一个新的activity。


> 注意：
> 当用户打开新的activity或者切换到桌面的时候，回调是onPause->onStop，但是如果采用了透明主题，那么当前的activity不会回调onStop
> 当用户按back键回退的时候，回调是onPause->onStop->onDestroy
> onStart和onStop是从activity是否可见来回调的。
> onResume和onPause是从activity是否处于前台来回调的。


####**Activity启动模式**
- standard： 标准模式，也是系统的默认模式。每次启动一个activity都会重新创建一个新的实例，不管这个实例是否已经存在。在这种模式下，谁启动了这个activity，那么这个activity运行在启动它的那个activity所在栈
- singleTop： 栈顶复用模式。在这种模式下，如果一个activity已经存在并且位于任务栈的栈顶，那么此activity不是被重新创建，同时它的onNewIntent方法会被调用，通过此方法的参数我们可以取出当前请求的信息，但是此activity的onCreate，onStart不会被系统调用，因为它没有发生改变。
- singleTask：栈内复用模式。在这种模式下，如果一个activity在某个任务栈中存在，那么多次启动该activity，都不会创建新的实例，与singTop一样，系统也会回调onNewIntent方法，需要注意的是，如果该activity不在任务栈栈顶，那么启动它的时候，它上面的activity都会出栈，让它在栈顶显示。
- singleInstance：单实例模式。这是一种加强的singleTask模式，它除了具有singleTask模式所有特征以外，还加强了一点，就是具有此模式的activity会单独的放在一个任务栈中。只要这个activity在栈中，就不会创建新的实例，除非这个栈被系统销毁了。