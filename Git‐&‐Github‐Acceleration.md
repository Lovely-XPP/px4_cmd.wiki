## 下载工具：Watt Toolkit
1. 官网地址：https://steampp.net
2. 进入官网后，选择下载Linux版，弹出开源协议，选择接受并下载。
3. 然后选择蓝奏云网盘的下载方式（推荐）
4. 根据提示输入密码进入网盘后，请选择`Steam++_Linux_x64_..._deb`。

**【注意】（1）后缀名为.deb（2）Linux后面必须是x64。**

5. 将下载好的文件复制到主目录（`~`）,并重新命名为`Steam++.deb`
6. 在主目录打开终端，输入以下命令即可
```bash
sudo apt install dpkg
sudo dpkg -i Steam++.deb
```

## 准备工作
#### 解锁`host`文件权限
```bash
sudo chmod a+w /etc/hosts
sudo chmod a+r /etc/hosts
```

## 软件使用
### 打开软件
在任务栏（左边边栏的最下面，9个点的图标）里面划到最底部找到 `Watt Toolkit` 的程序（蓝色小齿轮的图标），建议右键选择添加到收藏，这样就能在桌面左边的边栏中显示。

<img width="97" alt="截屏2023-03-23 22 22 16" src="https://user-images.githubusercontent.com/66028151/227233506-763b95b6-ac09-40f1-89dd-aa7a34184f92.png">

### 安装证书
在`网络加速`中，单击界面右上角的`···`,再点击`安装证书`即可（如果有提示操作，则按提示操作即可）。
<img width="1266" alt="image" src="https://user-images.githubusercontent.com/66028151/227415899-37fda5c0-759f-4dc2-8576-f6755fa0f156.png">


### 导入证书：火狐浏览器
 - 先启动加速
 - 打开 `设置 - 隐私与安全 - 安全 - 证书 - 查看证书`
 - 选择 `证书颁发机构( Authorities ) `
 - 在 Watt Toolkit 的设置 - 通用设置 - 存储空间 - 打开 AppData 目录中的`SteamTools.Certificate.pem`文件 ( 火狐支持 cer 或者 pem 格式导入 )
 - 勾选`信任由此证书颁发机构来标识网站`


### 设置软件语言（如果遇到英文界面无法显示的情况请按照这个步骤）
点击软件左下角的设置图标，然后将`language`项设置为`Chinese (Simplified)`即可。

<img width="1136" alt="image" src="https://user-images.githubusercontent.com/66028151/227415260-6543aefc-b607-43e3-b7fe-d3a82cc3289d.png">


### 开始加速
在左侧列表中选择`网络加速`，在加速列表中，将`Github`勾上，然后选择`一键加速`即可。

<img width="1381" alt="image" src="https://user-images.githubusercontent.com/66028151/227415517-02875c23-4efa-4b70-8b67-db06977ec50e.png">


### 关闭窗口后对软件操作
关闭窗口后，软件会缩小，但不会关闭，可以在菜单栏（桌面最上方的边栏）上找到图标，单机选择网络加速即可重新打开软件或者单机选择退出。

<img width="114" alt="截屏2023-03-23 22 21 11" src="https://user-images.githubusercontent.com/66028151/227233091-c981628c-43eb-49b0-8194-34647e97a4ed.png">

### 请勿重复打开软件
打开软件需要一定的时间，请勿重复点击图标，否则会打开多个同样的软件。如果打开的软件多于1个，请在菜单栏（桌面最上方的边栏）上找到图标，关闭程序，直到仅剩下1个软件。

## 常见错误
### 403 端口被占用
这个是由于软件没有被彻底关闭导致的，只需要重启Ubuntu系统（或者注销再登录），再打开软件使用即可。