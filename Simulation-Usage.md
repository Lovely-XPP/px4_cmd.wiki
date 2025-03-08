## 使用前请更新仓库到最新版本并重新编译
### 更新仓库
```bash
cd ~/px4_cmd/src/PX4_cmd  # 进入仓库目录
git pull                  # 更新仓库
```
### 重新编译
```bash
cd ~/px4_cmd        # 进入包目录
rm -rf build devel  # 删除原来编译的包
catkin_make         # 重新编译
source ~/.bashrc    # 重载环境变量
```


## 不使用相机的仿真
### 运行代码
```bash
bash $(rospack find px4_cmd)/shell/sim.sh      # 旋翼机
bash $(rospack find px4_cmd)/shell/sim_fix.sh  # 固定翼
```
**【注】自动弹出3个运行`ros`节点的命令行窗口，请不要关闭任何一个。**

### 手动操控无人机飞行
#### set_mode
```c++
"Refresh Status"  //刷新状态
"MANUAL"          //手动
"OFFBOARD"        //外部控制
"STABILIZED"      //自稳
"POSCTL"          //位置控制
"ALTCTL"          //高度控制
"AUTO.LAND"       //自动降落
"AUTO.RTL"        //自动返航
"Arm"             //解除锁定
"DisArm"          //锁定
```

**在第二个窗口（`set_mode`窗口）输入 2 并按回车（即选择外部控制以单独设置航点）。** 其他模式可以自己尝试。

<div style="align: center">
<img src="https://user-images.githubusercontent.com/66028151/226898475-e0cd7fd0-deb4-4a44-b08e-35b11d19b202.png">
</div>

#### set_cmd
**在第三个窗口（`set_cmd`窗口）中发给无人机命令，先起飞（会提示设置高度），后续操作可以自行选择和尝试。**

**【注】设置起飞指令后，先在在第二个窗口（`set_mode`窗口）输入 8 并按回车（即解锁，让电机转动），随后可以看到无人机会自行起飞到指定高度。**

<div style="align: center">
<img src="https://user-images.githubusercontent.com/66028151/226900312-88c6b967-c061-4e52-8ef4-f6ed370eca9e.png">
</div>



## 使用相机的仿真
### 运行代码
```bash
bash $(rospack find px4_cmd)/shell/sim_cam.sh      # 旋翼机
bash $(rospack find px4_cmd)/shell/sim_fix_cam.sh  # 固定翼
```

### 仿真实际情况
1. 自动弹出3个运行`ros`节点的命令行窗口。
2. 出现`Gazebo`的界面，也会自动弹出`Camera Image`的图像窗口。

### 手动操控无人机飞行
同上节。

### 相机窗口操作说明
1. 相机窗口同时也会写入本地文件，视频文件储存在用户主目录下，即`~/Fly_年_月_日_时_分_秒.avi`
2. 可以手动关闭相机窗口：**首先单击图像窗口，再按下`ESC`键**。

## 使用外部位置命令
建议先起飞到5m后再设置。

仓库已经预先写好一个例子（以原点为圆心半径为5m的轨迹，定高5m），在运行仿真的基础上，再添加一个终端窗口，输入
```bash
rosrun px4_cmd ext_cmd
```
然后再`set_command`窗口选择`External Command`即可。