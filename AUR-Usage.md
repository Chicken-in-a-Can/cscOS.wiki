# AUR Usage

To use AUR packages such as yay in your image, you have to create a custom repository. In cscOS' `build` script, you can add elements to the `aur_packages` array to put additional packages in your repo. To do this stuff manually, you have to:
 - make a directory
   - `mkdir custom_repo`
 - move into the directory
   - `cd custom_drepo`
 - clone what packages you want
   - `git clone https://aur.archlinux.org/$PACKAGE_NAME_1`
   - `git clone https://aur.archlinux.org/$PACKAGE_NAME_2`
 - make the packages
   - `cd $PACKAGE_NAME_1 && makepkg && cd ..`
   - `cd $PACKAGE_NAME_2 && makepkg && cd ..`
 - move the .zst file to your repo directory
   - `mv $PACKAGE_NAME_1/$PACKAGE_NAME_1-*.zst .`
   - `mv $PACKAGE_NAME_2/$PACKAGE_NAME_2-*.zst .`
 - **OPTIONAL** clean up directories that you moved the .zst files from
   - `rm -rf $PACKAGE_NAME_1 $PACKAGE_NAME_2`
 - Create custom database
   - `repo-add custom.db.tar.gz $PACKAGE_NAME_1-*.zst $PACKAGE_NAME_2-*.zst`
 - Make sure following lines are like this and uncommented at bottom of `pacman.conf` file
   - `[custom]  
SigLevel = Optional TrustAll  
Server = file://path_to_custom_repo_include_additional_/_at_start`  
 - Add packages to `packages.x86_64`
   - `echo "$PACKAGE_NAME_1" >> packages.x86_64`
   - `echo "$PACKAGE_NAME_2" >> packages.x86_64`

Now whenever you create your image, the AUR packages you added will be available