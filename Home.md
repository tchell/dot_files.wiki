### Starting from Scratch

Install:  
xorg, wm (i3, xfce), vim, libreoffice  

Change default text editor
`sudo update-alternatives --config editor`  
[Autostart X at Login](https://wiki.archlinux.org/index.php/Xinit#Autostart_X_at_login)  
[Automatic Login to Virtual Console](https://wiki.archlinux.org/index.php/Getty#Automatic_login_to_virtual_console)  
- note agetty may be in a different dir (/sbin, etc)  
Edit Grub
[grub docs](https://www.gnu.org/software/grub/manual/grub/grub.html#Simple-configuration)  
- GRUB_DEFAULT=<0,1,2,saved>
- GRUB_SAVEDEFAULT=<true,false>  
- GRUB_TIMEOUT=<seconds>  
- then `sudo update-grub`

Edit $HOME directories  
Desktop -> dev  
Documents -> doc  
Downloads -> tmp  
Music -> mp3  
Videos -> mov  
Photos -> img  
Create -> bin  
Create -> etc  
Templates -> etc/templates  
Public -> doc/public  

