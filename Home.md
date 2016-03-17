# Ubuntu phone cross-compilation examples

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/ubuntu-phone-hello-world-1.png)

## Introduction

Example on how to compile a **hello world C program** from a GNU/Linux host (Ubuntu 15.10) to an [BQ Aquaris 4.5 Ubuntu Phone](https://store.bq.com/gl/ubuntu-edition-e5)
https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/ubuntu-phone-hello-world-3.png
## Installing the tools for working with the ubuntu phone

[Follow these instructions for installing some tools for working with the ubuntu phone](http://www.iearobotics.com/wiki/index.php?title=Videoblog#7_Instalacion_y_configuraci.C3.B3n_de_herramientas_del_escritorio_para_frikear_con_el_BQ_Aquaris_E4.5_Ubuntu_Edition) (In spanish).  A brief summary is given bellow:

* **Configure the ppa**:

```
$ sudo add-apt-repository ppa:ubuntu-sdk-team/ppa
$ sudo apt-get update
```
* **Install the tools needed**:

```
$ sudo apt-get install ubuntu-device-flash phablet-tools
```

* **Configure the phone image for write access**:

Connect the ubuntu phone to the PC. Make sure the device is unlocked. Execute the following command:

```
 $ phablet-config writable-image
```
The phone will be automatically restarted, but now the image will be mounted with write access permissions

* **Remote access to the ubuntu Terminal from the PC**

It is very useful the **phablet-shell** command that allows you to access the ubuntu console from your pc. If it is the first time you access, first you should execute this command:

```
$ ssh-keygen
```

and then:

```
$ phablet-shell
```

## Ubuntu phone architecture

Let's get some information about the ubuntu installed on the phone. Execute phablet-shell to access the phone terminal:
```
$ phablet-shell 
Host [localhost]:2222 not found in /home/obijuan/.ssh/known_hosts
Warning: Permanently added '[localhost]:2222' (RSA) to the list of known hosts.
Welcome to Ubuntu 15.04 (GNU/Linux 3.4.67 armv7l)

 * Documentation:  https://help.ubuntu.com/
Last login: Thu Mar 17 11:21:40 2016 from localhost.localdomain
phablet@ubuntu-phablet:~$
```
Let's collect some information:

* **Kernel version**:
```
phablet@ubuntu-phablet:~$ uname -a
Linux ubuntu-phablet 3.4.67 #1 SMP PREEMPT Fri Jan 8 11:44:28 UTC 2016 efc96d8 armv7l armv7l armv7l GNU/Linux
```
//--------------------------------------
//-- Hello world program
//--------------------------------------

#include <stdio.h>

int main() {
    printf("\nHellow world!!!!\n");
    printf("...from the BQ Aquaris 4.5 Ubuntu phone :-)\n\n");
    return 0;
}
* **Ubuntu version**:
```
phablet@ubuntu-phablet:~$ lsb_release -sd
Ubuntu 15.04//--------------------------------------
//-- Hello world program
//--------------------------------------

#include <stdio.h>

int main() {
    printf("\nHellow world!!!!\n");
    printf("...from the BQ Aquaris 4.5 Ubuntu phone :-)\n\n");
    return 0;
}
```

*  **Architecture**:

Executing the **ldd command** on the cat binary file will show us the used libraries, which has the prefix that indicate the architecture:

```
phablet@ubuntu-phablet:~$ ldd /bin/cat
	libc.so.6 => /lib/arm-linux-gnueabihf/libc.so.6 (0xb6ec8000)
	/lib/ld-linux-armhf.so.3 (0xb6fc8000)
```

The compiler prefix is the text in bold:

libc.so.6 => /lib/**arm-linux-gnueabihf**/libc.so.6 (0xb6ec8000)

## Installing the tools for cross-compilation

The compiler we need for cross-compilation is: **arm-linux-gnueabihf-gcc**

For installing from Ubuntu 15.10 type the following command:
```
$ sudo apt-get install gcc-5-arm-linux-gnueabihf
```

## Hello-world example

### Cross-compilation

Let's compile the hello world program

* **Clone this repo**:
```
$ git clone https://github.com/Obijuan/Ubuntu-phone-crosscompilation.git
```
* **Enter into the example directory:**

```
$ cd Ubuntu-phone-crosscompilation/hello_world
```

* **This is the hello world program**:
```c
//--------------------------------------
//-- Hello world program
//--------------------------------------

#include <stdio.h>

int main() {
    printf("\nHellow world!!!!\n");
    printf("...from the BQ Aquaris 4.5 Ubuntu phone :-)\n\n");
    return 0;
}
```

* **Cross-compile it**:
```
$ make
arm-linux-gnueabihf-gcc hello_world.c -o hello_world
```

* **Check the file**:
```
$ file hello_world
hello_world: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV),  
dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 2.6.32,  
BuildID[sha1]=d5731fc7d3eef46dc0961f6cbc0c1486cf1287dc, not stripped  
```

### Testing
Connect the phone to the PC. Open the **file manager** and enter into the **Download** directory (in the phone). Drag or copy the **hello_world** file. 

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/ubuntu-phone-hello-world-2.png)

* **Open the phablet-shell**:

Enter into the Download directory. Give execution permissions to the hello_word file and execute it!

```
phablet@ubuntu-phablet:~$ cd Downloads/
phablet@ubuntu-phablet:~/Downloads$ chmod a+x hello_world 
phablet@ubuntu-phablet:~/Downloads$ ./hello_world 

Hellow world!!!!
...from the BQ Aquaris 4.5 Ubuntu phone :-)

phablet@ubuntu-phablet:~/Downloads$
```

It is **NOT** possible to execute the program from the **Local terminal in Ubuntu phone** (due to the apparmor configuration). For running locally copy the hello_world into the /usr/local/bin folder:

```
phablet@ubuntu-phablet:~/Downloads$ sudo cp hello_world /usr/local/bin
[sudo] password for phablet: 
phablet@ubuntu-phablet:~/Downloads$
```
Now open the local terminal in the phone and execute it:

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/ubuntu-phone-hello-world-3.png)

## Author

* Juan González-Gómez (Obijuan)

## License

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/bq-logo-cc-sa-small-150px.png)

Licensed under [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)
