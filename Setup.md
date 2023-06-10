First order of business: make sure everything is up to date. This includes ```gcc``` and ```MacPorts```.

**XCode**

To make sure Xcode was up to date I used ```xcode-select --install```.

**MacPorts**

Following some [random tutorial](https://trac.macports.org/wiki/Migration) I found, I'm migrating ```MacPorts``` because I now have a new OS. Commands used:
```
port -qv installed > myports.txt
port echo requested | cut -d ' ' -f 1 | uniq > requested.txt
sudo port -f uninstall installed
sudo port reclaim

curl --location --remote-name https://github.com/macports/macports-contrib/raw/master/restore_ports/restore_ports.tcl
chmod +x restore_ports.tcl
xattr -d com.apple.quarantine restore_ports.tcl
sudo ./restore_ports.tcl myports.txt
```
This _should_ make it so I can use the ```port``` command.

**GCC**

After that I used ```sudo port install gcc11```. There were some warnings about ```gcc11``` failing often, but I ignored them and sent it anyway. Everything _seems_ to have worked. I'll go back and try to compile ```subsets.c``` again...

_**SUCCESS!!!**_