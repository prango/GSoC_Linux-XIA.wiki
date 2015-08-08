This document will go through very briefly about installing linux-XIA kernel and module on Ubuntu-14.04. For this installation i made a linux box inside a VM ( parallels for mac).

#Setting up the environment
1. Before moving forward with the installation we must make sure all the dependancy are installed
```bash
$ sudo apt-get install git-core kernel-package \
  fakeroot build-essential libncurses5-dev
```
2. clone the repository on the local system.
```bash
$ git clone git://github.com/AltraMayor/XIA-for-Linux.git
```
3. make sure you have the `xia` branch.
```
$ cd XIA-for-Linux
$ git checkout xia

```
#Compiling the kernel.
1. update your package kernel-package to version 13.003 or higher.
If your not sure what kernel package you run download the patch from [here](https://launchpad.net/ubuntu/+source/kernel-package/13.003/+build/5980712/+files/kernel-package_13.003_all.deb) and install.

4. Compile
 Again make sure you have the right (`xia`) branch checkedout.
```
 $ cd XIA-for-Linux
 $ git checkout xia
```

run these one by one 
```
 $ cp /boot/config-`uname -r` .config
 $ yes '' | make oldconfig
```

`IMPORTANT` XIA is an experimental feature, so it must be enabled to be included in the kernel. The command below allows one to do it through a text-based interface:

```
$ make nconfig
``` 

After entering the cmd a text dialogue will open in your terminal like this.
![nconfig-menu](https://github.com/prango/Assets/blob/master/nconfig-menu.png)

now from here chose, add any principal module that is available, save, and exit the interface. 

`Networking support -> Networking options -> eXpressive Internet Achitecture (EXPERIMENTAL)`

![](https://github.com/prango/Assets/blob/master/Chose%20xia.png)

If it is the first time the kernel will be compiled, the following steps are also necessary:

```
 $ make prepare  
 $ sed -rie 's/echo "\+"/#echo "\+"/' scripts/setlocalversion
```  
The previous commands will avoid a problem with the package system that does not like "+" in the name of packages.

Finally to compile and package, use the following commands:
```
 $ make-kpkg clean
 $ CONCURRENCY_LEVEL=`getconf _NPROCESSORS_ONLN` fakeroot \
      make-kpkg --initrd --append-to-version=-xia --revision=05 \
      kernel_image kernel_headers
```
Change "--revision" as needed; it is just a number to help between releases. The commands above will take awhile.

#Installing

``` 
 $ cd ..
 $ sudo dpkg -i linux-image-3.0.0-rc3-xia_05_amd64.deb
 $ sudo dpkg -i linux-headers-3.0.0-rc3-xia_05_amd64.deb 
```
Once the machine booted, log in as root, and load the XIA stack:
```
 # modprobe xia
 # modprobe xia_ppal_ad
 # modprobe xia_ppal_hid
 # modprobe xia_ppal_xdp
 # modprobe xia_ppal_serval
```
No principal module is required, but not all sets of principals are practical.

It is worth mentioning that the command modprobe xia can often be omitted since any principal module depends on it, and Linux's dependency mechanism handles this automatically.

One can verify if XIA modules were loaded successfully using dmesg as shown below:

```
# dmesg | tail -n5
```

Which should generate output similar to the following:

``` 
 [   92.380226] NET: Registered protocol family 40
 [   92.380238] XIA loaded
 [  103.975861] XIA Principal AD loaded
 [  109.500213] XIA Principal HID loaded
 [  110.621004] XIA Principal XDP loaded
 [  112.217124] XIA Principal Serval loaded
```
In order to have XIA modules always loaded as part of the boot process, include the following lines in the file /etc/modules.conf.

```
 install xia
 install xia_ppal_ad
 install xia_ppal_hid
 install xia_ppal_xdp
 install xia_ppal_serval
```