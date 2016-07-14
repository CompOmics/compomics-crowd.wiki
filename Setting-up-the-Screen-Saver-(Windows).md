## Setting up the Screen Saver in Windows

# Downloading the Screen Saver

Download the latest release (.scr format) of the Screen Saver [here](https://github.com/compomics/compomics-crowd/releases). Copy it into the C:\Windows\System32 folder. You need administrator rights for this action.

*Note* C:\Windows\System32 is the default installation path and might differ from your local setup

----

# Screen Saver Settings

Press the Windows key (![Windows Key](http://i.stack.imgur.com/B8Zit.png)) and type Screen Saver. The following dialog will open. Select the installed Screen Saver.

![Setting Screen Saver](https://cloud.githubusercontent.com/assets/13090873/16838690/d49b1a74-49ca-11e6-8aa2-a96b5abf6d9e.png)

Click Settings and set the values to the ActiveMQ server instance. To set up such server using the Amazon Cloud, please refer to [this tutorial](https://github.com/compomics/compomics-crowd/wiki/Setting-up-ActiveMQ-in-AWS).

![Screen Saver Settings](https://cloud.githubusercontent.com/assets/13090873/16838710/ee3e9820-49ca-11e6-87fa-422f67dd36dc.png)

*Note* In order for this screen saver to work, it needs a working copy of DeNovoGUI and the path to the '.jar' file needs to be set in the properties as well. You can download DeNovoGUI for Windows [here](http://genesis.ugent.be/maven2/com/compomics/denovogui/DeNovoGUI/1.12.1/DeNovoGUI-1.12.1-windows.zip). Alternatively, the screen saver will attempt to download a version if none is present, but interrupting this process may lead to issues later on.

----

As the screensaver starts, it will now process spectra in the background whenever the server can provide them. Results will be sent back to the ActiveMQ server and be temporarely stored on a queue.