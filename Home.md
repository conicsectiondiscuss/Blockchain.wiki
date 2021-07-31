## Introduction<br>
Many Blockchain enthusiast may have been obstacled in the process of installing environment including npm, truffle, ganache-cli, Drizzle and so on.This article explaines the revolutions of a variety of errors while you are executing the code in the system terminal of Linux in detail.Moreover, I will explain from the installation of  Ubuntu.
## 1.Ubuntu 
If computer is based on the system Windows and you are fond of developing procedures of Blockchain on the system Linux, I recommend you to choose the Windows subsystem for Linux instead of Linux virtual machine since you are able to cope with your documents and link network more conveniently.
In addition,according to my experience,you may often get into trouble during the development if you use the virtual machine.As for how to start the Windows subsystem for Linux,the process is so easy.Please access to information by yourselves.What I want to emphasize is that after you install it successfully,you may enter into the system by searching "bash".The method may be good for you to manage the files.<br>
## 2.Root permission
It is an good habit for us to import our codes in the Linux terminal in the identity of "root".The specific codes are as follows.<br>
```
sudo passwd root                       //set your password
[sudo] password for ###:
New password:                          //the letters will not show
Retype new password:
passwd: password updated successfully
su                                     //import your passwd
Password:                              //Once time and you will be the root
```


