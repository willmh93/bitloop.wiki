* [Windows Guide](https://github.com/willmh93/bitloop/wiki/Build-library-%26-examples-from-source-%28Windows%29/_edit#windows)
* [Linux Guide](https://github.com/willmh93/bitloop/wiki/Build-library-%26-examples-from-source-%28Windows%29/_edit#linux)

# Windows

## Clone
    cd c:\dev\cpp\lib\bitloop
    git clone https://github.com/willmh93/bitloop.git
    cd bitloop
    scripts\bootstrap.bat

## Umbrella Build (library + examples)
### via Visual Studio
`Right click "examples" folder` ⇒ `"Open with Visual Studio"`

### via Native Tools Command Prompt for VS 2022
    cd c:\dev\cpp\lib\bitloop
    cmake --preset ninja-debug
    cmake --build --preset ninja-debug
    framework/build/ninja-debug/examples.exe

# Linux

### Clone
    sudo apt update && sudo apt install -y git
    git clone https://github.com/willmh93/bitloop.git
    cd bitloop

### Bootstrap
    bash scripts/bootstrap.sh
    source ~/.bashrc

### Umbrella Build (library + examples)
    cmake --preset ninja-debug
    cmake --build --preset ninja-debug
    framework/build/ninja-debug/examples/examples

# Emscripten