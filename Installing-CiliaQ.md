CiliaQ is a plugin for ImageJ and thus, it requires the installation of [ImageJ](https://imagej.net/Downloads) (tested on versions 1.51r, 1.51u, and 1.52i) or ideally, the ImageJ distribution [Fiji](https://imagej.net/Fiji/Downloads) (tested with Fiji including ImageJ version 1.51r) on your computer.

Once you have an instance of FIJI or ImageJ running on your computer, you can install CiliaQ. There are two ways for installing CiliaQ:
1. Via the update manager of FIJI / ImageJ2. To do this scroll down to heading 1. or click [here](https://github.com/hansenjn/CiliaQ/wiki/_new#1-installing-ciliaq-to-fiji--imagej2)
2. Manual installation in a pure ImageJ or if your FIJI / ImageJ2 cannot access the internet. To do this scroll down to heading 2. or click [here](https://github.com/hansenjn/CiliaQ/wiki/_new#2-installing-ciliaq-to-a-pure-imagej--installing-ciliaq-manually).

---

### 1. Installing CiliaQ to FIJI / ImageJ2
Since December 2022, CiliaQ can be simply installed through FIJIs update manager. This also ensures that you always get the latest CiliaQ release when you update your FIJI / ImageJ2. Pursue the installation as follows:

- Go to the menu entry Help > Update in your FIJI. 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484552-b4161f8d-e4e6-4513-8d20-a5f5f3791cf6.png" width=400>
</p>

- A dialog pops up that loads update site information - wait for it to complete.
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484622-704c0546-ae06-4858-8b0d-89be969f5770.png" width=300>
</p>

- When it completed it will automatically close and open the following dialog (note that if you haven't updated your FIJI for a long time here may be a lot of updates listed - this is no problem you can just update everything along with installing CiliaQ so just continue with the following descriptions).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484704-8786306c-7ce0-41d0-8967-167a7c461cbc.png" width=500>
</p>

- Press OK in the "Your ImageJ is up to date"-message (if the message is displayed)
- Click "Manage Update Sites". This will open another dialog, in which you need to check two boxes: First, the "3D ImageJ Suite" update site (to use Hysteresis thresholding in CiliaQ Preparator) and second, the "CiliaQ" update site (you find it by scrolling down). Afterwards, press "Close".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484009-451dd77a-9230-43a8-b2c7-65b366d3f71a.png" width=600>
   <br>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/205483986-55b00fc3-7d4c-45df-aa57-b0e75a3bbaa4.png" width=600>
</p>

- Now, in the original update dialog you will see new modules added for installation. Click "apply changes".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484826-7360717d-fa71-4c62-a78f-5795aba2d3a6.png" width=400>
</p>

- The installation process may take some time, depending on the download speed. 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484867-9fde698f-d0c1-4e77-a975-a75d14d66bf1.png" width=400>
</p>

- The installation process terminates with the following dialog:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484904-7c6cc745-28d9-449e-8c8d-8bae4bb064c7.png" width=400>
</p>

- Close FIJI and restart FIJI. 

- You can now verify that the "3D Suite" and "CiliaQ" are installed. 
   - To check that the 3D suite is installed, verify that the menu entry Plugins > 3DSuite is available.
   - To check that CiliaQ is installed, verify that the menu entry Plugins > CiliaQ is available.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205485101-cb3d75d2-3111-416a-b1f6-5bef27e13840.png" width=450>
</p>

---

### 2. Installing CiliaQ to a pure ImageJ / installing CiliaQ manually
Use these installation instructions if ...
- you use a pure ImageJ, which does not include the update manager
- you cannot access the internet from your FIJI/ImageJ distribution
- you do not want to use the update manager

Perform the installation as follows (we also show this type of installing CiliaQ in a [video tutorial on YouTube](https://youtu.be/Dd2OI5pnf5w) - note, however, that the video is not fully up to date while the written guide is more up to date):
- Download the ImageJ plugins directly from the release pages of the individual repositories - Download the newest releases and download only the .jar files from these releases:
   - [CiliaQ_Preparator](https://github.com/hansenjn/CiliaQ_Preparator/releases)
   - [CiliaQ_Editor](https://github.com/hansenjn/CiliaQ_Editor/releases)
   - [CiliaQ](https://github.com/hansenjn/CiliaQ/releases)

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205485343-8ed2ed25-9813-48b5-8b01-cf2bb1e3a814.PNG" width=500>
</p>

- Launch ImageJ and install the plugins by drag and drop into the ImageJ window (red marked region in the screenshot below) 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/201358020-c3685947-b5d8-4127-88ec-ce9b4ddf0e56.png" width=500>
</p>

- Confirm the installations by pressing save in the upcoming dialog(s).
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205485382-7cdaec18-d4d6-4d09-82ec-99d4bd2d3fdd.png" width=300>
</p>

- Next, ImageJ requires to be restarted (close it and start it again)

- Some functions (Hysteresis thresholding, Canny3D) in CiliaQ_Preparator require additional installation of the ['3D ImageJ Suite'](https://imagej.net/plugins/3d-imagej-suite/) to your FIJI / ImageJ distribution. To install the 3D ImageJ Suite, do the following:
   - Download the core .jar and the plugin .jar file provided on [this webpage](https://mcib3d.frama.io/3d-suite-imagej/) from 3D ImageJ Suite's download section and install them to your FIJI / ImageJ by drag and drop into the FIJI / ImageJ window. 
   - *NOTE*: The webpage for download is external and has been changing over the last years. If the webpage looks awkward, check the ['3D ImageJ Suite'](https://imagej.net/plugins/3d-imagej-suite/) forum entry to see where the webpage has been moved.


- You can now verify that the "3D Suite" and "CiliaQ" are installed. 
   - To check that the 3D suite is installed, verify that the menu entry Plugins > 3DSuite is available.
   - To check that CiliaQ is installed, verify that the menu entry Plugins > CiliaQ is available.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205485101-cb3d75d2-3111-416a-b1f6-5bef27e13840.png" width=450>
</p>