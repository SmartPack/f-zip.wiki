**F-zip: Universal recovery flashable zip generator for Linux & android** by sunilpaulmathew@xda-developers.com

**What is F-zip about?**
"F-zip is a universal shell script designed to make recovery flashable zip files with a few simple steps“

**For those it is helpful?**
Anyone (devs/newbies) who has something (boot.img/appxxx.apk/libxxx.so/bootanimation.zip) to flash and do not want to do all the work to make a recovery zip manually

**Where it works?**
It will works on any Linux and Linux based operating systems including android. The Linux system might be native or with in a virtual box or even the bash inside Windows 10.

**How-to-use?**

1. clone or download this [repo](https://github.com/SmartPack/f-zip) into your Linux PC or Android device.

2. copy "boot.img", if any, into the root folder. **Caution**: This feature is by default optimized for Samsung Galaxy S5 (kltexxx). Proper modification in the “fzip.sh” (_line# 30_) will be required for other devices. Don’t worry, you can easily find such details from any other working ROM/Kernel zip.

3. copy the app folder(s) in to "_/system/priv-app/_" or/and "_system/app/_". You may also copy the “_.apk_” file(s) directly to “_/system/app/_” or/and “_/system/priv-app/_” (without folder) if your app/ROM supports to do so.
 
4. copy library (typically “_.so_”) file(s), if any, into “_/system/lib/_”

5. copy framework (typically “_.jar_”) file(s), if any, into “_/system/framework/_”

6. copy framework-res.apk, if any, into “_/system/framework/_”

7. copy bootanimation.zip (only for aosp ROMs) file, if any, into “_/system/media/_”

8. modify fzip.sh accordingly (please see instructions)

9. open terminal and **cd** to the root folder of f-zip 

10. run "_. fzip.sh_" (in Linux) or “_sh fzip.sh_” (in android).

11. The recovery flashable zip file will be generated in the root folder

**[How-to-modify shell script?](https://github.com/SmartPack/f-zip/wiki/How-to-modify)**