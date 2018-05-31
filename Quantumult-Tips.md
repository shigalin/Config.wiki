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
  #### 如下图所示，这是一个Static Policy，为Netflix建立的Policy，添加的选项可以是Latency或者是单节点，SSID甚至是另一个Static也是可以的。
  #### 有什么用？以下图为例，当我准备Netflix换区的时候，我并不需要去替换规则中的Policy，切换操作即可。比如HOST-SUFFIX,netflix.com,✔️NETFLIX不变，因为✔️NETFLIX可以再去指向不同的地方。与之相反的就是Shadowrocket，在配置文件中只能选择单节点，DOMAIN-SUFFIX,netflix.com,HK，如果想切换成美区，要么把规则改成DOMAIN-SUFFIX,netflix.com,US或者是将名为HK的节点信息改成US的。
  <div align="center"><img src="https://github.com/shigalin/Config/raw/master/Pic/IMG_3086.PNG"  width="50%"></div>

* ### 问：为什么我地图上显示的节点不是我选择的？
  ### 答：地图上显示的是PROXY策略的选择的节点或第一个Customized Policy选择的节点。
  #### 在下图（左）中属于默认状态，地图显示的是PROXY策略选择的节点。如果你不是以PROXY为主要策略的话，可以点击被圈的"PROXY"选择隐藏PROXY。
  #### 原先的"PROXY"变成了"Automatic Speed Test(Total)"即地图显示这个Policy选择的节点，该Policy为Customized Policy排序第一的Policy，可以是Static、SSID或者是Latency，如下图（右）。
  ![隐藏PROXY](https://github.com/shigalin/Config/raw/master/Pic/IMG_3085.JPG)
* ### 问：Quantumult可以测速吗？
  ### 答：网速是不能测，但是测试网络是否通可以的。
  #### 第一种方法，进入Statistics—Server Status测速


