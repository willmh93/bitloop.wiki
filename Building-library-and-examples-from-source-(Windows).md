### Clone
    cd c:\dev\cpp\lib\bitloop
    git clone https://github.com/willmh93/bitloop.git
    cd bitloop
    scripts\bootstrap.bat

### Umbrella Build (library + examples) via Visual Studio
`Right click "examples" folder` ⇒ `"Open with Visual Studio"`


### Build and run examples via [Native Tools Command Prompt for VS 2022]
    cd c:\dev\cpp\lib\bitloop
    cmake --preset ninja-debug
    cmake --build --preset ninja-debug
    framework/build/ninja-debug/examples.exe