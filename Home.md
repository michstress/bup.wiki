This script is intended to be called in regular time intervals (automated) in order to organize automated backups

By utilizing this script your data should be safe against:
- HDD failure: A backup on external HDD + data on usb device will recover your complete data.
- Pyhsical harm to your apartment(fire/burglary) or Malicious blackmail encryption: The initial backup is stored on backup device, the differential is encrypted in the cloud.
- Data capturing (The data send to the cloud is encrypted)
Recovery:
- Minimalisitc time machine: Depending on the size you allow you incremental backup to grow, you can instantly look at past version by Browsing the incremental backup dir
- On HDD Crash you will need to retrieve the HDD with initial backup, copy it to new HDD, plus use the USB Stick to apply all changes
- On apartment lost, you will need to retrieve the HDD with initial backup, copy it to new HDD, retrieve incremetnal backups from cloud, decrypt it and apply to new HDD copy

My setup:
    _______________________________
    | NAS                          |
    | +- MyData 1TB                |   (optional)
    | +- CloudSync 100GB           |  _____|_______
    | +- IncBackups 500GB          |__| USB-Stick |   
    | +- targz (local or on usb) => __  100GB     |
    |______________________________|  |___________|      __     __   ____
    _________________                                  _/  \___/  \_/    \
    | Backup HDD at |                                 /   Cloud Drive____/
    | friends place |                                 \___ 100GB ____/
    | (1TB)         |                                    \______/
    |_______________|
    
This is the most low cost setup I could think of which still ensures no data get's lost.
You can have a more easy backup solution if you invest in more cloud space and or a friends place,
and buy a NAS, which does rsync regularily, capturing data from your place.
Anyhow, back to this solution:

1. There is a harddrive, which holds the data to be back upped (NAS/MyData)
2. There is an incremental backup folder available which can be utilized for storing the backup data (NAS/IncBackups)
    - The space in the incremental backup folder will need to hold all backup data (which can be reduced by defining an exclude list)
      ( I typically exclude non personal movie files directories, download folders, temp folders, the backup folder! )
    - the space on the incremental backup folder needs to be large enough to hold space for differential backups
3. (optional) There is a usb-like-folder which holds the compressed differntial backup data.
   Main reason is, that if the cloud is down, you still have a place where your data is located :)
4. There is a syncFolder available (this one is within my 1.5TB available for backup). The folder holds the encrpyted data
   of differential backups. I have about 100GB google drive cloud space, which is used to auto sync data (by other means
   than this script).
5. One more harddrive to hold the initial (none differential) backup (In my case a 1TB usb device), which is then 
   transitioned to a friends home.

