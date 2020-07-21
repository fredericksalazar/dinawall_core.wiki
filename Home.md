# Welcome to the dinawall_core wiki!



DinaWall_Core is the essential core of DinaWall_App, this library offers an API which contains all the essential methods for the implementation of dynamic wallpapers in the supported operating systems.

This is the lowest layer of the system which is in charge of all the processes such as installation, removal, identification and configuration of the operating system and the desktop environment, which allows DinaWall_App to work in the same way on any supported operating system. also DinaWall_Core contains the control for the execution of the engine that is in charge of adjusting the different wallpapers according to their configuration.

## DinaWall_Core Packages

* **Core**: It contains the fundamental classes for the administration of all the components of DinaWall_App, such as DinaWallUtil which offers all the necessary methods for the installation processes, adjustment of environment variables, administration of Json files, verification of system integrity among other functionalities. which will be studied in more depth later.
It also has the DinaWallCore class which could be called the main API that is used as an endpoint by the UI, this api offers methods such as setting the desktop environment, adjusting a wallpaper on the desktop, interface for the installation of a dinawallpaper, get the list of wallpapers installed by the user, get the current dinawallpaper adjusted by the user, delete an installed dinawallpaper, it is also in charge of starting or stopping the daemon that is in charge of the dynamic change.

* **Desktop**: This package contains the classes that are responsible for managing desktop-type objects, inside dinawall we have defined an abstract Desktop class that contains the definition of an operating system desktop, so we can implement different desktop environments such as KDE, Gnome, macOS, Cinnamon, Windows etc and implement the logic of each system to adjust the desktop environment. When the request to adjust a wallpaper is received, the system will not have to worry about validating that OS is running, just call Desktop and use the required function.
