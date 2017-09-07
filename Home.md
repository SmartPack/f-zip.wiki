**F-zip: Universal recovery flashable zip generator for Linux & android** by sunilpaulmathew@xda-developers.com

**What is F-zip about?**
"F-zip is a universal shell script designed to make recovery flashable zip files with a few simple steps“

**For those it is helpful?**
Anyone (devs/newbies) who has something (boot.img/appxxx.apk/libxxx.so/bootanimation.zip) to flash and do not want to do all the work to make a recovery zip manually

**Where it works?**
It will works on any Linux and Linux based operating systems including android. The Linux system might be native or with in a virtual box or even the bash inside Windows 10.

**How-to-use?**
1. clone or download this repo into your Linux PC or Android device.
2. copy the app folder in to "_/system/priv-app_" or/and "_/system/app_". You may also copy any number of “_.apk_” files directly to “_/system/app_” or/and “_/system/priv-app_” (without folder) if your app/ROM supports to do so. 
3. copy library (typically “_.so_”) files if any into _/system/lib/_
4. copy framework (typically “_.jar_”) files if any into _/system/framework/_ 
5. copy "_boot.img_" into the root folder (this feature is presently available for Samsung Galaxy S5 (klte) and devices that follows a similar partition structure and naming). Proper editing of “_META-INF/com/google/android/updater-script_“ (line#11) will be required for other devices with a different boot partition name. Don’t worry, you can easily find such details from any other working ROM/Kernel zip.
6. modify fzip.sh accordingly (please see below instructions)
7. open terminal and _cd_ to the root folder of f-zip 
8. run "_. fzip.sh_" (in Linux) or “_sh fzip.sh_” (in android).
9. The recovery flashable zip file will be generated in the root folder

**[How-to-modify shell script?](https://github.com/SmartPack/f-zip/wiki/How-to-modify)**