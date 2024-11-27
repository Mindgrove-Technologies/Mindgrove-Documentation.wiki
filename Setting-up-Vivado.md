## Creating AMD account

If you don't have the account in AMD, then create an account from the link provided below:

[Link to create an account]( https://login.amd.com/app/amd_accountamdcom_1/exk559qg7f4aW4yim697/sso/saml?SAMLRequest=fVLRTsIwFP2Vpe%2FQbTBhDSNBiZEElQBq4gvpujts7NrZ2yn8vWWg4oM%2B9eb23HNOz%2B0IeaVqNmnci17CWwPogl2lNLL2IiON1cxwlMg0rwCZE2w1uZ2zuBuy2hpnhFEkmCCCddLoK6OxqcCuwL5LAQ%2FLeUZenKuRUcqFMI12XV4VXWEqelCgWFNPU0oFtDboPAhJMPU2pOYHwp9xZbZSfw%2Fzuqa%2B3pxIfem7m4jC7jVJ0rftoOzzp%2F5eVhfpgCKaVo0Es2lGNukgLgvI45QPIc%2F7vV6ZpL2yTHiRFyDKZBgOi7TwYMQGZhod1y4jcRj3OlHciZJ12GdRxEKfQRg%2Fk%2BDaWAFthBkpuUIgweIUzaXUhdTb%2F3PMjyBkN%2Bv1orO4X61J8AgW2%2Bd7ABmPDu5Z68ee7ed%2FWv61FDL%2BawX%2BPLVG9EziqFezO885my6MkmIfTJQyH1cWuIOMONsAoePj1O%2F%2FM%2F4E&RelayState=https%3A%2F%2Faccount%2Eamd%2Ecom%2Fen%2Fprofile%2Ehtml)

Note: If you already have the account skip this step.

## Downloading Xilinx vivado

To download Xilinx Vivado, go to the link provided below:

[Link to download Vivado](https://www.xilinx.com/support/download.html)

After clicking the link, click on the Linux self extracting web installer to download vivado. 

This link requires you to provide some necessary details.

![Screenshot from 2023-12-15 09-51-49](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/fbeee78f-8874-4a9f-a8bd-703a5754341f)

After filling in the details, click the download button to start downloading 

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/ab5224cb-a46a-4527-8162-e708fdf5e8e4)

## Installing Vivado

Open the Downloads directory in the terminal, give permission and run the .bin file. 

```bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install libncurses5
$ sudo apt install libtinfo5
$ sudo apt install libncurses5-dev libncursesw5-dev
$ sudo apt install ncurses-compat-libs
$ cd Downloads/
$ chmod +x FPGAs_AdaptiveSoCs_Unified_2023.2_1013_2256_Lin64.bin
$ sudo ./FPGAs_AdaptiveSoCs_Unified_2023.2_1013_2256_Lin64.bin
```

The installation GUI will be opened after running the .bin file. Click on the next option.

![Screenshot from 2023-12-11 12-30-25](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/8927478b-10d9-45dd-9a62-0e9a0b2f36e9)

Enter the EmailID and password with which you have created the AMD account, click "download and install now" option. Then click next.

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/ab0ea5bf-7cc0-459b-beba-9dcc8a00f19f)


Select Vivado on the next GUI and click next

![Screenshot from 2023-12-11 12-31-16](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/36f53554-a97c-4230-9dc2-2363167b542e)

Select Vivado ML Standard on the next GUI and click next

![Screenshot from 2023-12-11 12-31-20](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/21b18591-768d-4e24-bdb8-d0136098e39d)

Select all the necessary Design Tools, Devices and installation on the next GUI and click next

![Screenshot from 2023-12-11 12-44-15](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/fe34a7bd-1284-4512-a451-5477bf66bc75)

Accept all the License Agreement on the next GUI and click next

![Screenshot from 2023-12-11 12-45-53](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/7102feda-32d5-423e-9374-6858b0181af1)

Enter the directory where the vivado need to be installed and click next 

![Screenshot from 2023-12-11 12-47-41](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/3bb7db7c-eb4e-4758-9413-da6b9f54aa7e)
 
Click Install on the next GUI

![Screenshot from 2023-12-11 12-48-22](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/1e8062a9-6bb6-4b23-9364-8499ce9b3280)

Vivado starts the installing. Wait for a while to get the vivado fully installed
![Screenshot from 2023-12-11 12-49-15](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/141991925/746019c7-2a7b-4c1c-b710-dba28ec52152)

## To verify Successful installation
```bash
$ vivado
```

If the vivado is not opening add the path to the bashrc

```bash
export PATH="/tools/Xilinx/Vivado/2023.2/bin:$PATH"
```

## To add Digilant boards into vivado installation path
- Clone vivado_boards from [digilant repo](https://github.com/Digilent/vivado-boards.git)

```bash
$ git clone https://github.com/Digilent/vivado-boards.git
$ cd <path_to_vivado-boards>/new
$ cp -r board_files/ <path_to_Vivado_installation>/data/boards/
```

## Report an issue

Please use this link to log an issue with the installation process

https://github.com/Mindgrove-Technologies/Utilities/issues

## Visit the discussions

Check if the issue you are currently facing has been solved previously by visiting the discussions page.

If you need any help with installing tools. Use discussions to start a thread properly explaining installed tool, installation process and if applicable errors/warning and if applicable any help required.

https://github.com/Mindgrove-Technologies/Utilities/discussions?discussions_q=