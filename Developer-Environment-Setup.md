# Developer Environment Setup

This document explains how to set up the development environment for working on the **Productiv** application.

## Technology Stack

The application uses the following technologies:

* **React Native + Expo** — Mobile frontend
* **Node.js** — Backend services
* **Docker** — Local infrastructure
* **Python + Java** — Utility scripts and tooling
* **VS Code** — Primary IDE

Follow the steps below in order.

---

# 1. Homebrew (Mac Package Manager)

**Description**
Homebrew is the package manager used on macOS to install developer tools from the terminal.

## Mac / Linux

Install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify installation:

```bash
brew --version
```

## Windows

Windows does not use Homebrew. Install tools individually using the instructions below or optionally use Chocolatey.

---

# 2. Git

**Description**
Version control system used to manage code changes and collaborate with other developers.

## Mac / Linux

Install with Homebrew:

```bash
brew install git
```

Verify installation:

```bash
git --version
```

## Windows

Download and install:

[https://git-scm.com/download/win](https://git-scm.com/download/win)

Verify installation:

```bash
git --version
```

---

# 3. iTerm2 (Mac Terminal)

**Description**
Enhanced terminal application used for running development commands.

## Mac / Linux

Install via Homebrew:

```bash
brew install --cask iterm2
```

Alternatively download directly:

[https://iterm2.com/](https://iterm2.com)

## Windows

Use Windows Terminal:

[https://aka.ms/terminal](https://aka.ms/terminal)

---

# 4. Visual Studio Code

**Description**
Primary IDE used to write and edit code for the project.

## Mac / Linux

Install via Homebrew:

```bash
brew install --cask visual-studio-code
```

After installing, enable the `code` command in the terminal.

Open VS Code and press:

```
Cmd + Shift + P
```

Search for:

```
Shell Command: Install 'code' command in PATH
```

Verify installation:

```bash
code --version
```

## Windows

Download installer:

[https://code.visualstudio.com/](https://code.visualstudio.com/)

Verify installation:

```bash
code --version
```

---

# 5. Node.js (via NVM)

**Description**
Node.js is required to run the backend services and the Expo development server.

We use **NVM (Node Version Manager)** to manage Node versions.

## Mac / Linux

Install NVM:

```bash
brew install nvm
```

Create the NVM directory:

```bash
mkdir ~/.nvm
```

Add the following to your shell configuration (`~/.zshrc` or `~/.bashrc`):

```bash
export NVM_DIR="$HOME/.nvm"
source $(brew --prefix nvm)/nvm.sh
```

Restart the terminal.

Install Node:

```bash
nvm install --lts
nvm use --lts
```

Verify installation:

```bash
node -v
npm -v
```

## Windows

Install NVM for Windows:

[https://github.com/coreybutler/nvm-windows](https://github.com/coreybutler/nvm-windows)

Then run:

```
nvm install latest
nvm use latest
```

Verify installation:

```
node -v
```

---

# 6. Expo CLI

**Description**
Expo CLI is used to run and manage the React Native mobile application.

## Mac / Linux / Windows

Install globally:

```bash
npm install -g expo-cli
```

Verify installation:

```bash
expo --version
```

Run Expo projects with:

```bash
npx expo start
```

---

# 7. Xcode (iOS Simulator)

**Description**
Xcode provides the iOS simulator required to run the mobile application locally on macOS.

## Mac

Install Xcode from the **Mac App Store**.

After installation run:

```bash
xcode-select --install
```

This installs required developer tools.

## Windows

iOS development is not supported directly on Windows. Use a physical device with Expo Go instead.

---

# 8. Python (via Pyenv)

**Description**
Python is used for scripts and tooling in the repository.

## Mac / Linux

Install pyenv:

```bash
brew install pyenv
```

Install Python:

```bash
pyenv install 3.12
pyenv global 3.12
```

Add to your shell configuration:

```bash
eval "$(pyenv init -)"
```

Verify installation:

```bash
python --version
```

## Windows

Download Python:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

Verify installation:

```
python --version
```

---

# 9. Java (via SDKMAN)

**Description**
Java may be required for Android tooling and future backend services.

## Mac / Linux

Install SDKMAN:

```bash
curl -s "https://get.sdkman.io" | bash
```

Initialize SDKMAN:

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Install Java:

```bash
sdk install java 21-tem
```

Verify installation:

```bash
java -version
```

## Windows

Download Java JDK:

[https://adoptium.net/](https://adoptium.net)

Verify installation:

```
java -version
```

---

# 10. Docker

**Description**
Docker allows running services such as databases locally using containers.

## Mac / Linux

Install via Homebrew:

```bash
brew install --cask docker
```

Open Docker Desktop once to complete setup.

Verify installation:

```bash
docker --version
```

## Windows

Download Docker Desktop:

[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

Verify installation:

```
docker --version
```

---

# 11. Recommended VS Code Extensions

**Description**
Extensions that improve productivity when working on the project.

Recommended extensions:

* ESLint
* Prettier
* React Native Tools
* Docker
* GitLens
* Error Lens
* Path Intellisense
* Python
* Java Extension Pack

Optional terminal install:

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension msjsdiag.vscode-react-native
code --install-extension ms-azuretools.vscode-docker
```

---

# 12. Expo Go (Run the App on a Physical Device)

**Description**
Expo Go allows developers to run the React Native application directly on their phone without building a native binary.

## Install Expo Go

### iOS

[https://apps.apple.com/us/app/expo-go/id982107779](https://apps.apple.com/us/app/expo-go/id982107779)

### Android

[https://play.google.com/store/apps/details?id=host.exp.exponent](https://play.google.com/store/apps/details?id=host.exp.exponent)

---

# Running the App on Your Phone

Start the development server from the project root:

```bash
npx expo start
```

A QR code will appear in the terminal.

1. Open **Expo Go** on your phone.
2. Tap **Scan QR Code**.
3. Scan the QR code displayed in the terminal.

The application will launch on your device.

---

# Notes

* Your phone and computer must be on the **same WiFi network**.
* If connection issues occur, switch the Expo connection mode to:

```
LAN
or
Tunnel
```

Tunnel mode works best if local networking fails.

---

# 13. Verify Development Environment

Verify that all tools are installed correctly:

```bash
node -v
npm -v
python --version
java -version
docker --version
git --version
```

Then install project dependencies and start the app:

```bash
npm install
npx expo start
```

The mobile application should now launch in:

* iOS Simulator
* Android Emulator
* Expo Go on your phone

---

# Next Step

After completing environment setup, see the **GitHub Workflow** guide to learn how to:

* Set up GitHub SSH authentication
* Clone the repository
* Create branches
* Commit changes
* Open pull requests