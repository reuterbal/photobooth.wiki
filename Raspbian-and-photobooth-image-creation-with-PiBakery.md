In order to facilitate and automate the installation on memory card, it is possible to use the PiBakery software.

PiBakery is a a blocks based drag and drop tool that allows you to customise and edit your Raspberry Pi without powering the Pi on. Simply insert your SD card into your computer, choose which features you want on your Pi, and hit Write. PiBakery will write the latest version of Raspbian to your SD card, with your customisations added too.

![](https://camo.githubusercontent.com/e1fb622c4081f8b3c075c4f6a97392e0d183996a/687474703a2f2f706962616b6572792e6f72672f696d672f626c6f636b732d6f6e2d776f726b73706163652e706e672332)

It will be used in particular to:
1. Download the latest Raspbian image
1. Create, in a graphic way, a "recipe" to run at the 1st launch of the Raspberry (installation and configuration of the OS + photo booth)
1. Prepare the 'recipe' to be played at each start (automatic launch of Photobooth)
1. Write the prepared image in SD/MicroSD card, ready-to-use


Below is an animation showing how to import the'recipe' to run, and write the personalized Raspbian image on the memory card:
![](https://github.com/reuterbal/photobooth/blob/master/supplementals/pibakery/PiBakery-CreateImage.gif)

Please refer to those pages to:
* Get more information about the software: https://www.pibakery.org/download.html
* Download the latest version of PiBakery: https://www.pibakery.org/index.html
* Contribute: https://github.com/davidferguson/pibakery

Here the recipe you can find for now:
* [raspbian+photobooth+raspap](https://github.com/reuterbal/photobooth/blob/master/supplementals/pibakery/raspbian%2Bphotobooth%2Braspap.xml)

For security purpose, it is strongly recommended to modify the block "Set user password to" in order to change the default password.