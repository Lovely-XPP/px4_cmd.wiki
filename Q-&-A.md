## 无法找到PX4包（环境）
### 问题描述
![图片](https://user-images.githubusercontent.com/66028151/227317997-18a50cd4-264a-4484-90e9-aa6b08161802.png)
使用命令
```bash
rospack find px4
```
也显示无法找到px4包。

### 问题解答
由于加载顺序导致的错误，请检查`PX4`的环境是否放在`~/.bashrc`文件的末尾！

使用以下命令对文件进行检查
```bash
gedit ~/.bashrc
```

正确示范：
![图片](https://user-images.githubusercontent.com/66028151/227314704-d13dd5f1-9579-42f1-828f-dd2bdfe4e61c.png)

**后续添加路径也烦请确保`export ROS_PACKAGE_PATH`在文件的末尾！要不然不怕麻烦就再来一次吧！**

## 无法启动Gazebo
### 问题描述
启动仿真后，PX4能正常运行，但是提示Gazebo错误

### 解决方法
前几次的 gazebo 没有完全关闭
```bash
killall gzserver
killall gzclient
```

## 编译 PX4 失败
### 问题描述
在编译 PX4 的时候提示 `make [Error] XXXX`，一般来说都是缺文件，说明`git submodule`意外终止或手动终止。
### 解决方法
如果中断或者失败，请先在仓库路径下执行以下命令:
```bash
git submodule sync --recursive
```
然后从安装指导手册第三节：安装PX4环境中的 3.2 小节继续。