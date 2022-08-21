# Systemd Service Files
If you want to run a script or do anything else on startup, systemd service files are optimal. To do this, you should:
 1. Create a file in `airootfs/usr/lib/systemd/system`
   - Title it $FNAME.service
 2. To enable the file, symlink the location it'll be at once you build the image: `ln -s /usr/lib/systemd/system/$FNAME.service airootfs/etc/systemd/system/multi-user.target.wants/`
   - it links to /usr/lib/systemd/system/$FNAME.service on the iso, not your computer
 3. Give the script you execute, not the service file, 755 permissions in `profiledef.sh`

Should work if you do this