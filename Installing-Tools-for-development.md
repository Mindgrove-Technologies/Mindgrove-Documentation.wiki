## Cloning the Utilities repository
For https
```bash
$ git clone https://github.com/Mindgrove-Technologies/Utilities.git
```
For ssh
```bash
$ git clone git@github.com:Mindgrove-Technologies/Utilities.git
```

## Installing the required tools from install script
Execute install_tool.sh inside the tool_install directory
```bash
$ cd Utilities
$ cd tool_install
$ sudo source install_tools.sh
```
*sudo permission is required by some tools for proper installation*

## Navigating the install scrip
After executing the script, you will be greeted by the following setup wizard

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/81df0916-cfed-4543-8b09-5f7ed2d66a84)

Each tool available to be installed is numbered. Choose the number against the tool that you wish to install. If multiple tools needs to be installed at once, enter the numbers with *SPACE* between you choices.

For example..

To install Verilator and Spike, Enter the choice as given below
```
Enter required tool no. WITH SPACE BETWEEN THEM:2 4
```

## Verifying successful setup install
To verify the installation, open the respective tools from terminal

### For Bluespec Compiler
```bash
$ bsc
```
should result in

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/c0eaa341-e94e-4177-a0ea-250772f1b57e)

### For Verilator
```bash
$ verilator
```
should result in

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/f8459f00-9e87-4324-b9a9-6ec896fe50a2)

### For spike
```bash
$ spike
```
should result in

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/689346c0-8f4e-4d87-aad4-3b9a6fcad3bb)

### For RISCV-GNU-Toolchain
```bash
$ riscv64-unknown-elf-gcc --version
```
should result in 

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/a2a13eb9-37ff-4fe1-ad95-461111923cf6)

### For Cocotb
```bash
$ cocotb-config
```
should result in

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/0b99ca9b-9089-45c9-a9e3-f0c71e486de0)


## Report an issue
Please use this link to log an issue with the installation process
 
https://github.com/Mindgrove-Technologies/Utilities/issues

## Visit the discussions 
Check if the issue you are currently facing has been solved previously by visiting the discussions page.

If you need any help with installing tools. Use discussions to start a thread properly explaining installed tool, installation process and if applicable errors/warning and if applicable any help required. 


https://github.com/Mindgrove-Technologies/Utilities/discussions?discussions_q= 


