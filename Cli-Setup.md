## mbed-cli setup

### Overview

There are multiple ways to build your mbed related programs. One way
is to use the web based compiler. This approach is ok but has
limitations when it comes to debugging your code.

This guide enables you to set up the
[mbed-cli](https://github.com/ARMmbed/mbed-cli) tool. This is a python
wrapper that performs the operations available on the web interface
along with other important features related to debugging.

On the SICE linux machine, the mbed-cli tools have been installed
centrally.

### Compiler Path Setup

The path to the arm development tools needs be added to your
environment. The path to the tools is as follows:

``` bash
/l/arm2/devtools/bin
```

Note: The above is a lowercase "L," not the digit "1"

If you are using a bash shell, which is default on the lab computers, you can add the following line to your **.bashrc** file.

``` bash
export PATH=/l/arm2/devtools/bin:$PATH
```

The .bashrc file is only read when a terminal is started or when you
use the *source* command such as the following:

```bash
source ~/.bashrc
```

To confirm that the environment is properly set up, you should be able to locate the arm compiler using the *which* command:

```bash
[bhimebau@batman:~] $ which arm-none-eabi-gcc
/l/arm2/devtools/bin/arm-none-eabi-gcc
```

### RedHat Module Load for Python 2.7

In this step you will be running a command to select the specific
version of python that you will be using for the mbed-cli tool.

Run the following command from the command line:

```bash
[bhimebau@batman:~] $ module load python/2.7
[bhimebau@batman:~] $
```

You will need to do this prior to running mbed in a particular shell. Unfortunately, this command will only work from an interactive shell. **The implication of this is that you cannot put this command in your .bashrc.** However, you could create an alias in your .bashrc to this command to make it shorter ...

To ensure that all is well with your access to the mbed tool, run the following command. If mbed is found, you are on your way. 

```bash
bhimebau@batman:~] $ which mbed
/l/python2.7/bin/mbed
```

### Importing Your Project
 
The next step is to import one of your projects. **You should replace the reporitory URL with the URL for your project.** However, it is fine if you would like to download the one listed to test your setup.

```bash
mbed import https://os.mbed.com/users/bhimebau/code/newblinker/
```

### Configuring the Mbed environment

For a particular project, the mbed tools needs to know which board you are targeting and which compiler to use. These are options that only need to be set one time for a project. Here are the commands that need to be run to configure the target and the compiler.

```bash
mbed target NUCLEO_F303RE
```

```bash
mbed toolchain GCC_ARM
```

### Compiling the project

```bash
mbed compile
```

### More MBED-CLI Options

This guide just provides you with the basics for getting started. You will need to read the documentation at [MBED-CLI](https://github.com/ARMmbed/mbed-cli) for more information. For example, you should read the section about publishing your changes.

#### Project Import Example

This command seems to take a minute or two to finish - not sure why ... 

```bash
[bhimebau@batman:~/forge/SICE-E210/test] $ mbed import https://os.mbed.com/users/bhimebau/code/newblinker/
[mbed] Importing program "newblinker" from "https://os.mbed.com/users/bhimebau/code/newblinker" at latest revision in the current branch
[mbed] Adding library "mbed-os" from "https://github.com/ARMmbed/mbed-os" at rev #eca67ca7dafa
[bhimebau@batman:~/forge/SICE-E210/test] $
```

#### Project Build Example

Make sure that you have set the target and toolchain as explained above. You will only need to do this once for the project. 

```bash
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $ mbed target NUCLEO_F303RE
[mbed] NUCLEO_F303RE now set as default target in program "newblinker"
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $ mbed toolchain GCC_ARM
[mbed] GCC_ARM now set as default toolchain in program "newblinker"
```

The next step is to compile the project.

```bash
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $ mbed compile
Building project newblinker (NUCLEO_F303RE, GCC_ARM)
... Omitted for brevity ...
Link: newblinker
Elf2Bin: newblinker
+------------------+-------+-------+------+
| Module           | .text | .data | .bss |
+------------------+-------+-------+------+
| [fill]           |    66 |     0 |    7 |
| [lib]/c.a        | 19728 |  2164 |   56 |
| [lib]/gcc.a      |  3768 |     0 |    0 |
| [lib]/m.a        |    80 |     0 |    0 |
| [lib]/misc       |   228 |    16 |   28 |
| main.o           |   234 |     4 |  304 |
| mbed-os/drivers  |  1254 |     4 |  100 |
| mbed-os/features |    65 |     4 |    4 |
| mbed-os/hal      |  1453 |     4 |   66 |
| mbed-os/platform |  3029 |     4 |  354 |
| mbed-os/rtos     |  9057 |   168 | 5989 |
| mbed-os/targets  |  9062 |     4 |  776 |
| Subtotals        | 48024 |  2372 | 7684 |
+------------------+-------+-------+------+
Total Static RAM memory (data + bss): 10056 bytes
Total Flash memory (text + data): 50396 bytes

Image: ./BUILD/NUCLEO_F303RE/GCC_ARM/newblinker.bin
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $ 
```

#### Project Push/Publish

This command is used to push your local changes to your remote repository. It depends on the version control system mercurial. When you run mercurial for the first time, it looks for the file **.hgrc** in **your home directory**. This file should not go in the project directory! Here is my .hgrc file as an example.

```bash
[ui]
username = Bryce Himebaugh <bhimebau@indiana.edu>
```

Set your file up accordingly. There are many other options that are possible but this is the only one required by the mbed tool.

After creating this file, return to your code and type the following:

```bash
[bhimebau@batman:~/forge/SICE-E210/newblinker] $ mbed publish
[mbed] Checking for local modifications...
[mbed] Uncommitted changes in program "newblinker" in "/nfs/nfs6/home/bhimebau/forge/SICE-E210/newblinker"
Press enter to commit and publish: 
[mbed] Pushing local repository "newblinker" to remote "https://os.mbed.com/users/bhimebau/code/newblinker"
http authorization required
realm: mbed.org
user: bhimebau
password: 
[bhimebau@batman:~/forge/SICE-E210/newblinker]
```

#### Project Sync

To pull the latest changes from your repository, you would do the following:

```bash
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $ mbed sync
[mbed] Synchronizing dependency references...
[bhimebau@batman:~/forge/SICE-E210/test/newblinker] $
```

### Optional Makefile

You might also consider using a Makefile to call the mbed utility. The
following is an example of a Makefile that would be used as follows:

```bash
make download
```

This command would build the code and download it to the nucleo
board. The Makefile contents are as follows:

```Makefile
EXECUTABLE_PATH = ./BUILD/NUCLEO_F303RE/GCC_ARM
EXECUTABLE_NAME = newblinker

all: build

build: 
	mbed compile --profile mbed-os/tools/profiles/debug.json

download: build
	st-flash write ${EXECUTABLE_PATH}/${EXECUTABLE_NAME}.bin 0x8000000 > st-flash.log 2>&1
```

To use this file you would need to do the following:
* Copy the code above to a file in the top level directory of your
  project. The file must be named **Makefile**.
* Adjust the make variable **EXECUTABLE_NAME** to the name of the
  project. This might be something like **lab_1**. It should be the
  same name as the bin and elf files in the
  *./BUILD/NUCLEO_F303RE/GCC_ARM* directory of your project.








