## IMWEB接口封装文档
 这版Web聊天接口的封装是基于环信和自己的聊天服务器，目前为止完成了以下接口的封装。接口的使用方法参照views/login.vue.<br />
![im需求列表](/uploads/9fa8afe14654f80f99c5052df9a435e2/im需求列表.png)
<br />
### 接口发布方式：采用npm打包发布

*  包名imweb_sdk,目前发布的最新版本为1.1.2。<br />
*  lib/modules下是sdk相关的主要js文件,package.json中是包的信息（含版本控制）.修改后重新打包发布的话需要修改packag.json中的version，然后cd到imweb_sdk下执行npm publish。
<br />

### 接口集成方式

* 将 /WebIM/dist/strophe-1.2.8.js、/WebIM/dist/strophe-1.2.8-g.js、/WebIM/dist/websdk-1.4.13.js、
/WebIM/config/WebIM.js、/WebIM/config/WebIMConfig.js拷贝到项目静态文件夹static下。
* 项目index.html中引入以下文件 <br />

```
<script type='text/javascript' src='static/WebIM/config/WebIMConfig.js'></script>
<script type='text/javascript' src='static/WebIM/dist/strophe-1.2.8.js'></script>
<script type='text/javascript' src='static/WebIM/dist/strophe-1.2.8-g.js'></script>
<script type='text/javascript' src='static/WebIM/dist/strophe-1.2.8.min.js'></script>
<script type='text/javascript' src='static/WebIM/dist/websdk-1.4.13.js'></script>
```
*  如果需要获取位置信息，index.html中加 <br />

```
<script type="text/javascript" src="http://api.map.baidu.com/api?v=2.0&ak=s8uXDby3bbuzsilrdR4SVgQ1S6pXyiI0"></script>
```
### 接口调用方式
```
import imweb_sdk from 'imweb_sdk'
const Session = imweb_sdk.Session.default
const network = imweb_sdk.network.default
const config = imweb_sdk.config
```
### notice
1.  登录流程：登录是凭手机号密码获取中台token，使用此token获取到聊天服务器的chat_id和环信的账号密码（account_id、 easemob_pwd），登录环信。 在登录前应该调用`Session.loginDetect()`来监听登录状态。
1.  打开/关闭桌面消息提醒。 如果需要启用此功能，需要安装插件push.js (npm install push.js --save).然后调用接口`Session.openNotify() /closeNotify()`。在第一次弹出消息时设置浏览器允许页面显示通知。
1.  消息的接收需要先打开消息接收的监听`Session.getMsg()`。使用者可以对不同的消息类型进行不同的处理。
1.  发送文本消息是把消息先上传到服务器，成功后再走环信发送消息。 这两部分已经封装到了`Session.savaAndSendMessage (param1, param2, callback)`中，使用时要注意两个参数体的设置，param1是环信消息体，param2是聊天服务器添加消息的参数体。
1.  发送位置消息需要借助百度地图api来获取当前位置，引入方式在集成部分提过。
1.  发送文件/图片/音频/视频时，流程是：上传附件到环信服务器，上传成功后返回附件消息，包含附件的在环信的url、secret等。再将这些连同其它参数一起作为参数体发送到聊天服务器，添加一条消息。具体的操作参见demo。
1.  透传消息不存储在聊天服务器上，仅作为消息或指令提示发送到特定对象。
1.  向群组发送消息时，环信的消息体设置
`roomType: false, chatType:'chatRoom'   msg.setGroup('groupchat')`
聊天服务器设置`chatType:'chat_group'`
1.  封装的以下接口会自动向相关对象发送一条提示消息，消息内容由使用者设置：发送各类型消息，添加好友，同意/拒绝好友添加请求，添加群成员，删除群成员，转让群主，添加/移除群管理员，解散群组，开启/解除禁言。