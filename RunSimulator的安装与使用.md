# 安卓上RunSimulator的安装与使用
## 步骤一：安装RunSimulator
&emsp;&emsp;下载本项目Release中的Zip文件，并在手机中解压，安装其中的**cf.ayajilin.runsimulator.apk**文件。  
&emsp;&emsp;记得授予RunSimulator以**读\写文件**的权限  
&emsp;&emsp;重启手机，依次点击"Xposed Installer-菜单-模块"，勾选RunSimulator，再点击RunSimulator项，进入配置的主界面。

## 步骤二：配置RunSimulator
&emsp;&emsp;在插件的主界面中，首先选择Acc文件<sup>[1]</sup>。可选择Zip文件中的RunData/RunData1.json文件。  
  
&emsp;&emsp;最后，将**启用状态**一栏调至开启，即配置成功。  
## 步骤三：运行阿甘
&emsp;&emsp;配置完成后，运行”**阿甘跑步**“软件，并开始跑步。  
&emsp;&emsp;效果如图：  

## 步骤四：常见问题
>Q：软件运行报错，怎么回事？  
>A：先确认已授予软件读写权限，再考虑其他问题。

>Q：安卓模拟器下，阿甘跑出来的GPS图不能正常显示，怎么办？  
>A：此问题通常是由于模拟器中自带的”**虚拟定位**“功能与软件冲突，可以关闭此功能，
或将定位改到T大附近
  
>Q：待补充。



***
\[1]Acc文件: 指存有加速度曲线的json格式文件，可通过主界面中的“_设置-Acc录制_”进行录制。