# Building cscOS
Building cscOS is designed to be easy to do, because if I had to do anything manually with all the building I have to do for testing, I would die. The build script shouldn't be run as root or sudo, and will prompt you for your sudo password when it needs it. If you want any additional packages from the AUR, add the package names to the `aur_packages` python array.  

# Installing cscOS
Installing cscOS on a flash drive is designed to be as easy as building it, because after every build I put it on my flash drive. It'll prompt you for your password similar to the build script; however, depending on the speed of dd and your flash drive, as well as other factors, you may have to input your password a second time when it needs to use `fdisk` and `mkfs.ext4` on the drive. **Notice:** Drive was coded so you put in `sda` or `sdb`, not `/dev/sda` or `/dev/sdb`

## Full Build & Install Process
 1. Clone the repo  
`git clone https://github.com/Chicken-in-a-Can/cscOS`
 2. Move into the cloned repo  
`cd cscOS`
 3. Run build script and enter sudo password when prompted  
`./build`
 4. Run install script and enter drive and password when prompted  
`./install`
 5. **Only for auto-mounted drives** Unmount your drive  
`sudo umount /dev/$IDK_WHATEVER_DRIVE_YOU_HAVE_MOUNTED`
 6. Plug into powered-off device and boot to it  
> Key to change boot device could be `ESC`, `DEL`, `F1-12`, or some other key. They really need to standardize this stuff  
You should now be booted into cscOS