```Linux Kernel Module
[me@linuxbox me]$ chmod 755 script_name
``` 
```shell
hcitool dev | grep -o "[[:xdigit:]:]\{11,17\}"
```  

### Useful link  
[Intro to bluetooth](http://people.csail.mit.edu/albert/bluez-intro/)  
[Bluetooth programming in C with BlueZ](http://people.csail.mit.edu/albert/bluez-intro/c404.html)  
[Bluetooth Setup](https://help.ubuntu.com/community/BluetoothSetup)  
[Socket()](http://www.linuxhowtos.org/manpages/2/socket.htm)  
[shell script tutorial](http://linuxcommand.org/wss0010.php)

### From forums  
[linux Bluetooth programming in c/c++](http://stackoverflow.com/questions/11408609/linux-bluetooth-programming-in-c)  
[bluetooth serial port on Linux](http://unix.stackexchange.com/questions/92255/how-do-i-connect-and-send-data-to-a-bluetooth-serial-port-on-linux)

# Environment
## Development  
### Compile Instruction  
`<compiler name> -<other flags> <dependency name> -o <executable name> -lbluetooth`  
e.g. `gcc -g -Wall file.c -o file -lbluetooth`  

### Library  
install the library: `sudo apt-get install libbluetooth-dev`  

### Controlling Bluetooth
Unblock and Block Bluetooth:  
`rfkill unblock bluetooth` - to start bluetooth  
`rfkill block bluetooth` - to stop bluetooth  

## VMware  
[Installing VMware Tools in an Ubuntu virtual machine](https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1022525)  
[VMware Shared folder tutorial](http://theholmesoffice.com/how-to-share-folders-between-windows-and-ubuntu-using-vmware-player/)  

### Check VMware Tools Version  
type `vmware-toolbox-cmd -v` in terminal

## Linux
### Managing User and Group
[How to manage users and groups?](http://askubuntu.com/questions/66718/how-to-manage-users-and-groups)