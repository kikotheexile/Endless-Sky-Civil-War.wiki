This is an incomplete guide on how to build Endless Sky: Stories. 

A commonality among all builds is obtaining a copy of the game. You can get a it by either using ["git clone,"](https://help.github.com/en/articles/cloning-a-repository) or using the repo's download button to obtain a [.ZIP archive](https://github.com/kikotheexile/Endless-Sky-Civil-War/archive/master.zip). The game's root directory, where your unzipped/`git clone`d files reside, will be your starting point for compiling the game.

How you build Endless Sky will then depend on your operating system:

# Windows

# Mac

# Linux
There are two supported ways on Linux to build ESS, those two are **scons** and make. Both of them are easy to use.

Regardless of the two, there are steps you will need to take regardless.

## Guides for each distro:
### Ubuntu
### Fedora

### Manjaro/Arch:
I am doing this in a fresh Manjaro install, however it can be followed on any arch based system/system that uses pacman.

The first step is to download the game itself. You can find it from the [main repository](https://github.com/kikotheexile/Endless-Sky-Civil-War). To start you should see a green button. Click it. Once you have done that click download zip and follow the normal thing you would do when downloading a file.

![](https://github.com/RestingImmortal/site-stuffs/blob/master/esswiki/Build-Instructions/downloadzip.png)

Once that has been downloaded, go to your downloads folder.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/downloadsscreen.png)

If you double click on the zip you just downloaded, an archive manager should come up with the contents of it.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/archivemanager.png)

Click on that folder once, then click and drag it to your desktop. Alternatively, you can click and drag it to any other folder you desire to have it in. If you choose to put it on your desktop, you will see the folder there. 

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/esondesktop.png)

Now you will be getting to adding in the libraries necessary for getting ES to actually work. There are a handful of them, but luckily they are rather easy to install. In addition to that, most of them even come preinstalled. These necessary things are: 

gcc \
glew \
hicolor-icon-theme \
libjpeg-turbo \
libmad \
libpng \
make (needed for the make route) \
openal \
pkgconf \
sdl2 \
scons (needed for the scons route) 

To install all of them, the first step is to open up your terminal.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/emptyterminal.png)

From there, you can copy and paste in this command, which will install all the packages you need that you don't have installed. \
`sudo pacman -S gcc glew hicolor-icon-theme libjpeg-turbo libmad libpng make openal pkgconf sdl2 scons`

Once you have pasted it in and gave your password, confirm the install by pressing y and then enter.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/confirminstall.png)

Now you will move onward to actually compiling. To start, open the folder you unzipped.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/openedunzipped.png)

Next, right-click the backdrop of the folder. From there, click on the Terminal button. This will open a terminal that is already working in that folder.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/rightclickmenu.png)

Now you will make the decision on what you want to use to build it. Whatever you use is up to you, and both will result in you having successfully compiled the game. To start, I will use **scons**.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/sconstyped.png)

To build the program, type in `scons` and hit enter. Compiling ES on Linux is incredibly simple, and only really needs this to be done.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/compiledreadytolaunchscons.png)

Now that it is compiled, you should see something like above. To launch the game, type in `./endless-sky` and it will start up. The longest step in this whole process is just waiting as the computer works to get the program built. Luckily there is a way to make it do this somewhat faster, and that is to use the -j flag. To use it, type in `scons -j$(nproc)` at the start of compiling instead of just scons. The `$(nproc)` causes the build process to use as many cores/threads as it can. As my CPU only has two cores/threads, this will result in me using both, however if I had a Threadripper it would use all 64 cores and 128 threads. If you wish to use a smaller amount than the most possible, you can do so by just entering a smaller number than your max total.

Now that I have gone over scons, I will now use **make**. This works almost exactly the same as scons, so you will have a similarly easy time here. Note that if you already compiled the game with scons, you do not need this step. Similarly, if you follow this step, you do not have to use scons.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/makerunning.png)

Just run `make` in the ES folder and you're set. That's it, you're done. All you have to do now is wait. As with scons, you can also assign more cores to it. With make it is done with the -j flag, so it would be `make -j$(nproc)` The `$(nproc)` causes the build process to use as many cores/threads as it can. As my CPU only has two cores/threads, this will result in me using both, however if I had a Threadripper it would use all 64 cores and 128 threads. If you wish to use a smaller amount than the most possible, you can do so by just entering a smaller number than your max total.

![](https://raw.githubusercontent.com/RestingImmortal/site-stuffs/master/esswiki/Build-Instructions/compiledandreadytolaunchmake.png)

Same as before, just run `./endless-sky` in the terminal to launch the game. 

If ever you wish to recompile the game, for example if a big update with some source code changes happened, just re-download the repository and then follow the compile steps.