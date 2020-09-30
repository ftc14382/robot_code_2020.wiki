## Install Python 3.8.6


1. Go to: https://www.python.org/downloads/windows
2. Click on "Download Python 3.8.6"
3. Click on "save"
4. Run the downloaded executable.
5. Select "Add Python 3.8 to PATH"
6. Click on "Install Now"

## Verify that python works:

1. Open powershell
2. type: ``python``

You should see a prompt: ``>>>``

This is different than the windows prompt. You are typing directly to the Python interpreter.

It will take your input as commands and maybe even do things if you tell it exactly what to do.

## Try some basic python commands

```
a = 5
print(a)
b = 4
print(a + b)
quit()
```

## Install some additional Python packages

```
python -m pip install --upgrade pip
pip install numpy
pip install scipy
pip install matplotlib
pip install scikit-learn
pip install scikit-image
pip install opencv-python
```

## Download the test image

The test image can be found here:

- https://github.com/ftc14382/robot_code_2020/wiki/skystone.png

Download it and make sure that you save it to the directory where you run python.


## Further reading

1. https://docs.opencv.org/master/d9/df8/tutorial_root.html

