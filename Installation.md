Before starting make sure you have :

- JDK 7
- Qt4 (qt4-qmake libqt4-gui libqt4-dev)
- libX11
- `xterm` or `gnome-terminal`
- `xrandr`, `sed`, `awk`, `nmap`
- at least git, but it would be better with svn
- enough RAM (> 1.5 Go)
- enough disk space (~1 Go)
- a backup of your `~/.minecraft`

```plain
svn checkout svn://scm.gforge.inria.fr/svnroot/virtualenaction/release
cd release/bot/brainnybot
cp Scripts/* .
sh create-bot.sh /an/absolue/path/to/the/new/bot
```

Replace `uname -i` by `uname -a` line 23 in the file `src/GUI/GUIScript.pro`. Comment line 31 in `src/console/main.cpp`. Replace in the file `src/GUI/Makefile` : `/an/absolue/path/to/the/new/bot/braincode` with `/an/absolue/path/to/the/new/bot/Bot/braincode` (line 16).

```plain
cd ../..
```

If you don't have `yum`, `dpkg` nor `zypper`, comment line 272 and 274 in `startup.sh`.

```plain
sh startup.sh -r
sh startup.sh -s -c 
cd /an/absolue/path/to/the/new/bot
cd Bot
rm -rf braincode
git clone https://github.com/Braincraft/Braincraft.git braincode
cd 
make
```

build/UI 127.0.0.1 25561 mnemosyne