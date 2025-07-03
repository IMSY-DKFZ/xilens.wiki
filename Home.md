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

## `VIEWER` tab
This tab contains all the components needed to visualize either previously recorded files, or files that are currently being recorded.

<p align="center">

![image](https://github.com/user-attachments/assets/730b5a8e-958b-49a9-a714-e84d70e1c094 "Image viewer tab")

</p>

To display a previously recorded file, or one that is currently being recorded, you should press the `SELECT FILE` button. A file dialog will be displayed from which you can select a file to display. Alternatively, you can write the path to a file in the `line edit` field and press the `RETURN` key in your keyboard. While you write the file path, the color of the line edit will change to indicate that the changes have not taken effect. The color will reset to it's default once you press `RETURN`. If the file path does not exist or cannot be read, the color of the line edit component will remain in the `invalid state` (usually a lila color). 
If the file is successfully opened, the slider is activated. You can drag the handle of this slider to scroll through the recorded images. 

The file is only opened once at the beginning, which means that if changes to the file occur while you are viewing it, such changes are not reflected immediately. To load the changes to the file, for example if you are currently saving data to the same file, you can either press the reload button (button with reload arrow), or press click on the line edit component and then press `RETURN`. 
Once the file is reopened successfully, the slider will be updated to reflect the correct number of images in the file. 