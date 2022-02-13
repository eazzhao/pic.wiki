## 第一章：BIG-IP 系统介绍

### 目标：

- 阐明基于包转发设计和全代理架构的区别
- 简述BIG-IP系统主要的组件
- 阐明应用流量和管理流量的区别
- 简述管理工具的使用方法

### 基于包转发和全代理架构的区别（packet-based vs full proxy architeture）

一个网络设备如果是基于包转发的，则他是一个会话流（communication stream）的中间设备，而不是端点（endpoint）的设备，比如，路由器改变了二层报文信息，但是他仅仅只转发了这个数据报文，却无法对更高层级的数据进行解析。

全代理模式不同于基于包转发的模式，全代理模式需要了解整个报文协议，这个设备就是一个会话的端点设备也是一个协议的发起者（itself an endpoint and an originator for the protocol），比如F5设备就可以解析出数据包的全链路7层信息。

全代理在四层将一个会话分离开，一边是用户侧（client-side），一边是服务器侧（server-side）。如下图，F5可以将数据包信息进行更改，比如将加密的报文解密之后转发给后端或者修改该协议字段等。

![image-20220122213554100](https://github.com/eazzhao/pic/blob/main/image-20220122213554100.png)

由于BIG-IP 代理是一个协议端点，即充当服务端又充当客户端，这就意味着他有自己的tcp连接行为，比如buffering，retransmitting和tcp options。

### 默认拒接

F5设备默认情况是不会转发报文的，只有配置了监听器才能将指定的数据报文进行转发。他不像交换机，接入即转发。

### BIG-IP系统包含什么

分两个部分，一个是操作管理（operational management），另一个是流量管理（traffic management）。如下图

![image-20220122213657671](https://github.com/eazzhao/pic/blob/main/image-20220122213657671.png)

#### 流量管理包括

- access control（APM）
- application security（ASM）
- network firewall（AFM)
- application acceleration（AAM）
- load balancing（LTM）
- DNS server （DNS）
- carrier-grade NAT（CGNAT）
- encrption  and decryption（SSL）
- compression
- caching
- iRules
- iControl

#### 操作管理

管理系统是一个和BIG-IP主系统相对独立的部分，开发在linux系统之上。你可以使用bash，tmsh和图形界面三种方式对F5进行管理。

#### 接入F5

两个接入方式：TMM（traffic management microkernel）switch interface和MGMT（management interface），其中管理口只能转发管理流量，但是TMM交换接口可以转发管理流量和业务流量。

### 配置BIG-IP系统

![image-20220122213745744](https://github.com/eazzhao/pic/blob/main/image-20220122213745744.png)

1. 配置管理界面进行管理访问
2. 配置许可证
3. 选择所需的 BIG-IP 产品模块（例如 LTM、APM、ASM 等）。
4. 安装合适的设备证书
5. 配置平台通用属性和用户管理
6. 配置VLANS和IP
7. 配置NTP服务器
8. 配置设备DNS设置
9. 配置高可用

### 存档（备份）

备份文件叫做UCS（user configuration set）备份文件，默认可以保存所有现有配置，包括：

- 系统配置文件（system configuration）
- 产品许可证（license）
- 用户认证信息（account and paasword）
- DNS区域文件（dns zone files）
- 秘钥和证书（ssl key and certificates）

存储位置：/var/local/ucs

图形界面保存路径：system->archive->create

tmsh命令： 

~~~
save sys ucs {name}.ucs  
~~~

注：1、如果不想保存证书和秘钥，可以在图形界面中勾选去掉此内容。2、license强绑定硬件。





## 第二章：DNS介绍

### DNS的演进

在互联网中，服务的互联互通是通过ip地址进行访问的，但是人们发现使用域名进行访问要比使用使用ip更加方便，于是DNS（domain name system），这种可以将域名翻译成ip地址的方案被设计出来。

域名用点 分割成多个部分，这些部分唯一且有明确的层次关系，比如，steve.company.com。

FQDN（full qualified doamin name）全限定域名，在DNSzone文件中一个完整的域名会以点号“.”（dot）结束，比如`www.f5.com.`，最后用点作为结束，表明这是dns数据库结构中的最顶层。[FQDN](https://developer.aliyun.com/article/427448)

如下图，互联网被分割成不同的管理单元称为域（domains），域最高层级称为根域（root or "." doamin），第二层级包含各种组织种类，比如.com ,.edu,.gov,.org等，之后还会被点分割成更小的子域（subdomains）。

举例，.com是域，f5.com 是子域，除此之外还支持更多层级的子域，比如tech.f5.com steve.f5.com

![image-20220122213929839](https://github.com/eazzhao/pic/blob/main/image-20220122213929839.png)



### 域和区域（domain and zone）

dns数据库中的一个子集（subset）称之为域（domain），数据库文件称为区域文件（zone files）。

>摘录：
>1、zone 是同授权（Delegation）联系在一起的，为了管理上的方便，我们把域的某部分授权出去让别人代为管理，这部分就是一个 zone 。为什么说是为了管理上的方便呢？因为这样一个很大的域就可以实现分散管理，而不是集中由一两台服务器来管理。而 zone 的划分就是通过 “授权机制”来实现的。这也是
>   设计 DNS 系统得初衷。
>
>2、并不能说 domain 就比 zone 大，反过来也一样。例如 edu 域可以包含多个 zone ：berkeley.edu 、purdue.edu 。但 edu 也可以看成是根域 "." 下的一个被授权出去的 zone ，它含有 berkeley.edu 、purdue.edu 等几个域。
>
>3、域是以域名进行分界的，而 zone 是以授权范围来定界的。一个 zone 有可能跨域多个域名。例如 berkeley 域是所有以 berkeley.edu 结尾的域名空间；而 edu zone 可以包括 berkey 和 purdue 这两个域，都统一归 edu 这个 zone 管理。
>
>4、一个域和一个 zone 可能具有相同的域名，但包含的节点却不同。例如使用了授权的域
>
>5、Name Server 在加载数据时是以 zone 为单位，而不是以 Domain 为单位
>————————————————
>版权声明：本文为CSDN博主「林家大公子」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
>原文链接：https://blog.csdn.net/qq_43207781/article/details/105159498

![image-20220122214001201](https://github.com/eazzhao/pic/blob/main/image-20220122214001201.png)

### 本地dns（local dns server）

简单的说就是你请求的第一个dns服务器作为你的本地dns。如果你使用手机上网，则运行商提供给你一个ldns，如果在一个大企业中，在企业网里可能就配置了一个ldns。

### dns解析过程

1. 用户在网页请求www.f5.com
2. 客户端发送dns请求到本地dns
3. 本地dns发相同请求到根服务器，获得.com的地址
4. 本地dns发起相同请求到.com服务器，得到F5.com的域名服务器地址
5. 本地dns发送相同请求f5.com服务器，得到一个a记录
6. 本地服务器缓存了这个ip地址，并发送到相应客户端
7. 客户端通过解析出来的ip进行访问
8. 得到web服务器的响应

![image-20220122214031823](https://github.com/eazzhao/pic/blob/main/image-20220122214031823.png)



#### 递归查询 和 迭代查询

> 作者：JyLie
> 链接：https://juejin.cn/post/7042956796020916261
> 来源：稀土掘金

通常情况下，主机向本地名称服务器的查询一般都是采用迭代查询，而本地名称服务器向 DNS(一级、二级、三级...)名称服务器采用递归查询。

`递归查询` 以`本地名称服务器`**为中心**，DNS 客户端只是发出原始的域名查询请求报文，然后就一直处于等待状态，直到本地名称服务器发来了最终的查询结果。此时的本地名称服务器就相当于`中介代理`的作用。

`迭代查询` 以`DNS客户端自己`**为中心**。所有查询工作全部是 DNS 客户端自己进行。`DNS客户` 会按照顺序 向 本地名称服务器 、一级名称服务器、二级名称服务器、权威名称服务器发出查询 DNS 的 请求查询报文，这个过程中每一级服务器就会返回一个能解答这个查询的下一个名称服务器列表 A，获取到下个查询列表信息 A 后 DNS 客户 会再向返回的列表 A 中发出请求，直到找到最终负责所查域名的名称服务器，从它得到最终结果。

#### 顶级域名 和 二级域名

> 作者：新网
> 链接：https://www.zhihu.com/question/29998374/answer/1479596402
> 来源：知乎

**顶级域名：**一个域名由两个以上的词段构成，最右边的就是顶级域名。顶级域名又分为国家顶级域和国际顶级域名； 

- 国家顶级域名（national top-level domainnames，简称 nTLDs）：200 多个国家 都按照 ISO3166 国家代码分配了顶级域名，例如中国是 CN，美国是 US，日本是 JP 等； 
- 国际顶级域名（international top-level domain names，简称 iTDs）：例如表示 工商企业的 .Com .Top，表示网络提供商的.NET，表示非盈利组织的.org，表示教 育的.edu，表示销售公司或企业的.store，表示提供信息服务的单位的.info 以及没 有限制的中性域名如.xyz 等 。

**二级域名：**二级域名是指顶级域名之下的域名。在国际顶级域名下，它是指域名注册者的网 

上名称，例如 IBM、Yahoo、Microsoft 等；在国家顶级域名下，它是表示注册企业类别的符号，例如 Top、Com、EDU、Gov、Net 等。 

### 缓存和生命周期（caching and time-to-live time）

域名缓存服务器获得一个解析响应报文之后，会缓存这个解析，这个解析是有生命周期的，这个生命周期叫TTL，如果在生命周期内，有客户请求这个域名，则会直接被响应，而不需要再向根发起请求。但是如果有个服务故障了，而dns的缓存时间还没有结束，用户这时候解析出来的地址还将会是故障的ip，所以缓存时间不宜配置过长。

### 域名解析工具（dig & nslookup）

linux自带，window需要安装dig服务。

~~~shell
## linux 
yum install bind-utils
## windows
https://www.isc.org/downloads/
~~~

dig ：dig +short @8.8.8.8 www.f5.com 

nslookup：nslookup www.f5.com 8.8.8.8

## 第三章：加速dns解析

### 目标：

- 了解一个请求是如何发送到一个dns资源池中的，并且了解如何监控资源池中成员的健康状态
- 使用dns缓存对dns请求进行加速
- 使用dns express进行对dns请求进行加速

- 智能解析dns请求
- 加速解析（dns express，dns cache，load balance dns queries）
- 配置监听器

### 3.1、Big-IP DNS解析过程

- wide ip 
- dns express
- dns cache
- dns resolving cache
- load balance pool
- local BIND
- forward to other dns

如下图，如果dns请求包目的地址为监听器（listener）ip，则进行域名解析，如果能匹配到wide-ip，则进行智能解析，否则检查是否在dns express 的区域文件中，如果匹配上，进行加速解析处理，否则进行dns缓存查询，如果匹配上，则进行加速解析处理，否则查看big-ip是否配置了dns解析能力，如果有，则主动进行解析，并记录到缓存，否则检查是否配置了dns负载均衡池，如果配置了，则将解析请求发送到其中一个成员，让其解析，并缓存解析结果，否则检查是否配置了本地bind能力，如果配置了则进行解析并缓存解析结果，如果没有配置，则检查目的地址是否不是自身接口ip（self ip），如果不是自身接口ip，则转发到具有相同ip的目标地址上。

![image-20220122214138166](https://github.com/eazzhao/pic/blob/main/image-20220122214138166.png)
![image-20220122214234226](https://github.com/eazzhao/pic/blob/main/image-20220122214234226.png)



### 3.2、监听器 Listener 

监听器就是接收dns请求数据包的的地址和端口的结合，通常端口使用udp 53。你可以使用self ip作为监听ip，但是self ip一般用于iQuery和一些敏感的数据传输，所以在广域网，建议配置一个单独的ip用于监听，并且不要复用这个ip做其他事。

如果是高可用模式，你只想让其中一个big-ip进行响应，你可以将监听器（listener）配置在traffic-group-1中，如果你想两个系统都响应，你需要将监听器配置在traffic-group-local-only中。

#### 转发dns请求到其他dns服务器上

如果你想将dns请求转发到其他dns上，你需要将监听器配置成和其他dns服务器一样的ip地址。并将profile的USE BIND SERVER on BIG-IP设置成disabled。

#### anycast模型

如果使用anycast模型，则可以将dns请求报文路由到最近的big-ip dns设备上，这种方案的优势是可以分散攻击流量，减小单个dns压力，同时提供高可用能力。但是如果需要使用anycast模型，需要使用big-ip的路由（routing）模块。

#### listener 配置界面

路径：DNS  ››  Delivery : Listeners : Listener List  ››  New...

![image-20220120170407066](https://github.com/eazzhao/pic/blob/main/image-20220120170407066.png)

- name：名字，一个标识而已
- address：监听器ip地址，例如10.10.10.10
- port：默认53端口
- vlan traffic：应用在哪个接口上，如同交换机的vlanif一样。
- protocol：默认udp
- profile：默认dns，后边会自定义一些profile，profile可以理解为一种功能配置文件。
- source address translation：源地址转换，主要用于负载均衡池的场景。默认未开启。
- address translation：目的地址转换，主要用于负载均衡池的场景。默认未开启。

注：source address translation和address translation使用场景下一环节用实验说明。

#### 实验

##### 配置一个listener

GUI：

路径：DNS  ››  Delivery : Listeners : Listener List  ››  New...

配置：

- Name：dns_50_listener 
- Destination ：10.10.10.50

![image-20220120195956807](https://github.com/eazzhao/pic/blob/main/image-20220120195956807.png)

TMSH：

```
create  gtm  listener dns_50_listener address 10.10.10.50
```



### 3.3、域名负载均衡池 （dns load balance pool）

域名负载均衡池的能力是将解析操作通过负载均衡算法分散到池中的成员上，让成员去解析dns请求。使用域名负载均衡池的优势，是可以根据请求数量，横向扩展dns设备的个数。可以将请求分发到多个dns服务器，同时可以使用监控手段确认后端dns服务器是可以工作的。

![image-20220122214407547](https://github.com/eazzhao/pic/blob/main/image-20220122214407547.png)

#### listener、pool、monitor关系

先建一个pool，里边包含可以处理dns请求的成员，并关联一个monitor，monitor可以监控pool中成员的健康状态，如果monitor请求失败，则这个成员将会从可用状态变为不可用状态，流量也将不会再发送给不可用设备。pool需要关联一个监听器，只有请求到这个监听器上的报文才会转发到pool的成员上，否则，成员将无法收到客户端发来的dns请求。

![image-20220122214434324](https://github.com/eazzhao/pic/blob/main/image-20220122214434324.png)

monitor在F5中有部分默认策略，例如tcp，icmp，http，除此之外还有很多可以自定义的监控方式，当我们新建一个monitor的时候，会发现F5还可以针对dns、mysql、pop3等协议进行监控。下边是dns的monitor示例，标蓝的是必填项，dns的monitor是通过向目标发送一个dns请求，并检验响应结果是否和预配置的ip一样，来判断目标是否健康。

##### monitor配置路径：

DNS  ››  Delivery : Load Balancing : Monitors  ››  New Monitor...

##### monitor的配置界面：

![image-20220120201938555](https://github.com/eazzhao/pic/blob/main/image-20220120201938555.png)

##### pool配置路径：

DNS  ››  Delivery : Load Balancing : Pools : Pool List  ››  New Pool...

##### pool配置界面：

![image-20220120203547659](https://github.com/eazzhao/pic/blob/main/image-20220120203547659.png)

##### pool成员状态：

> [Overview of colored status icons in the Configuration utility (f5.com)](https://support.f5.com/csp/article/K12213214)

| Status Indicator                                             | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 绿色圆圈![image-20220120204758904](https://github.com/eazzhao/pic/blob/main/image-20220120204758904.png) | 对象可用。 此图标表示 BIG-IP 系统为发往该对象的流量提供服务。 |
| 蓝色方块![image-20220120204810433](https://github.com/eazzhao/pic/blob/main/image-20220120204810433.png) | 该对象的可用性是未知的。 例如，当对象未配置服务检查、对象的 IP 地址配置错误或对象与网络断开连接时，可能会出现此状态。 |
| 黄色三角形![image-20220120204828543](https://github.com/eazzhao/pic/blob/main/image-20220120204828543.png) | 该对象当前不可用，但以后可能无需用户干预即可使用。 例如，已达到其配置的连接限制的对象可能会显示黄色状态，然后在连接数低于配置的限制时切换到绿色状态。 |
| 红色菱形 ![image-20220120204844476](https://github.com/eazzhao/pic/blob/main/image-20220120204844476.png) | 对象不可用。 此图标表示 BIG-IP 系统无法为发往该对象的流量提供服务。 例如，当一个节点因为它变得不可用而未能通过服务检查时，就会出现这种状态。 此状态需要用户干预才能将对象状态恢复为绿色。 |
| 黑色圆圈![image-20220120204857645](https://github.com/eazzhao/pic/blob/main/image-20220120204857645.png) | 用户主动禁用了（disabled）可用对象。                         |
| 黑色菱形 ![image-20220120204912023](https://github.com/eazzhao/pic/blob/main/image-20220120204912023.png) | 用户主动禁用了（disabled）不可用的对象。                     |
| 灰色图标![image-20220120204922746](https://github.com/eazzhao/pic/blob/main/image-20220120204922746.png) | 父对象已禁用该对象或该对象已启用但由于另一个禁用的对象而不可用。 |
| 黑色方形![image-20220120204935264](https://github.com/eazzhao/pic/blob/main/image-20220120204935264.png) | 对象的可用性未知并且对象被禁用。                             |

##### pool的负载算法：

>[AskF5 | Manual Chapter: About Pools](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-basics-11-6-0/4.html)

常用的轮询（round robin），加权轮询（ratio），最小连接数（least connection）

#### 实验

##### 建立一个monitor

GUI：

路径：DNS  ››  Delivery : Load Balancing : Monitors  ››  New Monitor...

配置：

- Name：dns_monitor
- Type：DNS
- Query Name：monitor.f5.com
- Receive String：1.2.3.4

![image-20220122221854382](https://github.com/eazzhao/pic/blob/main/image-20220122221854382.png)

TMSH：

~~~
create ltm monitor dns dns_monitor qname monitor.f5.com recv 1.2.3.4
~~~

##### 建立一个pool

路径：DNS  ››  Delivery : Load Balancing : Pools : Pool List  ››  New Pool...

配置：

- Name：dns_pool
- Health Monitors：dns_monitor
- New Members：172.16.20.3，172.16.20.4，172.16.20.5

![image-20220122221435216](https://github.com/eazzhao/pic/blob/main/image-20220122221435216.png)

TMSH：

~~~
create ltm pool dns_pool members add {172.16.20.3:53 172.16.20.4:53 172.16.20.5:53 } monitor dns_monitor
~~~

##### 更改listener

路径：DNS  ››  Delivery : Listeners : Listener List  ››  Properties : dns_50_listener

配置：

- Source Address Translation：Auto Map
- Address Translation ：Enable
- Default Pool：dns_pool

![image-20220122225925349](https://github.com/eazzhao/pic/blob/main/image-20220122225925349.png)![image-20220122225954938](https://github.com/eazzhao/pic/blob/main/image-20220122225954938.png)

##### 测试

~~~
dig +short @10.10.10.50 s.f5.com
~~~

通过Statistics  ››  Module Statistics : DNS : Delivery  ››  Pools查看

![image-20220122230303362](https://github.com/eazzhao/pic/blob/main/image-20220122230303362.png)

TMSH：

~~~
 show ltm pool dns_pool detail
~~~

通过测试应该看到请求被轮询到三个成员上。并且pool成员的状态应该都为健康（绿色），dns_pool的总请求时为三个成员请求总和。



### 3.4、缓存Dns （DNS Cache）

#### 三种缓存方式

这是第二种加速方式，有三种模式的缓存配置：

- transparent cache

- resolver cache

- validating resolver cache

##### transparent cache

使用外部 DNS 解析器解析查询，然后缓存解析器的响应。 下次系统接收到缓存中存在的响应的查询时，系统会立即从缓存中读取并响应。

![image-20220125122037456](https://github.com/eazzhao/pic/blob/main/image-20220125122037456.png)

##### resolver cache 

执行迭代 dns 解析 DNS 查询并缓存响应。下次系统接收到对缓存中存在的响应的查询时，系统会立即从缓存中读取并响应。

![image-20220125122101981](https://github.com/eazzhao/pic/blob/main/image-20220125122101981.png)

##### validating resolver DNS cache

递归查询公共DNS服务器，验证发送响应的DNS服务器的身份，然后缓存响应。 下次系统收到对缓存中存在的响应的查询时，系统会从缓存中返回符合 DNSSEC 的响应。

默认使用resolver cache模式，它既可以充当本地dns发起请求，也可以基于缓存直接响应请求。

#### Dns Cache基本配置

对于dns cache，你可以配置TTL的范围，当你配置了最大和最小ttl值的时候，他会检查dns解析结果中的ttl值，如果小于你配置的最小值，则会修改成为你配置的最小值，同样的，ttl如果超过配置的最大值，也会被修改为你配置的最大值。

配置路径：DNS  ››  Settings : Caches

![image-20220125124453032](https://github.com/eazzhao/pic/blob/main/image-20220125124453032.png)



#### 实验

创建一个transparent DNS cache

##### 配置dns cache的全局参数

GUI：

路径：DNS  ››  Settings : Caches

配置：

- Minimum TTL： 20
- Maximum TTL：300

![image-20220125124453032](https://github.com/eazzhao/pic/blob/main/image-20220125124453032.png)

TMSH：

~~~
modify ltm dns cache global-settings cache-maximum-ttl 300 cache-minimum-ttl 20
~~~

##### 建立一个transparent cache

GUI：

路径：DNS  ››  Caches : Cache List

配置：

- Name：dns_transparent_cache
- Resolver Type：Transparent(None)

![image-20220125125430330](https://github.com/eazzhao/pic/blob/main/image-20220125125430330.png)

TMSH：

~~~
create ltm dns cache transparent dns_transparent_cache
~~~

##### 建立一个dns profile，关联建好的cache

路径：DNS  ››  Delivery : Profiles : DNS  ››  New DNS Profile...

配置：

- Name：dns_cache_profile
- Parent Profile： dns
- DNS Cache：Enable
- DNS Cache Name：dns_transparent_cache

![image-20220125125808015](https://github.com/eazzhao/pic/blob/main/image-20220125125808015.png)

TMSH：

~~~
create ltm profile dns dns_cache_profile defaults-from dns enable-cache yes cache dns_transparent_cache
~~~

##### 将dns profile关联dns 监听器

GUI：

路径：DNS  ››  Delivery : Listeners : Listener List  ››  Properties : dns_50_listener

配置：

- DNS Profile：dns_cache_profile

![image-20220125130754432](https://github.com/eazzhao/pic/blob/main/image-20220125130754432.png)

TMSH：

~~~
modify gtm listener dns_50_listener profiles replace-all-with {dns_cache_profile }
~~~

##### 测试

先通过Statistics  ››  Module Statistics : DNS : Delivery  ››  Pools路径进入统计信息界面，勾选左侧复选框，点击reset将统计数据清空。在通过dig +short @10.10.10.50 www.f5.com进行请求，第一次请求会发现数据包转发到一个后端，但是之后多次请求就没有转发到后端。

![image-20220125131425084](https://github.com/eazzhao/pic/blob/main/image-20220125131425084.png)

同时，我们在观察一下flag位，会发现，第一次请求结果是flags: qr aa rd ra，之后的请求为 flags: qr rd ra，没有了aa（flag含义详见下），因为之后几次的请求都不是权威解析，而是缓存解析出来的。我们再观察一下TTL，会发现第一次是11，是我们在bind9 中配置的数值，但是第二次请求响应TTL是19，这个数值是我们在全局cache设置中cache-minimum-ttl减1秒的数值，之后这个TTL值会每秒减1，直到为0，从缓存中消失。

![image-20220125132339364](https://github.com/eazzhao/pic/blob/main/image-20220125132339364.png)

我们继续观察，通过路径Statistics  ››  Module Statistics : DNS : Caches  ››  Caches进行查看，会发现我们请求了三次，但是值响应了两次，是因为第一次缓存没有命中，所以使用负载均衡池的成员去解析，也就是外部dns解析能力，外部dns解析之后，结果配缓存下来，之后的两次就直接响应而不再需要外部dns的帮助。

![image-20220125133213097](https://github.com/eazzhao/pic/blob/main/image-20220125133213097.png)

如果我们想看缓存的信息或者删除单个缓存记录，我们需要使用tmsh命令。通过查询命令我们可以看到TTL值在递减。

~~~
show ltm dns cache records rrset cache dns_transparent_cache #查看
delete ltm dns cache records rrset cache dns_transparent_cache owner www.f5.com #删除
~~~

![image-20220125133730619](https://github.com/eazzhao/pic/blob/main/image-20220125133730619.png)

>I am using [RFC 1035](http://www.ietf.org/rfc/rfc1035.txt) as source, keeping to the sequence from there, regardless if you already mentioned it in your question.
>
>- QR specifies whether this message is a query (0), or a response (1)
>- OPCODE A four bit field, only valid values: 0,1,2
>- AA Authoritative Answer
>- TC TrunCation (truncated due to length greater than that permitted on the transmission channel)
>- RD Recursion Desired
>- RA Recursion Available
>- Z Reserved for future use. Must be zero
>
>There were two more DNSSEC-related flags introduced in [RFC 4035](https://www.ietf.org/rfc/rfc4035.txt):
>
>- CD (Checking Disabled): indicates a security-aware resolver should disable signature validation (that is, not check DNSSEC records)
>- AD (Authentic Data): indicates the resolver believes the responses to be authentic - that is, validated by DNSSEC



### 3.5、辅助dns （DNS Express）

第二种加速技术叫做DNS express，配置了DNS Express之后，BIGIP 将作为辅助DNS服务器，他会同步主dns 服务器中zone数据并放入内存中，这时，BIGIP dns系统将直接响应请求。响应速度可以高达125000次解析每秒每个cpu。DNS Express可以缓解ddos的攻击，减小后端dns server的压力。如果使用DNS Express技术，可以使用TSIG（transaction signatures）来确认是否从主dns上同步成功。

#### 原理

当创建一个DNS Express 服务时候，bip-ip 系统将会从权威dns服务上同步相对应的zone file，并将zone数据载入系统内存，后续请求将会直接通过DNS Express进行解析，而不需要主dns。如下两个图所示

![image-20220125155359591](https://github.com/eazzhao/pic/blob/main/image-20220125155359591.png)

F5成功从主权威dns server同步解析数据

![image-20220125155410645](https://github.com/eazzhao/pic/blob/main/image-20220125155410645.png)

当用户发起访问，F5直接从内存上进行解析，而不需要访问主权威dns服务器，从而提高了响应速度。

#### 配置步骤

BIG-IP DNS 系统：

- 需要将dns profile中的DNS Express 配置成enable
- 配置name server
- 关联name server和DNS Express zone

主dns：

- 开启白名单
- 可选，将big-ip放入通知列表

![image-20220125155547296](https://github.com/eazzhao/pic/blob/main/image-20220125155547296.png)

BIG-IP配置

- 配置一个监听器，且打开DNS express
- 配置一个或者多个DNS服务器
- 关联DNS Express区域和域名服务器

主DNS 服务器

- 开启区域传送功能
- 添加监听器ip到通知列表

#### 确认区域传输信息和状态方法

| 方法     | 命令                                  |
| -------- | ------------------------------------- |
| dnsxdump | dnsxdump > /shared/tmp /myzone.txt    |
| GUI      | statistics->modules statistics:DNS    |
| TMSH     | tmsh show /ltm dns zone [<zone-name>] |

#### 实验

##### 创建一个nameserver

GUI

路径：DNS  ››  Delivery : Nameservers : Nameserver List  ››  New Nameserver...

配置：

- Name：f5_nameserver
- Address：172.16.20.3

![image-20220125161428925](https://github.com/eazzhao/pic/blob/main/image-20220125161428925.png)

TMSH：

~~~
create ltm dns nameserver f5_nameserver address 172.16.20.3
~~~

##### 在zone中开启DNS Express功能

GUI

路径：DNS  ››  Zones : Zones : Zone List  ››  New Zone...

配置：

- Name：f5.com
- Server：f5_nameserver

![image-20220125162813565](https://github.com/eazzhao/pic/blob/main/image-20220125162813565.png)

TMSH：

~~~
create ltm dns zone f5.com dns-express-server f5_nameserver
~~~

##### 测试

首先先清楚dns_pool 和dns_transparent_cache的统计，但不不要清楚dns cache数据。确保缓存中还有一个A记录。

使用dig +short @10.10.10.50 www.f5.com解析，我们能够正常解析出结果，并且flags: qr aa rd显示为权威解析结果，多次请求后，发现TTL值并未变化，一直是11，表明这不是同cache中解析出来的。通过Statistics  ››  Module Statistics : DNS : Zones  ››  Zones查看统计，发现请求的五次均被记录到DNS Express中。TMSH：show ltm dns zone f5.com

![image-20220125170348801](https://github.com/eazzhao/pic/blob/main/image-20220125170348801.png)

dns_pool 和dns_transparent_cache的统计数据都为0，当我们请求一个其他域名的时候，比如s.f5test.com，请求会先发送到pool的成员进行解析，等解析之后会被缓存在big-ip的cache中，因为nameserver没有配置f5test.com。

使用dnsxdump查看数据。如下：

![image-20220125174444829](https://github.com/eazzhao/pic/blob/main/image-20220125174444829.png)

如果不想使用DNS Express功能，需要将对应的profile中的DNS Express配置成disabled。



### 3.6、Wide IP介绍

Wide ip是做智能dns的要素，是配置智能dns的第一位的要素。Wide ip将匹配到的FQDN绑定到一个或者多个虚拟服务上，当一个LDNS将解析请求发送到一个Wide ip上时，wide ip将会检测哪个虚拟池有资格响应这个请求，并配合负载算法进行选择虚拟池。

配置了wide ip 的解析，是权威的解析，同时ttl是被配置为0。如果没有匹配到wide ip，则会进行dns express、dns cache等匹配。

本节主要表达的是Wide IP比DNS Express和DNS cache优先级高，Wide IP负载算法及解析规则后边详细说明。

![image-20220125182126208](https://github.com/eazzhao/pic/blob/main/image-20220125182126208.png)



#### 实验

##### 创建一个irules

GUI

路径：DNS  ››  GSLB : iRules  ››  New iRule...

配置：

- Name：simple_resolution_irule
- Definition：

~~~
when DNS_REQUEST {
  host 172.16.16.16
}
~~~

##### 创建一个wide ip

GUI

路径：DNS  ››  GSLB : Wide IPs : Wide IP List  ››  New...

配置：

- Name：www.f5.com
- Type：A
- iRule List：simple_resolution_irule

![image-20220125184044504](https://github.com/eazzhao/pic/blob/main/image-20220125184044504.png)

TMSH：

~~~
create gtm wideip a www.f5.com rules { simple_resolution_irule }
~~~

##### 测试

通过dig  @10.10.10.50 www.f5.com命令，我们看到会先的解析结果为172.16.16.16，权威解析，同时ttl为0，这个解析符合预期。在之后的配置中，我们通过负载算法功能还能根据地理位置或者解析地址的性能来动态改变解析结果。

![image-20220125184415654](https://github.com/eazzhao/pic/blob/main/image-20220125184415654.png)

我们通过Statistics  ››  Module Statistics : DNS : GSLB能查看统计信息，会发现这个请求并没有被dns cache或者dns express处理，而是统统被wide ip处理了。

![image-20220125184929272](https://github.com/eazzhao/pic/blob/main/image-20220125184929272.png)

我们再使用 dig  @10.10.10.50 s.f5.com发起请求，会发现它使用dns express，他的解析记录是权威的，而dig  @10.10.10.50 s.f5test.com则使用了dns cache进行解析，他的解析是非权威的，且TTL值在递减。

再linux CLI模式下，使用cat进行查看，会发现GSLB（wide ip）的配置存在了bigip_gtm.conf文件中，而DNS Express zone和cache等配置存在了bigip.conf中。

这个实验通过一个irule做一个有限制wide ip，目的是表明wide ip优先级比加速dns和智能dns高。





### 3.7、使用其他的方式进行dns解析

#### 使用本地BIND

如果没有匹配到wide ip，也没有匹配到dns express，也没有匹配到dns cache，也没有匹配到负载均衡池，你还可以使用F5自带的BIND，但是官方不推荐将请求发送到bip-ip的BIND实例上，如果非要用，也建议将BIND作为隐藏主dns，搭配DNS Express使用。

如果想使用本地BIND，配置在监听器上的dns profile需要开启USER BIND Server in BIG-IP，默认开启。

你可以使用ZoneRunner去创建和管理dns zone file，也可以配置BIND 实例，ZoneRunner是一个F5开发的用于配置BIND的管理工具。ZoneRunner具体使用方式不做介绍。只介绍如何创建BIND 实例。

#### 调用远端的dns服务器

除了本地BIND，还可以搭配使用微软的dns或者其他厂商的dns服务。

如果没有匹配到wide ip，也没有匹配到dns express，也没有匹配到dns cache，也没有匹配到负载均衡池，并且关闭了USER BIND Server in BIG-IP，同时远端的其他dns服务器的ip和监听器的ip是一样的，并且还要有去往目的服务器的路由，则可以将请求转发到其他dns服务器上进行解析，再由其他dns服务器直接回应客户端，形成一个三角模式，而不通过F5进行响应。如图。

![image-20220125203813108](https://github.com/eazzhao/pic/blob/main/image-20220125203813108.png)

使用远端dns服务器的优势在于可平缓且稳进的将旧的dns服务迁移到big-ip dns上，旧的dns服务器不需要做啥配置，只需要将big-ip dns放置旧的dns服务器前边。但是缺点是dns回包是不经过big-ip dns的，所以不能使用缓存技术和DNSSEC的签名技术。

在使用相同ip的时候，需要防止在同一个网络中出现ip重复的问题，如果出现arp冲突，那样只能导致请求时断时续，你需要将流量先引导到big-ip dns而不是旧的dns服务器上。

#### 实验：

##### 创建一个profile

GUI

路径：DNS  ››  Delivery : Profiles : DNS  ››  New DNS Profile...

配置：

- Name：dns_nobind_profile
- Parent Profile：dns
- Use BIND Server on BIG-IP：disabled

![image-20220125205750815](https://github.com/eazzhao/pic/blob/main/image-20220125205750815.png)

TMSH

~~~
create ltm profile dns dns_nobind_profile defaults-from  dns use-local-bind no

~~~

##### 创建一个监听器

GUI

路径：

配置：

- Name：dns_forwarding_listener
- Destination：172.16.20.3
- DNS Profile：dns_nobind_profile
- Address Translation：不勾选
- Source Address Translation：None

![image-20220125210245729](https://github.com/eazzhao/pic/blob/main/image-20220125210245729.png)

TMSH

~~~
create gtm listener dns_forwarding_listener address 172.16.20.3 profiles add { dns_nobind_profile }
~~~

需要在big-ip上添加路由信息，如 route add 172.16.20.3 mask 255.255.0.0 10.10.a.3

测试：

由于测试环境所限，没法做这个实验。但是实验预期应该是，源目地址均没有被转换，发送到旧的dns上，通过tcpdump抓包应该是和bip-ip上抓的包一样。在F5统计页面上，应该看不到任何关于wide ip，dns express，dns cache和负载相关的增加。



## 第四章：智能dns

### 目标

了解BIG-IP DNS系统智能解析的重要要素

### 4.1、智能解析

GSLB（global server load balancing）在域名解析程序中添加了智能解析的特点，直接返回给客户最好的解析结果。比如BIG-IP DNS 可以使用基于拓扑负载均衡（topology-based load balancing）的能力去检查用户的LDNS ip，从而给予他们最优解析结果。持久性（persistence）的特点让用户持续解析同一个ip地址。监控（monitor）可以检查监控健康状况、可用性和虚拟服务的性能等指标，监控还可以收集纳管LTM上vs的详细状态，从而计算出最优解。代理（probe）可以监控LDNS和部署了BIG-IP的数据中心的路径，度量值（metrics）收集完成之后，这些数值将分享到同步组中的所有BIG-IP DNS系统中，让每一个DNS系统都使用相同标准做计算。 

在描述智能dns之前需要先了解一下网络拓扑中的组件及功能。

#### 网络拓扑元素

- 数据中心（data centers）
- 链路（links）
- 服务器（servers）

![image-20220125220517018](https://github.com/eazzhao/pic/blob/main/image-20220125220517018.png)

数据中心是一个逻辑单位，你可以将多个dns放入同一个数据中心中，这样在收集数据的时候就会选择数据中心中的一个设备去检测，并同步到整个组内，在这个逻辑数据中心中，我们可以关联链路和服务器，链路就是通往运营商的物理线路或者是链接其他数据中心和本数据中心的线路，一个数据中心可以有多条线路，服务器是数据中心的成员，服务器是virtual servers的载体，可以是F5的设备，也可能是其他品牌的设备，还可以是一个独立的服务器，这些信息都需要手工配置。

#### 逻辑网络元素

- 虚拟服务器（virtual servers）
- 池（pools）
- 宽ip（wide ip）

![image-20220209221757807](https://github.com/eazzhao/pic/blob/main/image-20220209221757807.png)

virtual servers就是一个ip:port的组合，代表server上的一个服务，这个ip地址就是智能dns的可选解析地址。他可能跑在F5的LTM上，也可能跑在非F5的负载均衡设备上，还有可能是一个独立的服务器，比如IIS或者数据库服务。pool是virtual servers的集合，wide ip是FQDN，他可以关联了一个或者多个pool。

一般情况下，GSLB能力是为一个特定的FQDN提供ip。GTM只能提供A、AAAA或者CNAME的响应类型。BIG-IP dns 扩展能力可以提供CNAME、MX、SRV和NAPTR的响应类型，基于此，你可以给诸如手机网络做一些配置一提供更近，更快的服务响应。

### 4.2、Wide IP

Wide ip是做智能dns的要素，是配置智能dns的第一位的要素。Wide ip将匹配到的FQDN绑定到一个或者多个虚拟服务上，当一个LDNS将解析请求发送到一个Wide ip上时，wide ip将会检测哪个虚拟池有资格响应这个请求，并配合负载算法进行选择虚拟池。

Wide IP有两次负载规则的计算，第一次先选择最优的pool，第二次选择pool中最优的virtual server，然后将virtual server作为最优解回复给客户端。

Big-IP系统使用监控（monitor）和探测器（probe）去监测pool和virtual server的可用性和性能，以此数据作为选择标准。

![image-20220126224859532](https://github.com/eazzhao/pic/blob/main/image-20220126224859532.png)

#### 监控（monitor）和探测器（probes）

监控将会直接或者间接的方式进行检测（间接可能是通过snmp进行检测），如果检测失败，dns就会放弃解析到这个地址。

![image-20220126233213485](https://github.com/eazzhao/pic/blob/main/image-20220126233213485.png)

探测器用于数据中心和客户端LDNS之间进行检测，默认是没有配置的，你需要进行配置。探测器的配置很灵活，可以去除特定LDNS的探测。

![image-20220126233403163](https://github.com/eazzhao/pic/blob/main/image-20220126233403163.png)

### 4.3、数据中心（data center）

#### 逻辑关系

data center是server的集合，一个server只能关联一个data center。server是virtual server的集合。

配置data center的时候，name信息为必填，可选的是location、contact等。

![image-20220127215136503](https://github.com/eazzhao/pic/blob/main/image-20220127215136503.png)

#### 实验

##### 为智能解析创建一个data center

GUI

路径：DNS  ››  GSLB : Data Centers : Data Center List

配置：

- Name：training_dc
- Description：seattle
- Contact：administrator

![image-20220127220402389](https://github.com/eazzhao/pic/blob/main/image-20220127220402389.png)

TMSH

~~~
create gtm datacenter training_dc location seattle contact administrator
~~~

用相同方式创建alternate_dc，位置london。

~~~
create gtm datacenter alternate_dc location london contact administrator
~~~

预期结果：

创建完成之后应该全都是蓝色方块，因为没有数据中心中还没有可用的server。

### 4.4、服务器（server）

#### server的设备种类

- BIG-IP DNS
- BIG-IP LTM
- Non-F5 server

#### 4.4.1配置一个BIG-IP DNS系统作为服务器

BIG-IP DNS 系统有两个作用，一个是智能解析，另一个是个收集度量值。当你添加了一个BIG-IP作为一个服务器（server），并且关联了数据中心的时候，你就已经将其配置成探测器，它可以收集并同步度量值到其他BIG-IP DNS 系统中。

你需要配置如下参数：

- F5设备的名字，ip，关联的数据中心
- 首选探测器和备选探测器
- 数据同步方式
- 是否自动发现virtual server
- 是否自动发现link

![image-20220127222135321](https://github.com/eazzhao/pic/blob/main/image-20220127222135321.png)

![image-20220127222153392](https://github.com/eazzhao/pic/blob/main/image-20220127222153392.png)

如果这个server在一个nat服务器后边，你需要知道nat之后的地址和nat之前的地址，在上图中，Address位置填写的是nat之后的地址（公网地址），Translation填写的是nat之前的地址（内网地址）。

#### 实验

##### 添加一个Big-IP DNS 作为server

GUI

路径：DNS  ››  GSLB : Servers : Server List  ››  New Server...

配置：

- Name：seattle_dns_server
- Product：BIG-IP System
- Data Center：training_dc
- BIG-IP System Devices：Device Name：gtm.com Address：10.10.10.13
- Health Monitors：bigip

![image-20220127223849499](https://github.com/eazzhao/pic/blob/main/image-20220127223849499.png)

![image-20220127223940825](https://github.com/eazzhao/pic/blob/main/image-20220127223940825.png)

TMSH

~~~
create gtm server seattle_dns_server product bigip devices add { gtm.com { addresses add {10.10.10.13}}} datacenter training_dc monitor bigip
~~~

##### 预期效果

![image-20220127224300335](https://github.com/eazzhao/pic/blob/main/image-20220127224300335.png)

图形界面应该显示一个绿色圆圈，表示识别成功。注意这里的ip地址必须为self ip，不能使用Management ip，否则无法实现自动发现功能。

#### 4.4.2配置一个BIG-IP LTM系统作为服务器

LTM是F5设备中的一个功能，但LTM不仅能作为F5的负载均衡设备，同样可以用作DNS场景中的server，如果将LTM接入到DNS系统中，我们可以使用额外的一些功能，比如可以让LTM提供virtual server的状态和数据中心到LDNS的度量值信息。

你需要配置如下参数：

- F5设备的名字，ip和关联的数据中心，如果LTM有故障转移功能，你需要添加所有的LTM到server中。v13版本支持添加8个LTM在同一个设备组。早期版本支持2台
- 一个探测器池和健康检查
- LTM和GTM数据同步方式
- 是否需要自动发现virtual servers
- 是否自动发现link

##### LTM和GTM之间有nat设备

如下图，中间有个防火墙做了nat配置，在添加server的时候DNS配置中的Address需要配置成nat后的202.168.1.31，而Translation需要使用nat之前的ip10.10.1.31。virtual server也同理。

![image-20220128000931025](https://github.com/eazzhao/pic/blob/main/image-20220128000931025.png)

virtual server的配置方式有两种，一种是自动发现，一种是手工配置，但是如果LTM和GTM之间有NAT，简言之，就是你的配置中使用了Translation，你就没法使用自动发现了。如果想使用自动发现，需要避免nat在这里干扰。

#### 实验

##### 添加一个Big-IP LTM 作为server

GUI

路径：DNS  ››  GSLB : Servers : Server List  ››  New Server...

配置：

- Name：london_ltm17_server
- Product：BIG-IP System
- Data Center：alternate_dc
- BIG-IP System Devices：Device Name：ltm.com Address：10.10.17.13
- Health Monitors：bigip
- Virtual Server Discovery：enabled

![image-20220129142001819](https://github.com/eazzhao/pic/blob/main/image-20220129142001819.png)

![image-20220129142127184](https://github.com/eazzhao/pic/blob/main/image-20220129142127184.png)

TMSH

~~~
create gtm server london_ltm17_server product bigip devices add { ltm.com { addresses add { 10.10.17.13 } } } datacenter alternate_dc monitor bigip virtual-server-discovery enabled
~~~

##### 预期效果

当建立完成后，你在DNS  ››  GSLB : Servers : Server List界面看到的应该是蓝色方块图标，状态时unknow，Virtual Servers的数量应该为0个，虽然你的ltm上有两个可用的vs，但是他也发现不了，因为GTM和LTM之间还没有建立起iQuery的会话。

#### 4.4.3建立iQuery会话

##### iQuery基础

当BIG-IP DNS 系统和其他系统，比如LTM的建立连接的时候，他们需要使用F5私有的协议，iQuery进行交互数据。使用的代理程序做big3d，他监听tcp 4353端口，并且使用ssl对交互的数据进行加密。在iQuery会话建立之前，BIG-IP DNS系统需要和每一个serve设备交换SSL证书，证书交换是由一个叫bigip_add的脚本执行完成的。如果证书错误或者不在有效期，则不能建立iQuery会话，默认自签名证书是3650天，如果手工更新证书，默认更新有效时间为365天，需要手工调整成3650天。

![image-20220129151102968](https://github.com/eazzhao/pic/blob/main/image-20220129151102968.png)

bigip_add脚本需要在每次有新BIG-IP系统加入到组织中的时候执行一下。脚本会将本地BIG-IP DNS 系统的SSL证书追加到对端/config/big3d/client.crt认证列表中，将对端SSL证书添加到本地的/config/gtm/server.crt认证列表中。

命令：

~~~shell
## LINUX bash
bigip_add [<remote-bigip_selfip>]
## Appliance mode
bigip_add -a <username>@<remote-bigip_selfip>
## TMOS shell
(tmos)# run gtm bigip_add [<remote-bigip_selfip>]
~~~

##### iQuery排错

你可以使用LINUX bash下的iqdump命令进行排错。

~~~
iqdump <remote-bigip_address>
~~~

如果建立成功，iqdump会回显XML的信息，如下图。

![image-20220129154729946](https://github.com/eazzhao/pic/blob/main/image-20220129154729946.png)

##### big3d agent

big3d运行在所有的BIG-IP系统中，收集性能信息，持续监控BIG-IP系统，并提供智能解析的ip是否可用，同时他还监控LDNS到域名所在数据中心的路径，一旦收集足够的数据，他就会同步到所有的BIG-IP DNS系统中。

big3d收集的信息：

- 网络路径来回时间
- 路径丢包数量
- 路径上的跳数
- server的性能
- virtual server的可用性和性能

在使用big3d的时候，需要确保版本一样，你可以使用big3d_install进行交互式安装。

在使用big3d_install的时候，证书交换如下图所示：

- 本地BIG-IP DNS 系统的SSL证书拷贝到对端/config/big3d/client.crt认证列表中。
- 对端SSL证书将会添加到本地的/config/gtm/server.crt认证列表中。

![image-20220129155334732](https://github.com/eazzhao/pic/blob/main/image-20220129155334732.png)

命令：

~~~shell
## LINUX bash
big3d_install <remote-bigip-address>
## TMOS
(tmos)# rum gtm big3d_install <remote-bigip-address>
~~~

#### 实验

##### 延长证书时长

GUI

路径：System  ››  Certificate Management : Device Certificate Management : Device Certificate >> renew

配置：

- Common Name：gtm.com
- Lifetime：3650

![image-20220129162025949](https://github.com/eazzhao/pic/blob/main/image-20220129162025949.png)

##### 建立iQuery会话

网页和tmsh都没法处理这一步，需要在LINUX bash上执行bigip_add

LINUX bash

~~~
## LINUX bash
config # bigip_add 10.10.17.13
~~~

**注意：**
在配置的过程中，有可能网络之间有防火墙或者nat，需要对这些设备进行配置，可以使用telnet来确定是否通畅，同时要注意，F5的接口默认是被限制的，需要放通tcp 4353端口，如果由于密钥失效导致无法建立，也可以清除/root/.ssh/known_hosts的相关条目。

##### iQuery排错

LINUX bash

~~~
## LINUX bash
config # iqdump 10.10.17.13
~~~

![image-20220129163831575](https://github.com/eazzhao/pic/blob/main/image-20220129163831575.png)

##### 预期结果

在执行bigip_add之后会输入密码，如果加入成功会出现done的回显，london_ltm17_server的状态会从unknown变成available，图标会从蓝色方块变成绿色圆圈，这表明iQuery会话建立完成，同时看到virtual servers显示为2，表明自动发现成功，如下图。

![image-20220129164336283](https://github.com/eazzhao/pic/blob/main/image-20220129164336283.png)

在使用iqdump的时候，会看到`<getconfig_element>、<server>、<vip>`等数据，这表明已经成功传输数据。

如果建立不起来iQuery会话，可能是由于ssh会话建立不起来，我们可以使用rm /root/.ssh/know_hosts清除一下，再重试bigip_add，还有可能是4353端口没有开放，我们需要在Network  ››  Self IPs的位置放开4353端口，并通过telnet检查是否开通成功，当然还有可能是证书失效，我们需要更新证书并重试bigip_add。

如果是自动发现不成功，可能由于你在配置DNS服务器作为server的时候，使用了Management ip进行会话的建立。

#### 4.4.4配置一个非F5设备作为server

有的时候vs并不是通过F5负载均衡进行暴露的，而是一个真实的服务器或者其他品牌的负载均衡，但不论如何提供服务的，我们都可以将其添加到server中。

你需要配置如下参数：

- server名字，ip，位置
- 健康检查
- server上的virtual server

![image-20220129170410060](https://github.com/eazzhao/pic/blob/main/image-20220129170410060.png)

#### 实验：

##### 添加一个非F5的设备

GUI

路径：DNS  ››  GSLB : Servers : Server List  ››  New Server...

配置：

- Name：seattle_host1_server
- Product：Generic_Host
- Address List：172.16.20.3
- Data Center：training_dc
- Health Monitors：tcp
- Virtual Server Address：172.16.20.3
- Virtual Server Port：80

![image-20220129171846200](https://github.com/eazzhao/pic/blob/main/image-20220129171846200.png)![image-20220129171937422](https://github.com/eazzhao/pic/blob/main/image-20220129171937422.png)

预期结果：

添加完成之后，需要等几分钟，server和virtual server图标会变成绿色圆圈，即为成功。





#### 4.4.5定义链路（links）和路由转发器（routers）

Links是连接数据中心和互联网的链路，BIG-IP DNS 跟踪链路的性能，链路性能直接影响后端池、数据中心， wide ip和分布式应用的可用性。big3d收集和分析链路的属性，这些数据用于智能dns选路的依据，如果带宽不一样，你还可以使用权重来定义多条链路的承载量。

![image-20220129172548776](https://github.com/eazzhao/pic/blob/main/image-20220129172548776.png)

如果数据中心只有一个链路，就不需要去配置他了，如果有多个链路，你需要配置，因为他可以被监控，监控数据将会影响解析结果。

![image-20220129172843868](https://github.com/eazzhao/pic/blob/main/image-20220129172843868.png)

##### 链路监控

种类：

- bigip_link：这种监控获取一些数据，比如吞吐，而不仅仅是链路up/down状态，这种数据是从TMM的mcpd进行获得。
- gateway_icmp：使用ICMP协议进行监控，可以使用gateway_icmp去监控一个池子中的成员，从而监测可用性。

#### 4.4.6wide ip pool

池子代表的是一个或者多个虚拟服务（virtual server）的集合，虚拟服务就是一个ip:port。只有预先被定义好的或者被自动发现的virtual server才能被调用。一个virtual server可以属于多个pool，一个pool可以被一个或多个wide ip调用。

![image-20220129235855115](https://github.com/eazzhao/pic/blob/main/image-20220129235855115.png)

##### wide ip pool参数

![image-20220130000124025](https://github.com/eazzhao/pic/blob/main/image-20220130000124025.png)

###### 可用的类型（tpye）：

- A
- AAAA
- CNAME
- MX
- NAPTR
- SRV

###### 三个层级的负载均衡：

- preferred（首选）
- alternate（备用）
- fallback（回退）

默认使用preferred，只有当preferred不能选择出一个有效的结果的时候，才会使用alternate的算法，比如，preferred使用RTT算法的时候，LDNS发送了一个请求，但是检测数据还没有收集完路径数据，则会使用alternate，alternate只能静态算法，比如轮询、权重等。如果alternate也没能计算出一个有效结果时候，则会使用fallback算法，fallback算法是不会关心解析结果是否可用，他只是回复一个结果而已。相关算法会在后续详细介绍。

###### 配置TTL：

默认30s，你可以手工修改ttl，他将会作为dns解析的ttl值。

###### Fallback Ip Address：

使用后备 ip 可防止将查询传递到本地 BIND。通常在没有开启BIND的时候使用后备ip地址。

###### Dynamic Ratio：

在使用动态负载的情况下，由于收集度量值需要一些时间，在这段时间内，解析的结果可能会是相同的ip地址，这造成了流量不均衡，为了避免这种情况，我们可以是用动态权重（dynamic ratio），当开启了这个能力，他会将部分流量分担到次优ip上。

可以使用dynamic ratio算法有：

- Round Trip Time
- Vs Score
- Completion Rate
- Hops
- Kilobytes/Second
- VS Capacity
- Quality of Service
- Least Connections

![image-20220130003538809](https://github.com/eazzhao/pic/blob/main/image-20220130003538809.png)

###### 返回多个解析：

默认BIG-IP直接一个最优的结果，你可以使用Maximum Answers Returned回复最多500个最优解。

###### Verify Member Availability：

正常情况下，wide ip只解析monitor健康检测成功的ip，如果你有某些需求，不关心健康检测结果，你可以去掉Verify Member Availability的对勾选项，这样他会使用所有pool中的virtual server。

#### 实验

##### 创建一个wide ip pool

GUI

路径：DNS  ››  GSLB : Pools : Pool List  ››  New Pool...

配置：

- Name：train10_http1_pool
- Type：A
- Member List：列表中勾选

![image-20220130005341571](https://github.com/eazzhao/pic/blob/main/image-20220130005341571.png)![image-20220130005458527](https://github.com/eazzhao/pic/blob/main/image-20220130005458527.png)

TMSH

~~~
create gtm pool a train10_http1_pool members add { london_ltm17_server:/Common/a london_ltm17_server:/Common/vs_10.10.10.10 seattle_host1_server:172.16.20.3 }
~~~

##### 预期结果

我们可以使用show gtm pool a train10_http1_pool detail命令进行查看，会发现他们的状态都是可用的（available），其中两个london的vs是通过bigip获得的健康检查结果，seattle的vs是通过tcp监控获得的健康检查结果。

#### 4.4.7 配置 Wide IP

###### 可用的类型（tpye）：

- A
- AAAA
- CNAME
- MX
- NAPTR
- SRV

一般情况，wide ip一般关联1-2个pool，pool的类型需要和wide ip的类型是一致的。

![image-20220131011013060](https://github.com/eazzhao/pic/blob/main/image-20220131011013060.png)

如图，www.f5.com是解析结果是一个A记录，使用轮询的负载均衡算法，关联了一个pool，这个pool包含三个virtual server，分别是216.34.94.32、192.65.100.106、207.17.117.20，当被请求时候，会通过二次负载的算法找到一个最优解，第一次是通过wide ip 找最优pool，第二次是从pool中找最优vs。

##### Wide ip参数：

###### Name：

Wide IP 的name是必须参数，这个就是你想要智能解析的dns域名，你可以使用通配符在wide ip name中，\*代表多个字符，？代表单个字符，这可以帮你减少别名的数量。举个例子，www.f5.com是最精确的请求，智能匹配到www.f5.com这个域名，而ww?.f5.com可以匹配到www1.f5.com和wwa.f5.com，\*.f5.com则可以匹配到以f5.com结尾的所有域名。

###### Alias：

别名，如果配置了别名，则在匹配到别名的时候使用关联的wide ip策略进行解析，如果其他的wide ip和别名同时可以处理一个请求，则会优先按照wide ip的策略进行处理。

###### Load Balancing Method：

wide ip一般会关联多个pool，这里的负载均衡策略是针对第一次wide ip进行pool选择时候配置的。

###### Persistence：

持久性功能，当开启，相同的源地址将会解析到同一个解析记录，这适用于有状态应用，可以配置TTL用于配置时间，同时可以针对ip地址范围进行持久性配置。

###### Last Resort Pool：

只有在所有pool都不能使用的情况下，才会启用Last Resort Pool，这个pool通常配置致歉服务器。

在使用Last Resort Pool的时候，你需要注意wide ip关联的pool不能使用Return to DNS作为fallback负载均衡的策略，否则不能生效。

#### 实验

##### 创建一个wide ip

GUI

路径：DNS  ››  GSLB : Wide IPs : Wide IP List  ››  New...

配置：

- Name：www.train10.com
- Type：A
- Pool List：train10_http1_pool

![image-20220201160021650](https://github.com/eazzhao/pic/blob/main/image-20220201160021650.png)

TMSH

~~~
create gtm wideip a www.train10.com pools add { train10_http1_pool }
~~~

##### 测试

当使用dig +short @10.10.10.50 www.train10.com进行请求的时候，他会在pool其中使用配置的轮训方式进行交替响应，但是这个轮询结果也取决于你的cpu个数，因为每一次响应都是由一个cpu进行的处理，轮训算法也是基于当前cpu做的，所以假设F5有4个cpu，你访问的前四次可能都是一个结果。因为这四次被四个不同cpu处理。

在Statistics  ››  Module Statistics : DNS : GSLB  ››  Pools : train10_http1_pool : A中，可以看到每一个请求都是被preferred负载算法处理了，使用的是pool配置好的轮询算法。

![image-20220201162000067](https://github.com/eazzhao/pic/blob/main/image-20220201162000067.png)

配置完别名，比如*.abc.com，则使用dig +short @10.10.10.50 wwws.abc.com进行解析，会发现解析结果和www.train10.com的解析结果是一样的。但是w.asd.com是不能解析的，因为匹配不到wide ip或者别名。

#### 4.4.8状态信息和统计信息

![image-20220209221956414](https://github.com/eazzhao/pic/blob/main/image-20220209221956414.png)

黑色的圆形是手工点击disable，黑色菱形是手工点击offline，红色菱形是由于检测失败，蓝色方块是未知状态，比如没有配置监控，绿色圆形表示状态正常。



## 第五章：使用LDNS探测器和度量

### 目标

- 描述probe如何获取的路径信息
- 配置wide ip使用路径负载均衡算法
- 查看相关路径信息和解析统计

### 组成

监控器（monitor）：用于检测虚拟服务是否健康，以及检测性能和负载

探测器（probe）：检测LDNS和你的数据中心的网络的路径

### 什么是LDNS Probes

LDNS probe设计出来适用于检测数据中心到LDNS的路径，如果你的wide ip池指定的负载均衡方式是Quality of Service，Round Trip Time，Completion Rate，Hops的一种，，则probe会请求数据中心到LDNS的路径。

下图就是从数据中心到ldns进行检测的示意图，收集信息用于负载解析的指标。

![image-20220201164131353](https://github.com/eazzhao/pic/blob/main/image-20220201164131353.png)



LDNS Probes 种类：

- DNS_REV：向local DNS发起LocalDNS本机IP的PTR请求。
- DNS_DOT： 向local DNS发起一个包含"."的测试, 也就是向目标LocalDNS请求root清单，该解析一般默认配置的DNS服务器均提供支持。
- TCP：发起一个TCP的包。
- UDP：发起一个UDP的包。
- ICMP：发起一个ICMP 的ping 包。

#### LNDS probe怎么工作

当需要给智能解析需要收集度量值数据时，probe将会初始化。他可能不自己收集，而是委派其他的gtm或者ltm系统，然后再共享数据到同步组里。

LDNS probe的配置在DNS  ››  Settings : GSLB : Metrics Collection中。

![image-20220202233348180](https://github.com/eazzhao/pic/blob/main/image-20220202233348180.png)![image-20220202233412928](https://github.com/eazzhao/pic/blob/main/image-20220202233412928.png)

#### 实验

现在centos7-2设备上添加两条路由route add -net 10.10.10.0/24 gw 2.2.2.2和route add -net 10.10.17.0/24 gw 2.2.2.2，在v13中，如果ldns和F5是直连的则F5无法显示path的度量值。但是v15可以显示。

##### 修改度量值收集

GUI

路径：DNS  ››  Settings : GSLB : Metrics Collection

配置：

- Paths TTL：30
- Paths Retry：15
- Inactive Path TTL：60
- Metrics Collection Protocol：DNS_REV> DNS_DOT> ICMP> TCP> UDP
- Inactive LDNS Cache TTL：300

![image-20220202233557987](https://github.com/eazzhao/pic/blob/main/image-20220202233557987.png)

TMSH

~~~
modify gtm global-settings  metrics path-ttl 30 paths-retry 15 inactive-paths-ttl 60 metrics-collection-protocols replace-all-with { dns-rev dns-dot icmp udp tcp } inactive-ldns-ttl 300
~~~

##### 测试ldns 探针和度量值收集

GUI

路径：DNS  ››  GSLB : Pools : Pool List  ››  Members : train10_http1_pool : A

配置：

- Preferred修改成：RTT

![image-20220203201520144](https://github.com/eazzhao/pic/blob/main/image-20220203201520144.png)

TMSH

~~~
modify gtm pool a train10_http1_pool load-balancing-mode lowest-round-trip-time 
~~~

##### 测试

使用 

~~~
 for i in `seq 1000`;do sleep 1;dig @2.2.2.1 +short www.train10.com;done
~~~

进行访问，在GUI上通过Statistics  ››  Module Statistics : DNS : GSLB  ››  Local DNS可以查看到2.2.2.1，当然也可是使用tmsh的命令进行查看，show gtm ldns。

![image-20220203205017026](https://github.com/eazzhao/pic/blob/main/image-20220203205017026.png)

经过一段时间，再进入Statistics  ››  Module Statistics : DNS : GSLB  ››  Paths，查看路径度量值，如下图，当然也可是使用tmsh的命令进行查看，show gtm path。这里的RTT应该是以微秒为单位。加入你发起dig请求之后很快的点进这个界面，你会发现，这里的RTT时间可能为0，那是因为还没有探测成功，等几秒，就有结果了。

![image-20220203211003666](https://github.com/eazzhao/pic/blob/main/image-20220203211003666.png)

如果你把所有的统计都清空，你会发现在度量值收集完成之前，会使用alternate算法进行负载均衡，直到度量值收集完成，才会使用RTT进行负载均衡，如下。

![image-20220203211912999](https://github.com/eazzhao/pic/blob/main/image-20220203211912999.png)

回显结果如下，这个回显完全基于RTT参数进行负载均衡，他是一个动态变化的回显。

注：为了实验效果，我把pool中的ttl改成了0，所以他没有缓存时间，响应的结果是实时的。

![image-20220203212047546](https://github.com/eazzhao/pic/blob/main/image-20220203212047546.png)

当你停掉这个for循环，1分钟后，你会发现LDNS和PATH中的信息就消失了，这个消失时间和你第一步配置的Inactive Path TTL参数有直接关系。探测时间与Paths TTL有直接关系，本次时间是每30秒探测一次，通过tcpdump抓包可以看到。



## 第六章：负载智能dns解析

### 6.1两层负载均衡（two-tiered load balancing）

当BIG-IP dns接收到一个dns请求，他会使用两层负载均衡的方法选择一个最好的解析结果。
1、第一次尝试，使用wide IP 的负载方法选择最好的pool池子。
2、第二次尝试，使用pool的负载方法选择最好的virtual server。

![image-20220203221305607](https://github.com/eazzhao/pic/blob/main/image-20220203221305607.png)

#### 每个pool池的三个层级轮训方法

执行顺序如下：

- preferred：最优的负载方法。包含动态和静态方法。
- alternate：当preferred因为缺少度量值（metric）导致不能使用时候选择的方法，包含动态和静态，但不能基于path。通常这里选用静态。
- fallback：当alternate因为缺少服务器度量值（server metric）时候选用的方法。

最优解当然是通过preferred的负载方法计算得出，但是当度量值（metric）还没有收集完成，动态负载均衡算法无法使用，这时候就需要使用alternate的静态算法，但是也可能由于到vs的网络不通，导致无法检测vs是否可用，这时候，fallback作为兜底方法将会被启用。

#### 全球负载均衡默认设置

注：仅翻译，并未测试。

- respect fallback dependency：如果开启，并且需要使用fallback进行负载均衡，则会基于virtual server的状态进行回复，如果关闭（默认），并且使用fallback负载方案，则可能回复一个不可用virtual server。
- ignore path ttl：如果开启，将忽略path ttl，这适用于基于path负载的方法，如果关闭（默认），一旦ttl超时，他就不能作为度量值进行解析。
- verify virtual server availability：如果开启（默认），在解析这个请求之前，dns系统先检查virtual server的可用性。

![image-20220203223114909](https://github.com/eazzhao/pic/blob/main/image-20220203223114909.png)

### 6.2静态负载方法

- round robin
- ratio
- global availability
- static persist
- drop packet
- topology
- falback ip
- return to dns
- none

#### round robin：

![image-20220205154944139](https://github.com/eazzhao/pic/blob/main/image-20220205154944139.png)

​	轮询，就是顺序调用pool和pool member，如下图。

![image-20220205154954522](https://github.com/eazzhao/pic/blob/main/image-20220205154954522.png)

#### ratio：

![image-20220205155101769](https://github.com/eazzhao/pic/blob/main/image-20220205155101769.png)

权重，高权重的将会获得更多次选择。如下图。他的执行顺序是先逐个取值，进行一轮之后，再进行第二轮，对于3号，第一轮权重值被取完，则不进行第二轮取值。以此类推。

![image-20220205155404844](https://github.com/eazzhao/pic/blob/main/image-20220205155404844.png)

#### global availability：

![image-20220205155530200](https://github.com/eazzhao/pic/blob/main/image-20220205155530200.png)

这种算法下，big-ip总是会使用第一个pool和第一个vs进行回复，所以你配置的pool和pool member顺序尤为重要。只有第一个vs不能用，才会选择第二个vs。但是当第一个vs恢复，又会将第一个vs作为最优解进行回复。如下图。

![image-20220205155823909](https://github.com/eazzhao/pic/blob/main/image-20220205155823909.png)

总是使用第一个可用的pool和virtual server，你可以调整顺序。如果pool1先故障，之后又恢复，则会向用户发送pool2，然后又继续发送pool1。

![image-20220203224846761](https://github.com/eazzhao/pic/blob/main/image-20220203224846761.png)

![image-20220203224908805](https://github.com/eazzhao/pic/blob/main/image-20220203224908805.png)

#### static persist：

![image-20220205155924567](https://github.com/eazzhao/pic/blob/main/image-20220205155924567.png)

这个算法只能用于pool中，和global availability相似，static persist总是使用第一个可用的vs，但是不同的是他会对每一个ldns进行哈希，哈希过后，vs的顺序是不一样的，然后再取第一个可用vs作为最优解。

![image-20220205160612373](https://github.com/eazzhao/pic/blob/main/image-20220205160612373.png)

当1号不可用，则会使用序列中的第二个vs作为最优解。

![image-20220205160641026](https://github.com/eazzhao/pic/blob/main/image-20220205160641026.png)

#### drop packet：

如果vs都不可用，期望啥都不回复，则可以在alternate上使用drop packet。这种情况dns会尝试解析，但如果失败，就啥都不回复，ldns等待超时然后请求其他的dns。

#### fallback ip：

只回复fallback ip，这个ip在回复之前是不会做可用性检查的。如果你想在preferred和alternate不可用的时候使用fallbcak ip，你可以配置这个负载方法。

#### topology：

基于拓扑的响应，取决于配置。后边详细讲。

#### return to dns：

使用bind中对应域名的记录解析

### 6.3动态负载方法

- round trip time
- Completion rate
- hops
- least connnection
- kilobytes per second 
- cpu
- packet rate
- virtual server capacity
- virtual server score
- quality of service

![image-20220203225731658](https://github.com/eazzhao/pic/blob/main/image-20220203225731658.png)

#### round trip time：

![image-20220205160835780](https://github.com/eazzhao/pic/blob/main/image-20220205160835780.png)

RTT使用数据中心到ldns最快的节点作为最优解，这些度量值都是由big3d同步到各个设备上。RTT是不能使用在alternate中的。如果RTT的计算结果相同，则会在相同的结果中轮询作为最优解。

![image-20220205161313378](https://github.com/eazzhao/pic/blob/main/image-20220205161313378.png)

#### Completion rate：

![image-20220205161337887](https://github.com/eazzhao/pic/blob/main/image-20220205161337887.png)

和RTT很像，Completion rate选择丢包和超时最少的vs作为最优解，同样他也不能作为alternate负载算法。

#### hops：

![image-20220205161547713](https://github.com/eazzhao/pic/blob/main/image-20220205161547713.png)

选择一个从datecenter到ldns条数最少的节点作为最优解，它使用traceroute工具去测量跳数。

![image-20220205161932992](https://github.com/eazzhao/pic/blob/main/image-20220205161932992.png)

#### least connnection：

![image-20220205161947324](https://github.com/eazzhao/pic/blob/main/image-20220205161947324.png)

使用vs连接数最少的节点，他是通过bigip从F5设备上获得的数据，通过snmp从非F5设备上获得的数据。

![image-20220205162121806](https://github.com/eazzhao/pic/blob/main/image-20220205162121806.png)

#### kilobytes per second ：

![image-20220205162307593](https://github.com/eazzhao/pic/blob/main/image-20220205162307593.png)

使用流量最小的节点。他是通过bigip从F5设备上获得的数据，通过snmp从非F5设备上获得的数据。

#### cpu：

![image-20220205162505267](https://github.com/eazzhao/pic/blob/main/image-20220205162505267.png)

使用cpu最小的节点。他是通过bigip从F5设备上获得的数据，通过snmp从非F5设备上获得的数据。

#### packet rate：

![image-20220205162142326](https://github.com/eazzhao/pic/blob/main/image-20220205162142326.png)

和least connnection相似，使用数据包速率最少的节点，他是通过bigip从F5设备上获得的数据，通过snmp从非F5设备上获得的数据。

![image-20220205162252968](https://github.com/eazzhao/pic/blob/main/image-20220205162252968.png)

#### virtual server capacity：

![image-20220213160450148](https://github.com/eazzhao/pic/blob/main/image-20220213160450148.png)

基于pool池中可用vs个数去配置权重，然后进行负载。

#### virtual server score：

![image-20220213160533318](https://github.com/eazzhao/pic/blob/main/image-20220213160533318.png)

只能用于ltm上配置了score的vs。

#### quality of service：

你可以使用以上多个度量值进行综合定义，去进行负载均衡，下图就是说你可以使用哪些度量值决定qos的算法。和其他的动态算法一样，如果其中一个度量值没有收集完数据，qos是无法进行计算的。

![image-20220205151300848](https://github.com/eazzhao/pic/blob/main/image-20220205151300848.png)

举个例子，比如，我们对virtual server capacity 和round trip time定义了权重，分别是20和10.

![image-20220205152757204](https://github.com/eazzhao/pic/blob/main/image-20220205152757204.png)

其中，vs_100.10.10.1的得分通过公式

~~~
(6*20+3*10）/(20+10)=5
~~~

算得为5，以此类推，分别是上图的结果，所以最优解是100.10.10.3。



### 6.4负载均衡算法列表（网上的）

忘记是网上找的还是官网的文档，写的不错

#### 静态负载均衡算法

| 算法                | 描述                                                         | 使用场景                                                     |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| drop packet         | 丢弃DNS请求                                                  | 确保GTM不将DNS解析成不可用的IP                               |
| fallback IP         | 将DNS请求解析成指定的IP，即fallback IP ，GTM不监控这个IP可用性 | 当主用和备用都不可用时，GTM就会用fallback IP回应DNS请求，不管fallback IP 是否可用。相当于逃生通道 |
| global availability | 顺序分配，只有前面的IP不可用时，才会将DNS解析到后面的服务器  | 服务器之间性能或其他方面不同，有偏好承载业务的服务器         |
| None                | 如果备用的负载分担方式是none,GTM直接跳过备用方式，使用fallback定义的方式进行负载分担；如果fallback方式是none,且配置了多个pool，直接使用下个pool；如果所有pool都不可用，返回一个pool的聚合地址;如果所有地址池的首选的负载均衡方式都已经配置，且备选和fallback方式为none,当首选负载分担方式无法选出IP时，使用下一个可用的pool | 未想到使用该方式的场景                                       |
| ratio               | 按权重将DNS请求分配到不同的服务器                            | 用于服务器之间性能不同，或者对某些服务器有偏好的情况         |
| return to DNS       | 使用本地DNS回应域名解析请求                                  | 用于临时将一个pool从服务中移除                               |
| round-robin         | 轮询                                                         |                                                              |
| static persist      | 根据哈希算法，将相同的IP地址的请求解析到相同的VS上           | 用于特定源地址解析到相同的VS上场景                           |
| topology            | 根据DNS请求中的地理位置信息，返回和请求地理相近的域名解析，需要预先配置拓扑的记录 | 期望用户请求访问同区域或同数据中心的资源                     |

#### 动态负载均衡算法

动态负载算法根据big3d agent收集的当前性能的指标和指定的算法，返回指定IP。

| 算法             | 描述                                                         |
| ---------------- | ------------------------------------------------------------ |
| completion rate  | 如果一个VS和客户LDNS在数据包交互过程中保持最小的丢包或最少的超时包，GTM将使用该VS回应DNS请求 |
| CPU              | GTM使用当前CPU利用率最小的VS作为DNS请求的回应                |
| hops             | GTM使用 和客户之间路由跳数最小的VS作为DNS请求的回应          |
| kbyte/s          | 使用当前处理流量最少的VS作为DNS请求的回应                    |
| least connection | 使用最小连接数的VS作为DNS请求的回应                          |
| packet rate      | 使用处理包数量最少的VS作为DNS请求的回应                      |
| Qos              | GTM在配置了针对每个VS的测量后，使用Qos分数最高的VS作为DNS请求的回应 |
| RTT              | 使用和客户LDNS RTT最短的 VS作为DNS请求的相应                 |
| VS score         | 配置了如果VS使用了LTM，可以使用VS score 最高的VS作为DNS请求的回应 |
| VS capacity      | 如果配置了多个pool,根据每个pool可用的VS分配权重，权重最高的pool接收最多流量，同样pool中权重最高的server接收最流量，该算法所有的pool的server  都会接受到流量。 |

### 6.5 日志 LOG

你可以使用linux 的syslog，也可以使用高速日志存储系统，高速的日志服务器可以选择splunk，remote high-speed syslog等。高速日志系统各组件关系如下，高速日志系统搭建不做介绍。

![image-20220205165946130](https://github.com/eazzhao/pic/blob/main/image-20220205165946130.png)

#### 日志输出内容

![image-20220205171046853](https://github.com/eazzhao/pic/blob/main/image-20220205171046853.png)

#### 日志输出样式

![image-20220205171108159](https://github.com/eazzhao/pic/blob/main/image-20220205171108159.png)

#### 实验

##### 修改wide ip的日志选项

GUI

路径：DNS  ››  GSLB : Wide IPs : Wide IP List  ››  Properties : www.train10.com : A

配置：

- Load-Balancing Decision Log：全部勾选

![image-20220205171046853](https://github.com/eazzhao/pic/blob/main/image-20220205171046853.png)

TMSH

~~~
modify gtm wideip a www.train10.com load-balancing-decision-log-verbosity { pool-member-selection pool-member-traversal pool-selection pool-traversal }
~~~

##### 修改log profile

GUI

路径：DNS  ››  Delivery : Profiles : Other : DNS Logging  ››  New...

配置：

- Name：local_dns_logging_profile
- Log Publisher：default-ipsec-log-publisher
- Log Responses：enable

![image-20220205173106366](https://github.com/eazzhao/pic/blob/main/image-20220205173106366.png)

TMSH

~~~
 create ltm profile dns-logging local_dns_logging_profile log-publisher default-ipsec-log-publisher enable-response-logging yes
~~~

##### 更新dns profile

GUI

路径：DNS  ››  Delivery : Profiles : DNS  ››  Properties : dns

配置：

- Logging：enabled
- Logging Profile：local_dns_logging_profile

![image-20220205173340147](https://github.com/eazzhao/pic/blob/main/image-20220205173340147.png)

TMSH

~~~
modify ltm profile dns dns enable-logging yes log-profile local_dns_logging_profile 
~~~

##### 测试

使用

~~~
for i in `seq 1000`;do sleep 1;dig @2.2.2.1 +short www.train10.com;done
~~~

发起访问，再通过System  ››  Logs : Local Traffic查看日志，或者使用 tail -f /var/log/ltm进行查看。

### 6.6 手工恢复

在使用global availability的负载算法时候，会出现一个问题，假设最优解此时不可用了，则会使用第二个vs作为最优解，但如果第一个vs恢复，则dns解析结果又会变为第一个vs，这种情况，如果发生中断的应用无法从主站点和辅助站点之间复制数据，就可能出现数据错误问题，这时应该由管理员判断恢复时间，比如找一个流量最小的时候进行恢复，从而减小影响面。

#### 示例

![image-20220205180837307](https://github.com/eazzhao/pic/blob/main/image-20220205180837307.png)

正常情况写解析的地址是A和X但是当两个vs失效，则会解析成B和Y，但是A和X的图标会变得不一样，A会变成黑色菱形，而X会变成红色菱形，此时如果A和X恢复，左侧的会继续解析成B，并且A的图标变成黑色圆形，但是右侧的会解析成X，并且X的图标会变成绿色圆形。

![image-20220205181229404](https://github.com/eazzhao/pic/blob/main/image-20220205181229404.png)

![image-20220205181331707](https://github.com/eazzhao/pic/blob/main/image-20220205181331707.png)

只有管理员手工恢复才能将A的图标变为绿色圆形。

![image-20220205181411493](https://github.com/eazzhao/pic/blob/main/image-20220205181411493.png)

#### 配置位置

![image-20220205181527916](https://github.com/eazzhao/pic/blob/main/image-20220205181527916.png)

### 6.7 基于拓扑的负载

如果你的数据中心在多个国家或者大洲有建设，那么基于拓扑的负载均衡是最好的选择，你可以配置ip的地理位置，或者使用F5提供的地理信息数据，再或者你可以购买第三方的数据库，dns将会提供一个最近的vs作为最优解。

![image-20220207224926986](https://github.com/eazzhao/pic/blob/main/image-20220207224926986.png)

基于拓扑的负载均衡算法可以用于wide ip选择pool池，也可以应用在pool池选择vs的时候。

配置步骤：

- 创建一个区域（可选）
- 创建拓扑记录
- 将基于拓扑的负载均衡算法应用于wide IP或者pool

![image-20220208135441267](https://github.com/eazzhao/pic/blob/main/image-20220208135441267.png)

如果在wide IP选择一个pool池的时候，没有对应的拓扑记录，则会使用轮询的算法进行负载，如果在pool选一个vs的时候，没有找到对应的拓扑记录，则会使用alternate负载均衡算法。

big-ip 使用ip geolocation database存储ip地理信息，默认的数据库中提供ipv4的大洲、国家、市县、运营商和组织信息，提供ipv6的大洲和国家信息。

默认的数据库文件被存放在/usr/share/GeoIP/文件夹下，更新的话请参照http://downloads.f5.com，把下载的文件放置在/shared/GeoIP/文件夹中。

#### 自定义记录

你还可以自定义，topology的记录存储在bigip_gtm.conf下。格式如下：

- an ldns request source statement
- a destination statement 
- an operator
- a weight

其中source和destination可以是大洲、国家、运营商，子网等信息，operator可以填入is或者is not，weight作为权重，在多条记录同时被匹配上时weight值高的将会被选为最优解。

#### 理解topology的匹配规则

拓扑记录的顺序取决于配置内容和是否打开了最长匹配。

最长匹配开启之后，为确保查询最快，会自动更改拓扑记录的顺序，将最最长匹配记录放在列表最顶端，而最短匹配放在底部。

#### 选取过程

先根wide ip的配置去匹配拓扑数据destination信息，再通过operator（is OR is not）进行判断ldns ip是否满足source的配置，如果满足就得分，如果不满足就不得分，最后选择的跟高的条目作为最优解。

##### 基于拓扑从wide ip中选pool

例子：

![image-20220208123816298](https://github.com/eazzhao/pic/blob/main/image-20220208123816298.png)

在这个例子中，wide ip 使用基于拓扑的负载均衡算法去选择最优解，当一个请求发来，会先根据wide ip的配置发现有两个pool池作为备选，分别是p1和p2，这时匹配到两个拓扑条目，再查找ldns ip是否是欧洲地址，在进行比较，如果是欧洲地址，则第一条得分高，返回vs1，如果不是欧洲地址，则第二条得分高，返回vs2。

![image-20220208130222556](https://github.com/eazzhao/pic/blob/main/image-20220208130222556.png)

上边这个配置是一个有问题的配置，我们来看一下，当一个请求发来，会先根据wide ip的配置发现有两个pool池作为备选，分别是p1和p2，这时匹配到两个拓扑条目，当ldns ip不是100.10.17.20的时候，第一条没有匹配上，所以不得分，第二条匹配上，所以得5分，所以第二条作为最优解。但是如果ldns ip 是100.10.17.20的时候，第一条匹配上，得4分，第二条因为是0.0.0.0/0，表示所有，所以第二条得5分，5分优于4分，所以依然会将第二条作为最优解，显然这不是我们想要的结果，我们只要调整第一条的score值到6，就可以避免这种情况出现。

![image-20220208133225963](https://github.com/eazzhao/pic/blob/main/image-20220208133225963.png)

再看下一个例子，这个例子的每一个score都是5，你通过上边相同的解析过程会发现ip为100.10.17.20的ldsn最优解会在p1、p2、p3中间轮询，而ip为100.10.17.0/24的ldsn最优解会在p2、p3中间轮询，其他的ldns最优解是p3。这样也是不符合预期的，我们应该将明细的score值调高，这样才能返回唯一的最优解。

##### 基于拓扑从pool中选vs

![image-20220208133910124](https://github.com/eazzhao/pic/blob/main/image-20220208133910124.png)

选择过程和wide ip选择pool是一样的，如果ldns ip在150.0.0.0/8内，则选择seattle作为最优解，否则选择london作为最优解。

![image-20220208135103697](https://github.com/eazzhao/pic/blob/main/image-20220208135103697.png)

这个配置，由于它指定了，只有vs是10.10.18.0/24的，且ldns是美国的，才会得分，其他的都不能得分，所以美国的ldns解析的结果一定是在10.10.18.0/24这个范围内。其他地区的ldns解析的结果一定在10.10.19.0/24这个范围内。

#### 实验

在实验之前需要在创建一个pool池，并且pool中包含至少两个vs，建议ttl配置成1，并将新建的train10_http2_pool关联到www.train10.com中。

~~~
create ltm pool gtm_a_80 {members add {172.16.20.5:80} monitor gateway_icmp }

create ltm virtual gtm_a_80 destination 16.16.16.16:80 pool gtm_a_80 

create ltm virtual gtm_a_80_2 destination 17.17.17.17:80 pool gtm_a_80 

create gtm pool a train10_http2_pool ttl 1 members add { seattle_dns_server:/Common/gtm_a_80 seattle_dns_server:/Common/gtm_a_80_2 } load-balancing-mode lowest-round-trip-time 

modify gtm wideip a www.train10.com pools add { train10_http2_pool }
~~~

##### 创建一个topology记录

GUI

路径：DNS  ››  GSLB : Topology : Records  ››  New Topology...

配置：

![image-20220208141219187](https://github.com/eazzhao/pic/blob/main/image-20220208141219187.png)

TMSH

~~~
create gtm topology ldns: continent EU server: pool train10_http1_pool score 100
~~~

在创建一个非欧洲的解析到train10_http2_pool中。

~~~
create gtm topology ldns: not continent EU server: pool train10_http2_pool score 99
~~~

修改www.train10.com的负载均衡算法为Topology

~~~
modify gtm wideip a www.train10.com pool-lb-mode topology 
~~~

##### 测试：

在centos2上使用

~~~
for i in `seq 1000`;do sleep 1;dig @2.2.2.1 +short www.train10.com;done
~~~

 发现解析的地址在train10_http1_pool内，而在centos1上执行此命令，发现解析的地址在train10_http2_pool内。



## 第七章：同步组

big-ip dns智能解析最重要的目标之一是确保用户解析到最好的资源上，big-ip dns可能被放置在多个位置，比如多个数据中心，如果你想让他们协同工作，那么你需要给他们提供相同的GSLB配置和指标。

一个sync 组由多个big-ip dns组成，他们共享GSLB配置和度量值。他们有唯一的组名。

#### 同步和非同步的内容

![image-20220208154444542](https://github.com/eazzhao/pic/blob/main/image-20220208154444542.png)

#### 创建前提

- 使用相同的系统版本
- 同步参数需要一致
- 相同的ntp
- 打开tcp 4353
- big3d程序版本相同
- 有效的证书

#### 添加一个big-ip到同步组

和添加一个F5设备作为server一样，需要手工添加配置，然后在新设备上使用gtm_add脚本将新系统添加到同步组中。（可能需要先执行bigip_add进行证书交换）

![image-20220208155459041](https://github.com/eazzhao/pic/blob/main/image-20220208155459041.png)

当执行gtm_add的时候，会发生以下两件事：

- GSLB配置将会同步到新设备上
- 组名将会同步到新设备上

#### 实验

##### 添加一个F5设备作为server

参考之前的添加方式。

##### 创建一个同步组

在gtm设备上做。

GUI

路径：DNS  ››  Settings : GSLB : General

配置：

- Synchronize：enabled
- Group Name：sys_name_a
- Synchronize DNS Zone Files：enabled

![image-20220208214754814](https://github.com/eazzhao/pic/blob/main/image-20220208214754814.png)

TMSH

~~~
modify gtm global-settings  general synchronization yes synchronization-group-name sycn_name_a synchronization-time-tolerance 10 synchronize-zone-files yes 
~~~

##### 交换证书

两台都需要使用bigip_add进行交换证书，参考之前的添加方式。

##### 加入同步组

在新加入的F5设备上，使用linux bash命令

~~~
gtm_add 10.10.10.31
~~~

将自己添加到同步组中。期间需要你输入y或者yes，表明你需要进行下一步操作。

##### 预期效果

我们通过网页查看，会发现新加入的F5设备配置和10.10.10.13的设备的是一致的，这时在右边的F5上添加一个pool，左边的也会同步进来。同时两个GSLB : General会被配置成一样的。

![image-20220208222320136](https://github.com/eazzhao/pic/blob/main/image-20220208222320136.png)









相关链接

[BIG-IP GTM Configuration](https://techdocs.f5.com/kb/en-us/products/big-ip_gtm/manuals/product/gtm-concepts-11-5-0/4.html)
[Module 2: Wide-IP Configuration](https://clouddocs.f5.com/training/community/big-iq-cloud-edition/html/class10/module2/module2.html)

