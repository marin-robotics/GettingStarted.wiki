# Installing PROS platform

see: https://pros.cs.purdue.edu/v5/getting-started/#installing-pros

## MacOS on Apple Silicon

Install homebrew if not installed:
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Register the PROS homebrew repo and install:
```sh
brew tap osx-cross/arm && brew install arm-gcc-bin
brew tap purduesigbots/pros
# if using PROS editor instead of vscode editor:
brew install --cask pros-editor 
# if using Vex vision sensor:
brew install vcs-vision
```

Install the CLI (not sure if already installed by Homebrew):
```sh
python3 -m pip install pros-cli
```

# Installing VSCode PROS Extension
Install the VSCode extension:
```sh
https://marketplace.visualstudio.com/items?itemName=sigbots.pros
```


