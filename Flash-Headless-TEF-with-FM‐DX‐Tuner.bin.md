# Step-by-step guide to flashing a Headless TEF with STM32CubeProgrammer 
<br>

>Warning! Use this guide at your own risk. I am not an expert, but I will share how I did it. I have flashed 1 Headless TEF and 4 Headless TEF Lite with this method myself. But I do not guarantee that it will work for you.

<br><br><br>
## Put the Headless TEF into boot mode: 
### First-time flashing

If your Headless TEF does not already have the firmware FM-DX-Tuner firmware, then you must short the BOOT pin to 3.3 V and connect the device via USB.<br>
Then proceed with installation using STM32CubeProgrammer.
<br><br>
### If FM-DX-Tuner firmware is already installed

You can enter boot mode without opening the device by following these steps:
1. Download tef-bootloader by kkonradpl from [here](https://github.com/kkonradpl/tef-bootloader/releases/download/v1.0/tef-bootloader.exe) 
2. Create a new folder, for example "C:\tef_bootloader" and place tef-bootloader.exe inside it. 
3. Open CMD and navigate to that folder, e.g.: `cd C:\tef_bootloader` Then run: `tef-bootloader.exe COM5`.<br>
**Replace COM5 with the COM port assigned to your headless device.*
<br>
If everything is successful, you will see a confirmation message in the console:

```
Microsoft Windows [Version 10.0.26100.6584]
(c) Microsoft Corporation. Med enerett.

C:\Users\janov>cd C:\tef_bootloader

C:\tef_bootloader>tef-bootloader.exe COM5
Switching tuner (COM5) into bootloader mode...
Sending magic sequence (1 of 5)
Sending magic sequence (2 of 5)
Sending magic sequence (3 of 5)
Sending magic sequence (4 of 5)
Sending magic sequence (5 of 5)
Tuner has been sucessfully switched into bootloader mode

C:\tef_bootloader>
```

Now proceed with installation using STM32CubeProgrammer.
<br><br>
## Flash firmware FM-DX-Tuner.bin with STM32CubeProgrammer

1. Download and install STM32CubeProgrammer from [here](https://www.st.com/en/development-tools/stm32cubeprog.html)
2. Download FM-DX-Tuner.bin from [here](https://odx.fmdx.no/downloads/download.php?token=c290770c7fa21c5382c77f03f26757ba)
 >*Latest modded version of [FM-DX-Tuner](https://github.com/kkonradpl/FM-DX-Tuner) (03.10.2026) by kkonradpl.
3. Run STM32CubeProgrammer and you will see this:
<img width="900" height="500" alt="bilde" src="https://github.com/user-attachments/assets/66565069-f6dc-4f3b-adf4-b93abbecad04" />
<br><br>
4. Click on the open file tab and choose the downloaded file FM-DX-Tuner.bin:
<img width="900" height="500" alt="bilde" src="https://github.com/user-attachments/assets/76b128ec-7708-44c2-9041-bd04c42e024d" />
<br><br>
5. Click on UART dropdown and choose USB, Choose port: e.g: USB1 like in my case.
<img width="900" height="500" alt="bilde" src="https://github.com/user-attachments/assets/840b3e11-6083-436f-a3c6-1cb2db05a414" />
<br><br>
6. Click connect and in FM-DX-Tuner.bin tab, click on the download button:
<img width="900" height="500" alt="bilde" src="https://github.com/user-attachments/assets/63ae54bd-ca58-474b-a105-e75ef28433d0" />
<br><br><br>
7. When it is finished flashing, press disconnect, then reconnect the USB cable to your Headless TEF. You can now use the tuner with the option for BW in AM mode.




