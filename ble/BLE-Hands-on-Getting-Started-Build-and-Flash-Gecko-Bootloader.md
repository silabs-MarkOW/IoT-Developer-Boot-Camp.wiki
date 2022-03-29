In this exercise we use Simplicity Studio to build a Gecko Bootloader project and flash it to the device.  It will be useful to know the size of the flash on the device from the Using Commander execise.

In the Launcher perspective, select the WSTK and from the "EXAMPLE PROJECTS & DEMOS" tab, filter for Example Projects of Bootloader technology.  You should find a number of projects called "Internal Storage Bootloader (single image on XMb/XkB device).

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/launcher.png"> 
</div>  
</br>  

Click the "CREATE" button for the project with the appropriate flash size.  This will open a configuration dialog.  For our purposes the default settings are fine, click "FINISH" (1).

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/configuration.png"> 
</div>  
</br>  

A dialog will display the progess as the project is created.

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/create-progress.png"> 
</div>  
</br>  

Finally the Simplicity IDE perspective is opened with the newly created Gecko Bootloader project.  While the GBL has many configuration options, the defaults will be fine.  
If we need to build a First Stage Bootloader, it is necessary to add a Post-build step as detailed in Section 6, point 4 of [UG489](https://www.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf)

Select the project root in the Project Explorer panel (2).  Click the Build icon (3).

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/build-1.png"> 
</div>  
</br>  

A progress dialog will appear (4).  The build process can be seen in the console (5).

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/build-2.png"> 
</div>  
</br>  

Once the build hs successfully completed, a new folder will appear in the Project Explorer, Binaries.  Here we will see a difference between Series 1 and Series 2 devices, for Series 1 devices, if we added the Post-build step, there would also be a bootloader-storage-internal-...-combined.s37 file which contains both first and second stage bootloaders.

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/build-3.png"> 
</div>  
</br>  

Right click on one of the encoded images (.s37 or .hex) and select "Flash to Device..."

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/flash-1.png"> 
</div>  
</br>  

A dialog for the Flash Programmer will appear.  It should be noted that it is not necessary to click the "Erase" (6) button before clicking "Program" (7).  As the device is programmed any page to be written will be automatically erased.  The "Erase" button will erase all main flash which is sometimes useful, but given that a bootloader needs an application to load, and an application needs a bootloader, only use "Erase" when you really want to start from scratch.  Click "Program".

<div align="center">
  <img src="files/BLE-Hands-on-Getting-Started-Build-and-Flash-Gecko-Bootloader/flash-2.png"> 
</div>  
</br>  

A progress dialog will briefly appear.

The bootloader is now programmed to the device.  If you already have an application flashed to the device, it will will be executed by the new bootloader.  You could verify this with EFR Connect.
