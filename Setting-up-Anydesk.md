## Login as root user
- To install anydesk using DEB repository, we need to execute some commands as root user. 
To login to root user
```bash
$ sudo su - root
```
Enter your password after the prompt

## Downloading Anydesk
### Linux
To download anydesk, follow these steps as root user
```bash
$ wget -qO - https://keys.anydesk.com/repos/DEB-GPG-KEY | apt-key add -
$ echo "deb http://deb.anydesk.com/ all main" > /etc/apt/sources.list.d/anydesk-stable.list
$ apt update
$ apt install anydesk
```

To exit root user 
```bash
$ exit
```

## Setting up Anydesk
### Linux
- To use Linux desktop as host for anydesk, it is required to disable the Wayland Desktop Server. 
```bash
sudo vi /etc/gdm3/custom.conf
```
- Uncomment the following line

![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/7144e588-9045-4588-959a-00dced598934)

- Save and Exit the file.
- Restart the computer

## Setting up password for remote login
- Open Anydesk
- Click on the "Set Password" Red Box

  ![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/a1342902-fc04-4597-a614-0d043303384e)

- Enter your user password after the prompt
- Choose "Unattended Access" from the drop down in "Permission Profile"

  ![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/3985d887-e5ed-4b10-9587-6e4542da5d84)

- Tick the checkbox that says "Enable Unattended Access"

  
  ![image](https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/assets/110390683/0722521e-47bc-41e4-ba93-277c9b45d6ad)

- Enter a password of choice to set as the remote login password
- Next time you try to connect to the host machine, it will prompt you to enter this password and then start the remote desktop.


## Report an issue
Please use this link to log an issue with the setup process
 
https://github.com/Mindgrove-Technologies/Utilities/issues

## Visit the discussions 
Check if the issue you are currently facing has been solved previously by visiting the discussions page.

If you need any help with setting up, Use discussions to start a thread properly explaining installed tool, installation process and if applicable errors/warning and if applicable any help required. 


https://github.com/Mindgrove-Technologies/Utilities/discussions?discussions_q= 
