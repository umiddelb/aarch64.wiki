# Fetch the Armbian install image for the Pine64

    wget https://dl.armbian.com/pine64/Ubuntu_xenial_dev.7z

# Write the Ambian Xenial install image on your µSD card:
    
    sudo apt install p7zip
    7z e Ubuntu_xenial_dev.7z -so Armbian*.img | pv | sudo dd of=/dev/<SD card device>
    sync; sync

At this time you might want to verify the install media, especially if the Pine64 refuses to boot afterwards. Please try [Etcher](https://etcher.io/) then.  

# After having booted Armbian the first time, finish locale configuration

     
