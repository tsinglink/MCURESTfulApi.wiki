# **Q2HTTP简介**
<!-- TOC -->
- [Q2HTTP简介](#Q2HTTP简介)
    - [实现背景](#实现背景)
    - [系统结构](#系统结构)
    - [事件接收](#事件接收)
        - [特点](#特点)     
    - [token与cookie](#token与cookie)
    - [接口响应码](#接口响应码)
    - [相关接口](#相关接口)
        - [登录](#登录)
        - [获取设备列表](#获取设备列表)
        - [获取设备视频列表(单个设备)](#获取设备视频列表单个设备)
        - [获取设备视频列表(多个设备)](#获取设备视频列表多个设备)
        - [请求音视频token(即StartStream)](#请求音视频token即startstream)
        - [查询前端录像](#查询前端录像)
        - [查询云录像云抓拍](#查询云录像云抓拍)
        - [旋转云台](#旋转云台)
        - [缩放图像](#缩放图像)
        - [调整焦点](#调整焦点)
        - [调整焦点](#调整焦点)
        - [前往最原始预置位](#前往最原始预置位)
    - [接收事件](#接收事件)
    - [TRY IT](#try-it)
    - [应用](#应用)
    - [接口添加规范](#接口添加规范)
        - [接口名与路径](#接口名与路径)
        - [接口参数](#接口参数)
        - [接口方法](#接口方法)    
<!-- /TOC -->


Q2HTTP是基于Node.js开发的,将iCVS协议转换为HTTP(s)协议的一个程序.
### 实现背景
我们目前所有的业务都是基于ICVS协议来设计和处理.我们实现了一套完整且成熟,稳定的安防解决方案.但是ICVS协议也有诸多不足之处:
- **开发入门门槛偏高**.ICVS底层库是基于C/C++语言的,对于一些应用型的开发者而言,比较复杂.比如现在的C#,java,javascript等,这些高级语言的编程习惯跟C\C\++有很大的区别,使用我们的接口格式进行开发,会感觉很吃力.而且最终它们都需要在C层做一套封装才能用.
- **浏览器插件** 前端web开发时,现有的插件会涉及到浏览器的兼容问题
- **SDK支持** 我们针对第三方开发者开发的sdk,有很多种语言版本的.开发\维护\支持等等,工作量都比较大.让用户在很短的事件内接受我们的SDK架构,是比较困难的一件事.但是如果HTTP协议,那就简单多了.
- **互联网业务扩展** 比如小程序,H5 APP等等,Hybrid APP等,基于现有协议无法实现.

Q2HTTP可以将ICVS协议转换为HTTP(s)协议+WebSocket(s)的协议.便可以解决以上问题;


### 系统结构

```
sequenceDiagram
客户端\浏览器->>Q2HTTP:通过POST请求,发送ICVS地址\端口\用户名\密码等信息,请求认证
Q2HTTP->>ICVS:使用客户端的认证参数,通过MC,连接ICVS
ICVS->>Q2HTTP:认证通过,Q2HTTP保存session
Q2HTTP->>客户端\浏览器:响应成功
客户端\浏览器->>Q2HTTP:发送请求,带着Cookie信息.
Q2HTTP->>ICVS:验证session,如果成功,则通过MC发送到ICVS服务器
ICVS->>Q2HTTP:响应
Q2HTTP->>客户端\浏览器:响应

```
### 事件接收
```
sequenceDiagram
客户端\浏览器->>Q2HTTP:通过WebSocket建立长连接
ICVS->>Q2HTTP:通过MC发送事件
Q2HTTP->>客户端\浏览器:通过WebSocket发送事件
```
#### 特点
- 安全性.Q2HTTP可以部署在HTTPS+WSS服务器.保证了安全性.
- 非阻塞,单线程,避免了多线程容易导致的资源占用和各种不稳定因素.同时能保证较大规模的并发.
- 错误处理.Q2HTTP可将ICVS平台的错误码返回给客户端.比如-306密码错误或者2010路由失败.
- 与ICVS平台间建立的MC长连接.能保证客户端的请求->响应的速度.
- MC公用.即多个一样登录参数的客户端,公用一个MC连接.同样,增加了客户端响应速度,降低了资源消耗.
- 断线重连.MC断开时,在有需要的情况下,会再发起连接.
- 与ICVS平台是一对多的关系,也就是说一个Q2HTTP可以连接多个ICVS平台.


### token与cookie
Q2HTTP接口需要验证.

调用接口之前,首先需要进行登录.登录成功后,服务器会生成本次会话的session,后续请求时,根据session来认证.这要求客户端需提供cookie给服务器.

使用cookie获取列表:
```
curl --cookie "connect.sid=xxxxxxx;" "http://127.0.0.1:3000/icvs2/C_CAS_QueryPUIDSets?offset=100&count=2"
```

在登录时,服务器也会返回一个token字段给客户端,在有些情况下不方便提供cookie的,也可以使用token作为参数,通过url带给服务器.服务器也会通过认证.

使用token获取列表:
```
curl "http://127.0.0.1:3000/icvs2/C_CAS_QueryPUIDSets?offset=100&count=2&token=xxxxxxx"
```

### 接口响应码:
服务器给客户端响应中,可能会有个errcode字段,表示结果.

- 当没有errcode字段,或者该字段为0时,表示响应成功.
- 当errcode字段不为0,表示响应失败.一般而言会返回icvs错误码,比如2010,表示路由失败;

### 相关接口:
#### 登录
```
POST    /icvs2/login
内容:
{address:xxx,port:xxx,user:xxx,epid:xxx,password:xxx,fixaddr:xxx}

```
```
// 成功
curl -X POST -d "address=IP&port=PORT&user=USER&password=PASSWORD&epid=EPID" http://127.0.0.1:3000/icvs2/login
{"msg":"OK","token":"xxxxxx"}   // 没有errcode字段,或者errcode为0,表示成功.msg为状态描述,token为服务器生成的会话token
// 失败(密码错误)
curl -X POST -d "address=IP&port=PORT&user=USER&password=PASSWORD&epid=EPID" http://127.0.0.1:3000/icvs2/login
{"errcode":-306,"msg":"GetConnectStatus error:-306"}
```

#### 获取设备列表
```
GET /icvs2/CAS/C_CAS_QueryPUIDSets?offset=0&count=3 // offset/count表示偏移和要获取的总个数.
参数:
offset?0  起始位,默认为0;
count?200  返回的最大数量,默认为200;
```
```
// 注意,非登录接口需要带上cookie
curl --cookie "connect.sid=s%3AxMy3Ezzy9cARjwiVpWGKVytG2cwgWFEA.rF7n8SL%2FKZ8xWIwdcRqCr%2BWh8RuQySQDzFqyKq6WGXs;" "http://127.0.0.1:3000/icvs2/CAS/C_CAS_QueryPUIDSets?offset=100&count=2"
[{"AllowFlag":"1","Longitude":"","Latitude":"","Remark":"","Name":"","Description":"","Enable":"1","OnlineFlag":"0","Model":"TSC610-C-1H","Type":"ENC","ProducerID":"00008","HardType":"","HardwareVersion":"V1.0.0.0.0.0.6.13-1.1","SoftwareVersion":"v2.0.18.0317","DeviceID":"","$t":"201115200536871567"},{"AllowFlag":"1","Longitude":"","Latitude":"","Remark":"","Name":"8F010017EABA1CE3","Description":"","Enable":"1","OnlineFlag":"0","Model":"TSC610-A-1H","Type":"ENC","ProducerID":"00001","HardType":"","HardwareVersion":"V1.0.0.0.0.0.6.13-1.1","SoftwareVersion":"v2.0.18.0317","DeviceID":"8F010017EABA1CE3","$t":"201373222555428682"}]
```
#### 获取设备视频列表(单个设备)
```
GET /icvs2/CAS/C_CAS_QueryPUIDRes
参数:
puid 设备的puid,String;
```
```
curl  --cookie " connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" "127.0.0.1:1854/icvs2/CAS/C_CAS_QueryPUIDRes?puid=201115203658744207"
[{"Type":"IV","Idx":"0","Name":"名字","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"IA","Idx":"0","Name":"AudioIn1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"OA","Idx":"0","Name":"AudioTalk1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"PTZ","Idx":"0","Name":"PTZ1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"WIFI","Idx":"0","Name":"WiFi1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"SG","Idx":"0","Name":"Storager1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"ST","Idx":"0","Name":"名字","Description":"","Enable":"1","Usable":"1","Remark":""}]
```
#### 获取设备视频列表(多个设备)
```
POST /icvs2/CAS/C_CAS_QueryPUIDRes
参数:
puid 设备的puid数组,Array;
```
```
curl --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" -X POST -d "puid=201115203658744207&puid=201115203490712207" "127.0.0.1:1854/icvs2/CAS/C_CAS_QueryPUIDRes"
[{"PUID":"201115203658744207","AllowFlag":"1","OnlineFlag":"1","Res":[{"Type":"IV","Idx":"0","Name":"名字","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"IA","Idx":"0","Name":"AudioIn1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"OA","Idx":"0","Name":"AudioTalk1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"PTZ","Idx":"0","Name":"PTZ1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"WIFI","Idx":"0","Name":"WiFi1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"SG","Idx":"0","Name":"Storager1","Description":"","Enable":"1","Usable":"1","Remark":""},{"Type":"ST","Idx":"0","Name":"名字","Description":"","Enable":"1","Usable":"1","Remark":""}]}...]
```
#### 请求音视频token(即StartStream)
```
GET /icvs2/SCHEDULER/C_SCHEDULER_StartStream?puid=8F1112895453B1D0&idx=
参数:
puid  设备的puid;
idx?0  资源索引,默认为0;
stream?0,   流的ID,默认为0;
resType?"IV",   资源类型,默认为"IV"
```
```
curl "http://127.0.0.1:3000/icvs2/SCHEDULER/C_SCHEDULER_StartStream?puid=201115203490712207" --cookie "connect.sid=s%3AxMy3Ezzy9cARjwiVpWGKVytG2cwgWFEA.rF7n8SL%2FKZ8xWIwdcRqCr%2BWh8RuQySQDzFqyKq6WGXs;"
{"IP":"36.7.154.19","Port":"9919","Token":"92085","ExProto":{"Name":"RTSP","URL":""}}
```

#### 查询前端录像
```
GET /icvs2/SG/C_SG_QueryRecordFiles
参数:
puid  设备的puid;
idx?0  资源索引,默认为0;
begin   查询起始时间;
end   查询结束时间
```
```
curl "http://127.0.0.1:3000/icvs2/SG/record_file?puid=201115203490712207&begin=1525409300&end=1525429300" --cookie "connect.sid=s%3AINWlMjsWLhin-cSnlOwmlK4AjEqKfusB.WMJIJot%2Bk6XhifChY%2FC1bx5YyGszxDdmbGgk9bGifUQ;"
[{"Name":"20180504122705_38C6.tav","Path":"/tmpfs/disks/disk0/Record/0000/20180504/","Size":"154874262","Begin":"1525408025","End":"1525409827","Reason":"Schedule"}]
```
#### 查询云录像云抓拍
```
参数:
GET /icvs2/CSS/C_CSS_QueryStorageFiles
puid 设备的puid;
index?0 资源索引,默认为0;
begin 查询开始时间;
end  查询结束时间;
type 获取资源类型,0为录像,1为抓拍
```
```
curl "http://127.0.0.1:3000/icvs2/CSS/C_CSS_QueryStorageFiles?puid=201115203490712207&begin=1531152000&end=1531238399" --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" 
{"Type":"ST","Idx":"0","OptID":"C_CSS_QueryStorageFiles","Error":"0","Param":{"File":{"PUID":"201115203490712207","ResIdx":"0","Name":"20180710155249_0A5E.tav","Path":"C:/StoragePath/RECORD/201115203490712207/00/20180710/","Size":"442508","Begin":"1531209169","End":"1531209175","ID":"013000100000000001","Reason":"Manual"}}}
```
#### 旋转云台
```
参数:
POST /icvs2/PTZ/C_PTZ_Turn
puid 设备的puid;
index?0 资源索引,默认为0;
motion 云台旋转方向,left/right/up/down/,0为停止旋转;
```
```
curl --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" -X POST -d "puid=201115203658744207&idx=0&motion=right" "127.0.0.1:1854/icvs2/PTZ/C_PTZ_Turn"
```
#### 缩放图像
```
参数:
POST /icvs2/PTZ/C_PTZ_ZoomPicture
puid 设备的puid;
index?0 资源索引,默认为0;
motion 调整图像,1为放大图像,2为缩小图像,0为停止缩放;
```
```
curl --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" -X POST -d "puid=201115203658744207&idx=0&motion=1" "127.0.0.1:1854/icvs2/PTZ/C_PTZ_ZoomPicture"
```
#### 调整焦点
```
参数:
POST /icvs2/PTZ/C_PTZ_MakeFocus
puid 设备的puid;
index?0 资源索引,默认为0;
motion 焦点调整,1为推远焦点,2为拉近焦点,0为停止调整;
```
```
curl --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" -X POST -d "puid=201115203658744207&idx=0&motion=1" "127.0.0.1:1854/icvs2/PTZ/C_PTZ_MakeFocus"
```
#### 前往最原始预置位
```
参数:
POST /icvs2/PTZ/C_PTZ_GotoOriginalPresetPos
puid 设备的puid;
index?0 资源索引,默认为0;
```
```
curl --cookie "connect.sid=s%3A123456.eJBZSf%2FTFym9aikGpSlPKClxR9UxkE5c0Ribn6bMvEM; Path=/; HttpOnly" -X POST -d "puid=201115203658744207&idx=0" "127.0.0.1:1854/icvs2/PTZ/C_PTZ_GotoOriginalPresetPos"
```
#### 万能接口
```
POST    /icvs/RawRequest
参数:
dstType     目标类型
dstID?""    目标ID,默认为""
内容:
{
    xml=XML格式的ICVS请求报文
}
响应:
xml格式的ICVS响应报文
```
```
curl -X POST -d "xml=<M Type=\"CusReq\"> <C Type=\"C\" OptID=\"C_CAS_QueryPUIDRes\">  <PUID>a7b73ebc9ca666ee</PUID> </C></M>" "http://127.0.0.1:3000/icvs2/raw_request?dstType=3&dstID=" --cookie "connect.sid=s%3AINWlMjsWLhin-cSnlOwmlK4AjEqKfusB.WMJIJot%2Bk6XhifChY%2FC1bx5YyGszxDdmbGgk9bGifUQ;"
<M Type="CusRsp">
 <C Type="C" OptID="C_CAS_QueryPUIDRes" SPError="0">
  <PUID PUID="a7b73ebc9ca666ee" AllowFlag="1" OnlineFlag="1">
   <Res Type="GPS" Idx="0" Name="GNSS1" Description="" Enable="1" Usable="1" Remark=""></Res>
   <Res Type="IV" Idx="0" Name="Camera1" Description="" Enable="1" Usable="1" Remark=""></Res>
   <Res Type="IA" Idx="0" Name="Audio1" Description="" Enable="1" Usable="1" Remark=""></Res>
   <Res Type="OA" Idx="0" Name="Talk1" Description="" Enable="1" Usable="1" Remark=""></Res>
   <Res Type="ST" Idx="0" Name="V9-T" Description="" Enable="1" Usable="1" Remark=""></Res>
  </PUID>
 </C>
</M>
```

### 接收事件
在调用Login成功后, 通过WebSocket来接收事件.WebSocket建立连接时,系统同时需要验证session,所以也需要带着Cookie信息.
代码如下所示.

javascript示例:
```
const ws = new WebSocket('ws://127.0.0.1:1854', {
    'headers': {    // 这里的cookie是登录时候返回的cookie,需要带着.系统要用该cookie认证.
        'Cookie': cookie
    }
});
ws.on('open', function open() {
    ws.send('something');
});

ws.on('message', function incoming(data) {  // 事件通过该接口返回.
    console.log(data);
});
ws.on('error', (e) => {
    console.log(e.message);
})
ws.on('close',(e)=>{
    console.log("ws closed :" + e);        
})
ws.on('ping',()=>{
    console.log("ping from server");
})
```

### TRY IT
```
https://icvs.icarebb.com
```

### 应用
可实现WEBAPP MCU,小程序MCU等功能.还有各种SDK的封装.

### 接口添加规范
为统一标准,定义如下的接口规范,添加接口时需要遵循该规范.

#### 接口名与路径

- 接口名称为ICVS协议中的OptID字段;比如`C_CSS_QueryStorageFiles`
- 接口路径为/icvs2/XXX/YYY,其中XXX为OptID中的第二部分(即icvs协议里的网元类型),YYY为接口名称.比如:`icvs2/CSS/C_CSS_QueryStorageFiles`

#### 接口参数

- 参数中有用到puid的,使用puid字段;
- 参数中有用到resIdx的,使用idx字段,如果没有该字段,那默认值为0;
- 参数中有用到streamId的,使用stream字段,如果没有该字段,默认为0;

例:
```
/icvs2/css/C_CSS_QueryStorageFiles?puid=201115203490712207&begin=1531238400&end=1531324799

// 表示puid为201115203490712207;resIdx为0.
```


#### 接口方法

- 查询时使用GET.比如查询云录像:`GET /icvs2/CSS/C_CSS_QueryStorageFiles`,查询PUID列表:`GET /icvs2/CAS/C_CAS_QueryPUIDSets`
- 查询时,如果参数包含数组,使用POST 比如查询某些设备下面的资源`POST /icvs2/CAS/C_CAS_QueryPUIDRes`
- 如果要实现某种动作,那使用POST.比如转动云台`POST /icvs2/PTZ/C_PTZ_Turn`