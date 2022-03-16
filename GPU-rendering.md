When Android Emulator failed using OpenGL ES and suggest GPU rendering. Its needs to run from command-line initially. 

The **emulator** application is located in the **SDK location/emulator/**

* Run emulator basic

```
cd C:\Users\ACER\AppData\Local\Android\Sdk\emulator\
.\emulator.exe --list-avds
.\emulator.exe -avd Pixel_2_API_30
```

* Run using GPU 
```
.\emulator.exe -avd Pixel_2_API_30 -gpu swiftshader_indirect
```

* Once the emulator runs, Go to its setting (**Extended Control**) --> Settings --> Advance
* Select **swiftshader** then restart emulator.
* Done

<br><br><br><br>