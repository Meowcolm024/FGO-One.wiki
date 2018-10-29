1. Check whether ADB is installed
```
adb devices
```
2. If not, install ADB
```
brew cask install android-platform-tools
```
3. Install tesseract
```
brew install tesseract
```
4. Install necessary libraries via pip
```
pip install opencv-python
pip install numpy
pip install pytesseract
pip install pillow
```
5. Download the script from *Releases*
6. Modify the *config.py* file, and here is an example
```python
screenshot_path = "sh.png"
checkpoint = "checkpoint3"
script_mode = "default_mode"
recovery_times = 0
run_time = 1
```
7. Connect your Android phone(a 1080p resolution is required) to your computer and run the script
8. Have fun XD