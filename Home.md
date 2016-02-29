![OpenCircuits - Digital Circuit Planning in a Simple Interface](http://i.imgur.com/g98GFNM.png)

# What is OpenCircuits?
OpenCircuits allows you to plan and simulate digital circuits in an easy-to-understand interface. It can be used for educational, personal or commercial purposes due to its LGPL licensing.

As of now, there is only a minimal set of Components and features available, but the application is ready for productive use.

![](http://www.cubicvoxel.de/wp-content/uploads/2016/02/OpenCircuits_1.png)

# Installation
**Linux 32bit and 64bit**

Make sure you have Qt 5.5.1 or higher installed.

Download one of the archives from the [release page](https://github.com/CubicVoxel/opencircuits/releases).

Simply extract the archive to a place you desire. Mark the contained file as executable if it is not already, and you are done.

**Windows**

Download either the setup.exe or the portable version from the [release page](https://github.com/CubicVoxel/opencircuits/releases).

Follow the installer's instructions or extract the archive somewhere.

**Other platforms (OS X)**

For other platforms, you need to compile OpenCircuits from the source files yourself.

# Working with OpenCircuits

After launching the application, you see the component-catalog on the right and the workspace on the left. You can drag-and-drop components from the catalog into the workspace. Perform a right-click on a component in the catalog and select "What's this?" to open the wiki.

Components can be moved around on the workspace. They have a context-menu which are opened on a right click, from there you can change some of it's properties. Select multiple components at once with a rectangular selection or CTRL + left mouse-button. With that, you can move all of the selected components and change their properties using the context menu. Selections can also be cutted / copied (context menu or keyboard) and pasted (workspace's context menu or keyboard).

The Components have lines on their sides and sometimes on their bottoms. These are sockets: You can connect two sockets via clicking on one and then clicking on the one you want to connect it with.

You can test your Circuit with pressing F5 or clicking the start button. Use LEDs to visualise some HIGH-states and use push-buttons and switches to provide live-interaction.

There is also a small set of examples in your installation directory.