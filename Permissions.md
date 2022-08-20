# Permissions
By default, all archiso files are given `644` permissions. This means that files aren't made executable by default. To change this, add `["$PATH_TO_FILE"]="$PERMISSIONS"` to the `file_permissions=()` section of `profiledef.sh` .If you want a script to be executable, you need to have `$PERMISSIONS` = `0:0:755`, or some equivalent that allows for it to be executable. You need to do this to scripts that you want to be executable and run by default.  
  
Any `.desktop` files need to be made executable for them to run on double click first time