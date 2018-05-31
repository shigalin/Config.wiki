## 关于Quantumult规则和Policy的Tips
* ### 问：新建Static Policy、Latency Policy、SSID Policy为什么不生效？
  ### 答：生效的方法分两种情况。
  #### 使用订阅规则的情况下，进入Settings-Favorites中，找到订阅的规则，左滑选择Replace。这是平时更新规则的动作，同时也是选择Policy。  
  #### 诚如下图文字所说，**不懂就默认不选，出现DIRECT字眼的就选择DIRECT**。如果你新建了一个SSID Policy，那不代表生效。如果你想使SSID Policy生效，你必须去指定它，因为对应的规则走指定的Policy，例如HOST-SUFFIX,yahoo.com,✔️PROXY。  
  #### 如下图所示，带emoji表情的依次是Static、Latency、SSID。  
  #### 不同使用者的需求不同，之所以有如此多选项就是因为有些人Netflix需要选择一种Policy，Apple服务需要选择一种Policy。如果你只需要一种Policy，那就把**所有选择PROXY的**改成你需要的Policy，不管是改成Static、Latency或者SSID。如果你不懂，出现建议选择DIRECT的还是选择DIRECT，以免造成不必要的麻烦。
  #### 最后记得点OK。
  #### 选择Policy的原理很简单，就是批量替换。例如HOST-SUFFIX,netflix.com,PROXY这是Netflix服务，如果Netflix选择了✔️NETFLIX，即规则变成了HOST-SUFFIX,netflix.com,✔️NETFLIX。  
  ![更新规则及选择Policy](https://github.com/shigalin/Config/raw/master/Pic/updateRules.JPG)  
  #### 如果没有订阅规则，规则只是在本地的。进入Settings-Filter，点击右上角的铅笔图标，出现编辑框。
  #### 就跟我上面说的原理一样，就是批量替换。填入老的Policy和新的Policy，实现替换即可。
  ![批量替换](https://github.com/shigalin/Config/raw/master/Pic/updatePolicy.JPG)

* ### 问：为什么我没有Switch按钮？
  ### 答：新建一个Static Policy就可以激活Switch。点击Switch是一个选择面板，多个Static可以左右滑动。

* ### 问：为什么我地图上显示的节点不是我选择的？
  ### 答：地图上显示的是PROXY策略的选择的节点。（待更新）

* ### 问：Quantumult可以测速吗？
  ### 答：网速是不能测，但是测试网络是否通可以的。
  #### 第一种方法，进入Statistics—Server Status测速


