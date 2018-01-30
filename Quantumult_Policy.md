## 我日常使用Quantumult三种Policy
### 基于TF（Build 410）
### 截图是老版本的，懒得换了

* **为什么使用Policy？对我来说就是在某个节点挂掉时对使用上最好不造成影响或者影响最小，不用去手动修改规则。当然不止这个作用。**
* 三种Policy有的可以互相嵌套，玩法很丰富，主要用法各不相同，可能有些人只用得到一个，有人需要两个，有的需要三个。
* 写了三种设置，第一种应该最具普遍性。

![三种Policy](https://cdn-pro.dprcdn.net/files/acc_56260/W8hr3Q)

### 介绍三种Policy和PROXY
> 1. **SSID Policy**：分别选择在WiFi和移动网络中使用的策略，也可以指定特定WiFi下的使用的策略。**注意**：策略可以是某个节点、Latency Policy、Static Policy、PROXY、DIRECT、REJECT。
> 2. **Latency Policy**：测速组，启动时测速，然后每20（也可选10）分钟测速一次。主要是选中几组节点进行URL测速，防止某个节点掉线而影响使用的情况。**注意**：测速，只是比较延迟，和实际的下载速度并没有关系。所以建议选择的时候最好是速度差不多的节点在一起，那种延迟低但是速度不快的最好不要选择。
> 3. **Static Policy**：按照中文理解是静态策略，这个策略是需要手动操作的，可以切换节点。
> 4. **PROXY是个特殊的存在，可以作为Latency Policy来使用，进入Settings—Policy—PROXY中选择需要测速的节点（最多10个）保存。当服务器数量不止一个的时候，PROXY可以作为Static Policy来切换节点，界面会出现一个Switch标签，点击之后左右切换，可以调用不同的Static Policy。**

### 使用前说明
> * 在Switch面板中可以切换节点（仅规则中含有PROXY策略或使用规则选中的Policy使用到PROXY策略时生效），当开启PROXY的测速时，切换节点也只是短时生效，因为到了时间，PROXY要进行下一轮测速而选择胜出的节点。
> * 关于地图生效的问题，超多人会问为啥我切换了Static Policy地图没有变化？其实道理很简单，Quantumult可以建立超多的Policy，不同的服务可以选择不同的Policy，那IP也是很多个。地图只是服务于PROXY，只有PROXY的节点切换时地图才有变化。

**下面所有截图中名称带勾符号✔️的是Static Policy，带云符号☁️的SSID Policy，带手表符号⌚️的是Latency Policy**

### 最简单的情况（懒得截图）
使用者一：需求简单，不需要按照服务指定服务器，节点稳定。
> 使用：当服务器数量不止一个的时候界面会出现一个Switch标签，那不需要进如添加服务器的界面切换节点，直接点击Switch就可以方便切换。

使用者二：需求简单，不需要按照服务指定服务器，开启测速不用管。
> 使用：进入Policy-PROXY中选择需要测速的节点（最多10个）保存。

**注意:上述两种情况，规则后面是PROXY即可（如HOST-KEYWORD,youtube,PROXY），且地图显示情况即正在使用的服务器情况。**


### 理解一

**这可能是最常使用的**，
**跟Surge中Group和Auto的组合类似**

> 1. 新建一个或者多个Latency Policy（如⌚️移动）并选择需要测速的节点
> 2. 新建一个Static Policy（如✔️Alias）并选择一个或者多个Latency Policy，并根据需求添加节点或者是DIRECT

* 如下图所示，最适合大众的应该要『动静结合』，HOST-KEYWORD,youtube,✔️Alias，在大多数情况下【✔️Alias】中勾选的是【⌚️移动】，这是『动』,规则走哪个节点全靠URL测速结果，但是在必要时仍可以切换『静』（指定节点）或者说另一个『动』（另一组Latency Policy），这样才是最方便的，可以满足大多数需求。
* 如果只有『动』（Latency Policy）的话略有点掌控不住的感觉，如果需求稳定，完全不需要Static Policy来切换也是可以的，只要在规则后面选择Latency Policy的名字即可。
* 就『动静结合』为例，Apple服务我平时选择节点之类的策略，需要切换成直连的话很方便，如果规则后面是Latency Policy就麻烦一点了。

![Latency Policy](https://cdn-pro.dprcdn.net/files/acc_56260/wSQlhg)

#### 如何将Policy应用到规则中？在Replace的时候选择相应的Policy，Static什么都可以
![操作gif](https://github.com/shigalin/Config/blob/master/temp/Filter_Replace.gif?raw=true)


### 理解二
**拿大家熟悉的Surge来举例，当GROUP选择SSID的时候，在使用过程中是不能切换的。按照Quantumult的Policy名称来说就是只有SSID Policy和Latency Policy（或节点或自带策略）组合使用，而Quantumult的组合可能性就更多了**

**SSID Policy**：
> 按照我个人的使用过程中，我将它理解为场景。如下图所示，我在WiFi和移动网络下设置为PROXY的测速组，Mayuyu_5G是一个具有代理功能的无线路由器，所以我设置为直连，走路由器的代理。

![SSID Policy](https://cdn-pro.dprcdn.net/files/acc_56260/SdPhtN)

**Static Policy**：
> 我这边是将Static Policy当作一个总开关，所以我规则后的名字是Static Policy的名称。比如DOMAIN-KEYWORD,youtube,✔️Alias。
> 之前我说了，我将SSID Policy当作一种场景，那一般情况我就按照这种场景来，不用管什么就好。

* 以这条DOMAIN-KEYWORD,youtube,✔️Alias举例，我【✔️Alias】默认的的选择是【☁️Alias】，而【☁️Alias】除了Mayuyu_5G以外的情况都是走PROXY这个测速组，在一般情况下并不影响，因为不管PROXY结果是怎样我都能使用，但当我遇到需要观看油管某个区域视频的时候就为难了，因为PROXY的结果是哪国IP不固定，这时候我可以在Switch面板中选择美国GIA这个节点，那规则中所有的【✔️Alias】都是走【美国GIA】，即使在Mayuyu_5G，因为已经没有使用【☁️Alias】这个场景了。不同的情况我也可以切换到【⌚️移动】这样的Latency Policy。

* 如果说✔️Alias这个例子是属于意外的情况的话，因为【☁️Alias】是我大多数情况使用的一种场景，我也不会随意去改。那如果有个【✔️Netflix】这类Static Policy，那切换次数应该会频繁一点，因为Netflix不同区域的内容不一样，你可以在【✔️Netflix】设置很多节点，可能有时候需要美国IP，有时候需要日本IP。这时候并不需要【☁️Alias】这种场景，只需要快速切换节点。

* 依次类推你可以自由选择，可能有些人不需要切换干嘛，也不需要特定的节点，那开启PROXY的测速，使用DOMAIN-KEYWORD,youtube,PROXY就好。

![Static Policy](https://cdn-pro.dprcdn.net/files/acc_56260/tyABzc)

### 理解三

**下面这种逻辑我并不常用，如果有问题请与我联系进行修正**

之前说SSID Policy我把它当作一个场景，那第三种方法就是让我的规则选择的就是一个场景，然后在场景中切换。最终的体现是这样的：HOST-KEYWORD,youtube,☁️Alias

如下图所示，平时默认是的一组Latency Policy，在我需要的时候可以切换成另一组Latency Policy或者是节点之类的，甚至可以是另一个SSID Policy，当然如果是SSID Policy可能逻辑有点乱，主要是说明Policy设置的丰富性。

![理解三](https://cdn-pro.dprcdn.net/files/acc_56260/SJcOUo)

