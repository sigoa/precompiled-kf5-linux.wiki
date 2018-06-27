pass -DCMAKE_PREFIX_PATH=~/kf5-release to your cmake command. 
This makes sure your find_package calls can succeed:

cd build_in_here

cmake ..  -DCMAKE_PREFIX_PATH=~/kf5-release

***

"make sure, sth. _**can**_ succeed"? very unclear verbiage. You want to make sure, you succeed. But you can't with this stuff.

### Some practical hints: 
you definitely also need to _sudo make install_ on the latest ECM macros v.47:
https://github.com/KDE/extra-cmake-modules/archive/v5.47.0.tar.gz

After that, Ark 17 will build, but not KFind. KFind could succeed to compile, just it wouldn't, see.
https://github.com/sigoa/precompiled-kf5-linux/wiki

https://download.kde.org/stable/applications/18.04.2/src/