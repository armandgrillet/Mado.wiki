### Install Mado as a developer
1. Download Mado as a ZIP file [here](https://github.com/ArmandGrillet/Mado/archive/master.zip).
2. Unzip the file.
3. Launch Google Chrome and open [chrome://extensions/](chrome://extensions/), check the "Developer Mode" option, you should see 3 new buttons.
4. Click on "Load unpacked extension..." and select the folder `path/to/Mado-master/src`.
5. Mado is now on your computer.
![Mado is now installed.](http://i.imgur.com/QPzBHbS.png)

### Debug Mado

Mado is composed of two main pages: the background page and `mado.html`. First thing to check, `mado.html`:

1. Reproduce the bug.
2. Right click in the window where the bug is and click on "Inspect the element".
3. A new window (Developer Tools) is now opened, click on the "Console" tab and copy-paste the error(s) somewhere.
![TLDR;](http://i.imgur.com/Ni1SPA8.png)

Last but not least, the background page:

1. Right click in the window where the bug is and click on "Inspect the background page".
2. A new window (Developer Tools) is now opened, click on the "Console" tab and copy-paste the error(s) somewhere.

Now that you checked all the errors, [post an issue](https://github.com/ArmandGrillet/Mado/issues/new) with the problem and the error(s) you copy-pasted from the console. Thank you!


