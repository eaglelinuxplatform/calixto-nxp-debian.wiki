
# 1. Host System Requirements
> **Linux Kernel and Debian Versions Verified on Host Machine**

   | Debian | Linux Kernel | Host |
   | :--- | :--- | :--- |
   | Bookworm | 6.6.52 | `Ubuntu 20.04` |

> **Ensuring the git installed in host machine**

    sudo apt-get install git

> **Create work directory**

    mkdir -p calixto_workdir && cd calixto_workdir  

>[!Note]
>
>Select the required `LINUX-VERSION` variable from the table and use it in the repository clone commands. 

   | `LINUX-VERSION` |
   | :--- | 
   | 6.6.52 |
      

> **Clone Debian repository**

    git clone -b {LINUX-VERSION} https://github.com/eaglelinuxplatform/calixto-nxp-debian.git
>
    cd calixto-nxp-debian

> **Download the required Debian Filesystem**
   
* [Debian Bookworm](https://drive.google.com/file/d/1uU_TFH9gs0cJhEGYfYORN3V7fh2TWoBV/view?usp=drive_link)

> **Copy the Filesystem tarball to Target Image folder**

>[!Note]
>
>Select the required `TARGET-IMAGE` variable from the table and use it in the following commands. 

   | `TARGET-IMAGE` | Target |
   | :--- | :--- | 
   | imx93-versa_1GB | i.MX93-VERSA-SOM, 1GB RAM  |
   | imx93-versa_2GB | i.MX93-VERSA-SOM, 2GB RAM  |

    cd {TARGET-IMAGE}
>
    cp /home/${USER}/Downloads/rootfs.tar .



# 2. SD Card Preparation

>[!important]
Go to below link for SD Card setup. Follow step 1 and step 1.1. Afterwards, continue here

[SD Card Preparation Steps](https://github.com/eaglelinuxplatform/meta-calixto-nxp/wiki/Create-SD-Card-Steps)

# 3. Copying the bootloader image
> **Execute the following command to copy the U-Boot image to the SD/MMC card.**

>[!Note]
Make sure that the device node (/dev/sdx) is correct for the SD/MMC card. Otherwise, it may damage your operating system or data on your computer.

    sudo dd if=board.bin of=/dev/sdx bs=1k seek=32 conv=fsync

# 4. Copying the Kernel image and DTB file
 
> **Copy the prebuilt Kernel image**

    cp Image /media/${USER}/boot

> **Copy the prebuilt dtb**

    cp imx93-calixto-versa.dtb /media/${USER}/boot

> **Unmount boot partition from the Host Machine**

    sudo umount /media/${USER}/boot
>
    sync


# 5. Copying the root filesystem 

     sudo tar xvf rootfs.tar -C /media/${USER}/rootfs

>[!Note]
Copying the file system takes several minutes depending on the size of your rootfs.

> **Unmount boot partition from the Host Machine**

    sudo umount /media/${USER}/rootfs
>
    sync

# 6. Board power-up and Booting

> **Insert SD card on SD card connector and connect 12V DC power supply to J1 connector**

  Login Details - Serial 
  
   | `Username` | `Password` |
   | :--- | :--- | 
   | calixto_admin | calixto123  |
   | root | root  |
  
   | `Parameter` | `Value` |
   | :--- | :--- | 
   | `Baud rate` | 115200  |
   | `Data bits` | 8  |
   | `Parity` | None  |
   | `Stop bits` | 1  |
  
  Login Details - SSH 
  
   | `Username` | `Password` |
   | :--- | :--- | 
   | calixto_admin | calixto123  |
  
  Domain name: calixto-debian.local
