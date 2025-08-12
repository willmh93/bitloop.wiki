## Prerequisites

First, make sure bitloop is [cloned and bootstrapped](https://github.com/willmh93/bitloop/wiki/Build-library-&-examples-from-source-(Windows))

## Windows



## Linux

### Install emsdk
    sudo apt-get update && sudo apt-get install -y python3
    git clone https://github.com/emscripten-core/emsdk.git ~/emsdk
    ~/emsdk/emsdk install 3.1.64
    ~/emsdk/emsdk activate 3.1.64

### Set up env vars for the current shell
    echo "source ~/emsdk/emsdk_env.sh" >> ~/.bashrc
    source ~/emsdk/emsdk_env.sh

### Build & Run
    cmake --preset wasm32-release
    cmake --build --preset wasm32-release
    emrun framework/build/wasm32-release/examples.html --port 8000