MKS Robin Nano firmware build and transcoding and update it Tutorial.
## Build
- Download this firmware
- Open workspace. "File -> Open -> Workspace" 
![Open workspace](https://github.com/makerbase-mks/MKS-Robin-Nano-Firmware/blob/Nano-firmware-v2.x.x/Picture/1-Open-Workspace.png)
- Build firmware. "Project -> Build All",Build done, MKS-Robin-Nano-Firmware\EWARM\mksRobinNano\Exe the path will generate a ***.bin file 
![Build project](https://github.com/makerbase-mks/MKS-Robin-Nano-Firmware/blob/Nano-firmware-v2.x.x/Picture/2-Build.png)
- Build done and will have Robin_nano35.bin file
![Build done](https://github.com/makerbase-mks/MKS-Robin-Nano-Firmware/blob/Nano-firmware-v2.x.x/Picture/3-bin.png)
So far, the compilation phase is complete. 

## Use binEncode software transcoding
- Since MKS's BootLoader originally had a transcoding function, in order to be compatible with historical issues, you need to use this tool to transcode bin files after compiling the source code.
[Download binEncode](https://raw.githubusercontent.com/makerbase-mks/Software/master/binEncode/binEncode_setup.zip)
- Transcoding
![Transcoding](https://github.com/makerbase-mks/MKS-Robin-Nano-Firmware/blob/Nano-firmware-v2.x.x/Picture/4-Transcoding.png)
## Update firmware
- Copy Robin_nano.bin file to TF card,insert board and reset or repower on, update firmware
![Update firmware](https://github.com/makerbase-mks/MKS-Robin-Nano-Firmware/blob/Nano-firmware-v2.x.x/Picture/5-Update.png)


