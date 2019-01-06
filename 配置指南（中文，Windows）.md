1. 检查ADB是否已安装
```
adb devices
```
2. 如果没有安装adb，通过[Chocolately](https://chocolatey.org)安装adb
```
choco install adb
```
**然后需要将adb添加到环境变量中**  
3. 安装tesseract（从网上找或者直接用choco）  
4. 安装必要的Python的libraries
```
pip install opencv-python
pip install numpy
pip install pytesseract
pip install pillow
```
5. 从“Release”中下载脚本
6. 按照自己的需要配置*config.py*文件，举个栗子：
```python
screenshot_path = "sh.png"
checkpoint = "checkpoint3"
script_mode = "default_mode"
recovery_times = 0
run_time = 1
```
7. 将手机连接到电脑，注意要开启USB调试，而且需要分辨率是1080p的Android手机（1920x1080,2160x1080什么的都可以），然后就可以运行脚本了
8. 就这样OWO