## 1、培训内容的markdown文件

更新SVN仓库，查看：  PPT/技术平台组/React-Native/React Native（二）  
https://192.168.117.81/svn/Training

## 2、react-native-extra-dimensions-android Android编译问题

编译如果出现：

```js
Could not resolve all dependencies for configuration ':app:_debugApk'.
   > A problem occurred configuring project ':react-native-extra-dimensions-android'.
      > The SDK Build Tools revision (23.0.1) is too low for project ':react-native-extra-dimensions-android'. Minimum required is 25.0.0
```


**<font color=red>解决：</font>**

>
* `工程根目录/node_modules/react-native-extra-dimensions-android/android/build.gradle`
* 修改：
	* compileSdkVersion 26
	* buildToolsVersion "26.0.3"
* 与`工程根目录/android/build.gradle`版本保持一致
* 然后重新 `react-native run-android `


## 4、作业

迭代上期的Demo，实现一个FlatList列表，带数据请求，页面刷新，（可以自己找API写其他的列表页面，比如豆瓣电影）

```
//URL:
https://api.baishop.com/api/Goods/Items?Cid=db509a7f-9599-4fa4-8d4f-316aaa67f813&Size=4&Page=1&Sort=0

//Headers：
deviceNo:F2937CCC-7E12-4E47-8775-8283D7DB2D89
DevicePlatform:iOS
salePlatformId:60CBE5FE-71A7-4660-9BEC-1422227D6ADB
AppVersion:1.9.0
```

#####页面参考：

<img src="https://ws4.sinaimg.cn/large/72ebc0edgy1fvqij389akj20ku112kbw.jpg" alt="image" width="50%" height="50%">



