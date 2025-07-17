# ROS & Gazebo & PX4 环境配置

## 系统环境：`20.04`
下载地址：https://iso.mirrors.ustc.edu.cn/ubuntu-releases/focal/ubuntu-20.04.5-desktop-amd64.iso

## 1. 更新软件源
这里采用fishros的一键脚本。
```bash
wget http://fishros.com/install -O fishros && chmod +x fishros && ./fishros 
```

- 选择 [5]:一键配置:系统源(更换系统源,支持全版本Ubuntu系统)
- 选择 [1]:仅更新系统软件源
- 选择 [1]:添加ROS/ROS2源

***注意：不建议用其一键安装ROS的功能***


## 2. 安装 ROS & Gazebo

### 2.1 安装 ROS 包

```bash
sudo apt install ros-noetic-desktop-full -y && \
sudo apt install ros-noetic-mavros ros-noetic-mavros-extras ros-noetic-mavros-msgs -y && \
sudo /opt/ros/noetic/lib/mavros/install_geographiclib_datasets.sh

```

### 2.2 将 ROS 加入环境

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
```



## 3. 安装 PX4 环境
***【注意】请确认每一步都正确执行完毕，再进行下一步！！！***

### 3.0 安装实用工具

```bash
sudo apt install vim git -y && \
git config --global http.sslVerify false && \
git config --global https.sslVerify false
```
**【注意】git可能会比较慢，建议使用加速器: [Git & Github Acceleration](https://github.com/Lovely-XPP/PX4_cmd/wiki/Git-&-Github-Acceleration)。**

### 3.1 克隆代码

```bash
cd ~ && \
git clone https://github.com/PX4/PX4-Autopilot.git
```

### 3.2 更改分支 & 完善子模块

```bash
cd PX4-Autopilot && \
git checkout v1.12.3 && \
git submodule update --init --recursive
```

**【注意】更新子模块的时候请不要中断，中断后会导致部分模块缺失导致无法克隆成功，后续编译会失败，请耐心等待！**

***【温馨提示】如果中断或者失败，请执行以下命令后重新执行上述命令。***
```bash
git submodule sync --recursive
```


### 3.3 配置依赖

```bash
bash ~/PX4-Autopilot/Tools/setup/ubuntu.sh --no-nuttx # 注意运行后会提示输入密码
```

### 3.4 编译 PX4 仿真模块

```bash
cd ~/PX4-Autopilot && DONT_RUN=1 make px4_sitl_default gazebo
```

### 3.5 添加路径

```bash
gedit ~/.bashrc
```
在弹出的窗口中，在**文件的末尾**中加入以下代码。
```bash
# PX4 Environment
source ~/PX4-Autopilot/Tools/setup_gazebo.bash ~/PX4-Autopilot ~/PX4-Autopilot/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/PX4-Autopilot
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/PX4-Autopilot/Tools/sitl_gazebo
```
![图片](https://user-images.githubusercontent.com/66028151/227314518-2b391525-8d23-4e62-8ad3-65f421f40a50.png)

保存后关闭窗口。

**后续添加路径也烦请确保`export ROS_PACKAGE_PATH`在文件的末尾！不然后果自负！**

### 3.6 测试

```bash
roslaunch px4 posix_sitl.launch
```



## 4. PX4 仿真工具

***注：这里也介绍了如何创建 ROS 包。（建立包文件夹 -> 初始化 -> 编译 -> 添加路径）***

### 4.0 安装依赖
```bash
sudo apt install ros-noetic-mavros ros-noetic-mavros-extras ros-noetic-mavros-msgs -y && \
sudo /opt/ros/noetic/lib/mavros/install_geographiclib_datasets.sh
```

### 4.1 建立包文件夹 & 初始化

```bash
mkdir -p ~/px4_cmd/src && cd ~/px4_cmd/src && \
catkin_init_workspace
```

### 4.2 克隆仓库

```bash
cd ~/px4_cmd/src && \
git clone https://github.com/Lovely-XPP/PX4_cmd.git && \
git clone https://github.com/Lovely-XPP/realsense_ros_gazebo
```

### 4.3 编译

```bash
cd ~/px4_cmd && \
catkin_make
```

### 4.4 添加路径
```bash
gedit ~/.bashrc
```
在弹出的窗口中，在 ***刚刚添加的代码前面（`# PX4 Environment`）*** 中加入以下代码。
```bash
# ROS Package
source ~/px4_cmd/devel/setup.bash
```
![图片](https://user-images.githubusercontent.com/66028151/227314704-d13dd5f1-9579-42f1-828f-dd2bdfe4e61c.png)

保存后关闭窗口。

**【注意】以后的ROS包都需要放在（`# PX4 Environment`）前面，否则PX4的环境会失效！**


### 4.5 测试：运行 px4 仿真 && 自主设置命令

```bash
bash $(rospack find px4_cmd)/shell/sim.sh 
```
仿真详细使用说明请见 [Simulation Usage](https://github.com/Lovely-XPP/PX4_cmd/wiki/Simulation-Usage).
