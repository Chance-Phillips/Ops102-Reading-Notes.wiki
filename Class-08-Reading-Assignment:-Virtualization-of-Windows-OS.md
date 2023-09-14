Virtualization is a vital aspect for this course and for the cyber community as a whole. It provides legitimately endless possibilities in areas that were previously extremely tedious. It offers software engineers a space to attempt to run new code without having to worry about any negative effects or bugs. It gives cybersecurity specialists a cyber range to both practice penetration testing, as well as the opportunity to see exactly how different forms of malware operate and to get practice on identifying potential hackers. The ability to understand and create out own ISO's will be invaluable in the realm of virtualization because it opens up the ability to custom make our own cyber ranges with the specific things we need.

1. What is an ISO File?
    * An ISO file is a full copy of a file that would be stored on some type of disk. This file is broken down into its component parts and stored in a single location. Then it can be put together to recreate the original information.

1. How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
    * Most modern operating systems come installed with software that can burn an ISO file. This software takes all of the broken-down components in the ISO and burns them in order onto the disk or removable media that you are trying to use. If an operating system does not have this capability inherently, then you can download a third-party software that is capable of preforming the task.

1. How do you create an ISO file?
    *  If you use Windows you will most likely have to download a third-party software capable of creating ISO files. After that, you can follow the software's instructions. You will have to select the drive that you have the files you intend to use to create the ISO, then chose a place to store your soon to be ISO. After that insert your device into the drive you chose and let the program do it's work. If you use Mac then you can do this from Disk Utility. Here you create a CDR image that can then be converted to an ISO with the command hdiutil convert /path/originalimage.cdr -format UDTO -o /path/convertedimage.iso  In Linux the terminal command to use is sudo dd if=/dev/dvd of=/path/image.iso

1. How do you mount an ISO file?
    * A disc emulator is required to mount an ISO file. There are plenty of easily sourced emulators available. After installing one, assign a drive letter for the ISO file. If you're using Windows 10 or later, the OS is capable of doing this itself. Just right-click and choose the mount option.

## Things I would like to know more about:
    * Why are some OS's able to create and mount ISO's and others aren't? If the technology is already out there, what reasons would cause a developer to leave it out of their OS?