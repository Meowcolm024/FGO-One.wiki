## Getting start
This is how the file looks like at first look, details will be further explained.
```python
# initialize screenshot path (default: "sh.png", for testing e.g. "assets/test/t1.jpeg")
screenshot_path = "sh.png"

# initialize checkpoint template file, located in "./assets/scene/" (default: "checkpoint")
checkpoint = "checkpoint3"

# initialize battle mode ("default_mode", "quick_mode" or "arts_mode")
script_mode = "arts_mode"

# initialize how many "Golden Apples" would be used (default: 0)
recovery_times = 0

# initialize how many times will be played ("inf" for infinity)
run_time = 1
```

## Screenshot path
The argument basically looks like this:
```python
screenshot_path = "sh.png"
```
Only modify it when you are testing existed screenshots. If you are only using the script to play the game, just leave it like that.

## Checkpoint
The argument basically looks like this:
```python
checkpoint = "checkpoint3"
```
This is the file name of the template image of the checkpoint you selected (located in "./assets/scene/"), extension name should be ".png" (for details, checkout [Setting Templates](https://github.com/Meowcolm024/FGO-One/wiki/Setting-Templates) page.)

## Script Mode
The argument basically looks like this:
```python
script_mode = "arts_mode"
```
There are three modes available: "default_mode", "quick_mode" and "arts_mode".  
1. Default Mode: calculate the permutation which has the highest attack
2. Quick Mode: select three "Quick" cards if available 
3. Arts Mode: select three "Arts" cards if available 