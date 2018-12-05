## Install Dependencies 

### Install the Alexa Presentation Library (APL) HTML Renderer 
Download and build...

### Install the Alexa Voice Service (AVS) C++ Device SDK
Download and compile...

### Install External Dependencies

 Install the Asio, websocketpp, and OpenSSL libraries. 

#### MacOS

<details open><summary>Example</summary>
<p>

```
# Install Asio
brew install asio
 
# In your /workspace directory download and extract websocketpp
wget https://github.com/zaphoyd/websocketpp/archive/0.8.1.tar.gz -O websocketpp-0.8.1.tar.gz
tar -xvzf websocketpp-0.8.1.tar.gz
 
# Install OpenSSL
brew install openssl
```
</p>
</details>

#### Raspberry Pi

#### Ubuntu

<details open><summary>Example</summary>
<p>

```
# Install Asio
sudo apt-get install libasio-dev --no-install-recommends
 
# In your /workspace directory download and extract websocketpp
wget https://github.com/zaphoyd/websocketpp/archive/0.8.1.tar.gz -O websocketpp-0.8.1.tar.gz
tar -xvzf websocketpp-0.8.1.tar.gz
 
# Install OpenSSL
brew install openssl
```
</p>
</details>

## Download the SDK

```
mkdir -p /workspace/alexaClientSDK
cd /workspace/alexaClientSDK
repo init -u ssh://git-codecommit.us-west-2.amazonaws.com/v1/repos/AlexaClientSDK-Manifest
repo sync
cd AlexaClientSDK
 
git checkout mmsdk-1.10
```
## Setup Security Certificates

## Build