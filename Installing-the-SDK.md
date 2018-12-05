This page contains instructions for choosing and maintaining a Cloud SDK installation.

## Installation options: 

You can use one of the following installation methods, depending on your needs: 

* **Running macOS?** Use [`apt-get`]() for the latest release in package format.
* **Running Raspberry Pi?** Use []() 
* **Running Ubuntu?** Use []() 

## System requirements

The Alexa Smart Screen and TV Device SDK runs on Ubuntu Linux, macOS, and Raspberry Pi. There may be additional requirements, depending on the operating system you are using. For example, if you are running macOS, the Python 2.7.x is required. 

| System | Requirements |
|--|--|
| macOS | Python 2.7.x, XCode |
| Ubuntu | Ubuntu Linux 16.04 LTS only |
| Raspberry Pi | Raspberry Pi 3 (recommended), or 2 |

## Dependencies

These are required dependencies, and must be installed and initialized:

* The Alexa Presentation Library (APL) HTML renderer
* The Alexa Voice Servicer (AVS) C++ Device SDK
* Some External Libraries

### Install Alexa Presentation Library (APL) HTML Renderer

**What is the Alexa Presentation Library (APL)?**

With the [Alexa Presentation Language (APL)](https://developer.amazon.com/docs/alexa-presentation-language/apl-overview.html), you can build skills with voice and visual experiences that apply conditional layouts and data binding. With APL, you can create skills with full-featured, responsive, and interactive screen displays, in a manner similar to how you can create Web pages with HTML, CSS, and JavaScript.

TODO: What is the APL HTML Renderer?

**What is the APL HTML Renderer?**

#### Download

```
cd /workspace
brazil ws create --name mmsdk --versionSet Mmsdk-runtime-html/development
cd mmsdk
brazil ws use -p Mmsdk-apml-htmlrenderer
```

#### Build

```
cd src/Mmsdk-apml-htmlrenderer
brazil-build
brazil-build umd-build
``` 
This will create a directory named **umd** under **src/Mmsdk-apml-htmlrenderer**. This will be used later while building the frontend.

### Install Alexa Voice Service (AVS) C++ Device SDK

The Alexa Voice Service (AVS) C++ Device SDK provides an interface for the Alexa Voice Service (AVS) that allows developers to add intelligent voice control to connected products.

You must download and install the [AVS C++ Device SDK](https://github.com/alexa/avs-device-sdk/wiki), the APL HTML renderer, and additional dependencies before you can use the Alexa Smart Screen and TV Device SDK.) on your system and initialize it before you can use the Alexa Smart Screen and TV Device SDK.

### Install External Libraries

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

## Download the Smart Screen and TV Device SDK 

```
mkdir -p /workspace/alexaClientSDK
cd /workspace/alexaClientSDK
repo init -u ssh://git-codecommit.us-west-2.amazonaws.com/v1/repos/AlexaClientSDK-Manifest
repo sync
cd AlexaClientSDK
 
git checkout mmsdk-1.10
```

## What's Next? 

* Read [Configuring Security Certificates]() to learn more about x.
* Read [Build Instructions]() to learn more about how to build the SDK.





