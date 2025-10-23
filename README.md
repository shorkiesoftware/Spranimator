# Spranimator
A **SPR**ite **ANIMATOR** for Windows. Upload a sprite sheet as a PNG image, select the sprites for each frame, and preview the animation in real time. 

#
![alt text](screenshot.png "Screenshot")

# Dependencies
* Microsoft Visual C++
* *user32.lib*, *d2d1.lib*, *dwrite.lib*, *ole32.lib*, and *comdlg32.lib*

# How to Build
Run *build.bat* to compile. You must have your environment variables set up to execute the MSVC compiler from the command line. Either run the *vcvars64.bat* script (most likely located in C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build) prior to running the *build.bat*, or run *build.bat* from the *x64 Native Tools Command Prompt for VS 2022* terminal (most likely located in C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2022\Visual Studio Tools\VC).
