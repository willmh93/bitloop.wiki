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
