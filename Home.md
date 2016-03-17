# Ubuntu phone cross-compilation examples

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/ubuntu-phone-hello-world-1.png)

## Introduction

Example on how to compile a **hello world C program** from a GNU/Linux host (Ubuntu 15.10) to an [BQ Aquaris 4.5 Ubuntu Phone](https://store.bq.com/gl/ubuntu-edition-e5)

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

## Installing the tools for cross-compilation

Compiler: arm-linux-gnueabihf-gcc


## Hello-world example

## Author

* Juan González-Gómez (Obijuan)

## License

![](https://github.com/Obijuan/Ubuntu-phone-crosscompilation/raw/master/doc/bq-logo-cc-sa-small-150px.png)

Licensed under [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)
