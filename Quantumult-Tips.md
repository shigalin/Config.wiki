## 关于Quantumult规则和Policy的Tips
* ### 问：新建Static Policy、Latency Policy、SSID Policy为什么不生效？
  ### 答：生效的方法分两种情况。
  #### 使用订阅规则的情况下，进入Settings-Favorites中，找到订阅的规则，左滑选择Replace。这是平时更新规则的动作，同时也是选择Policy。  
  #### 诚如下图文字所说，**不懂就默认不选，出现DIRECT字眼的就选择DIRECT**。如果你新建了一个SSID Policy，那不代表生效。如果你想使SSID Policy生效，你必须去指定它，因为对应的规则走指定的Policy，例如DOMAIN-SUFFIX,yahoo.com,✔️PROXY。  
  #### 如下图所示，带emoji表情的依次是Static、Latency、SSID。  
  #### 不同使用者的需求不同，之所以有如此多选项就是因为有些人Netflix需要选择一种Policy，Apple服务需要选择一种Policy。如果你只需要一种Policy，那就把**所有选择PROXY的**改成你需要的Policy，不管是Static、Latency或者SSID。  
  #### 最后记得点OK。
![更新规则及选择Policy](https://github.com/shigalin/Config/raw/master/Pic/updateRules.JPG)


