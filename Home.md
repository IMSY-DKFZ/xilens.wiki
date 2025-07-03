# `XiLens` /ksɪlɛns/

Welcome to the `XiLens` /ksɪlɛns/ wiki!

This wiki is dedicated specifically to documenting how the graphical user interface (GUI) of `XiLens` can be used. If you are looking for the general documentation of this application, you should look in our [official documentation](https://xilens.readthedocs.io/).

## Landing view
When you first launch the application, you will be presented with the following application. The application is sorted into different tabs, where each tab contains grouped components that have been categorized depending on their intended use. 

<p align="center">

![image](https://github.com/user-attachments/assets/e405db23-c68f-41de-809e-e0578c912f78 "Application landing page.")

</p>

## Menu bar
From the menu bar, you can access general information and tools of the application. The following components are included in the menu bar. 
1. **Help**: From this menu, you can access a link to the documentation, information on how to cite the application and the "about" section that contains general information about the application that can be useful when debugging issues. 

## Main GUI tabs
The application is structured into the tabs displayed in the left side of the application. You can access each of these tabs by clicking on the vignettes displayed along the left borded of the application. At the moment, the following tabs are available.

![image](https://github.com/user-attachments/assets/978eb8d0-e6f1-4679-9ecc-d27eee72a66a)

The `RECORD` tab contains all the controls and viewers related to recording new images or videos, while the `VIEWER` tab contains controls designed to visualize already recorded data. 

## `RECORD` tab
This tab contains all components needed to start and stop video recordings, adjust data acquisition parameters like integration time, log messages to a file, or adjust the view of the images that are gathered from each camera. 

### Selecting a camera
Initially, many components are disabled because there no camera has been selected. You can select the camera you want to use by clicking the dropdown menu on the top left of the GUI.

![image](https://github.com/user-attachments/assets/5aa66e2e-8618-4f94-a5eb-a27c48019b6f "Camera selection components")

Once the camera is selected and the connection to it has been established, the corresponding UI components will be enabled.
If you connect a camera to your computer after the application has been started, it will not be displayed in the dropdown menu. To scan all cameras connected to the computer, you can press the reload button, this might take a couple of seconds to finish. 

### File saving paths

![image](https://github.com/user-attachments/assets/8e4a954e-e16d-4a04-ad33-a68ac9c6b05f)

### Exposure time and skip frames

![image](https://github.com/user-attachments/assets/14c1e6c7-6d46-4524-b35f-6cc5eed5b01c)

### Logging messages

![image](https://github.com/user-attachments/assets/7dcdaf1d-157e-4435-83ca-bce14b9e7c4e)

## `VIEWER` tab
This tab contains all the components needed to visualize either previously recorded files, or files that are currently being recorded.

<p align="center">

![image](https://github.com/user-attachments/assets/730b5a8e-958b-49a9-a714-e84d70e1c094 "Image viewer tab")

</p>

To display a previously recorded file, or one that is currently being recorded, you should press the `SELECT FILE` button. A file dialog will be displayed from which you can select a file to display. Alternatively, you can write the path to a file in the `line edit` field and press the `RETURN` key in your keyboard. While you write the file path, the color of the line edit will change to indicate that the changes have not taken effect. The color will reset to it's default once you press `RETURN`. If the file path does not exist or cannot be read, the color of the line edit component will remain in the `invalid state` (usually a lila color). 
If the file is successfully opened, the slider is activated. You can drag the handle of this slider to scroll through the recorded images. 

The file is only opened once at the beginning, which means that if changes to the file occur while you are viewing it, such changes are not reflected immediately. To load the changes to the file, for example if you are currently saving data to the same file, you can either press the reload button (button with reload arrow), or press click on the line edit component and then press `RETURN`. 
Once the file is reopened successfully, the slider will be updated to reflect the correct number of images in the file. 

## Status bar

![image](https://github.com/user-attachments/assets/47258b35-9030-4d3b-8c82-247abcc7b970)
