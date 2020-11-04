
# 安装转包工具
1. Mac 安装Charles 以及使用: 

https://blog.csdn.net/weixin_42428631/article/details/80642436

https://www.cnblogs.com/mawenqiangios/p/8270238.html

2. https 抓包：Mac上通过Charles安装完证书后，还不能正常使用，默认是不被信任的，需要进入“钥匙串访问”，双击charles证书，在信任一栏中选择“始终信任”之后才能正常使用

# Android电视盒子设置WIFI代理.
**确保盒子跟Mac在同一个网络中**
1. adb shell am start -n com.android.settings/com.android.settings.Settings. 打开设置界面
2. 进入Wifi页面，遥控器长按当前连接的wifi，选择“修改网络”-> "高级选项" , "代理"选择“手动”，服务器地址配置为Mac的IP地址，端口设置为8888（charles默认为8888，可以修改），保存后，charles会有弹出框，点选allow