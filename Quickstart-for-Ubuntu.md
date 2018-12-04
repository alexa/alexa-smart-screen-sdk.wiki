This page shows how to install the Alexa Smart Screen and TV Device SDK, initialize it, and interact with Alexa.

## Prerequisites

* Make sure that you are using Ubuntu 16.04 or greater
* Make sure that your system [meets these general requirements]()

### 1. Download and build the Alexa Voice Service Device SDK

The Smart Screen and TV Device SDK is a collection of libraries and components to use with the [Alexa Voice Service (AVS) Device SDK]((https://github.com/alexa/avs-device-sdk/wiki)). You 

**Download**

**Build**

### 2. Download and build the Alexa Presentation Language (APL) HTML renderer 

The [APL](https://developer.amazon.com/docs/alexa-presentation-language/apl-overview.html) allows you to build skills with voice and visual experiences that apply conditional layouts and data binding. For more information, see 

**Download**

**Build**

### 3. Install additional dependencies

The sampleApp uses the asio and websocketpp libraries to support websockets, install with the following commands:



```
# Install ASIO
sudo apt-get install libasio-dev --no-install-recommends
 
# In your /workspace directory download and extract websocketpp
wget https://github.com/zaphoyd/websocketpp/archive/0.8.1.tar.gz -O websocketpp-0.8.1.tar.gz
tar -xvzf websocketpp-0.8.1.tar.gz
 
# Install OpenSSL
brew install openssl
```

## Download the Smart Screen and TV Device SDK

```
TODO: UPDATE WITH CORRECT CODE
mkdir -p /workspace/alexaClientSDK
cd /workspace/alexaClientSDK
repo init -u ssh://git-codecommit.us-west-2.amazonaws.com/v1/repos/AlexaClientSDK-Manifest
repo sync
cd AlexaClientSDK
 
git checkout mmsdk-1.10
```

## Configure security security certificates

<<TODO why do they need to configure security? What does this allow them to do? If they don't set up, what will happen? >>

1.2.3. Set-up security
Now it's required by default. If you don't want it - use -DDISABLE_WEBSOCKET_SSL=ON option during the build and use '?insecure=1' when opening GUI. Please note that option will fail the build in cases when non-debug build performed.

There are few steps required for configuring security:

Generate the certificates of: CA, server (SDK) and client (browser)
Configure CA as trusted.
Configure client to use client certificate.
Instruct browser to use client certificate.
1.2.3.1. Generate Certificates
Check subjects in ca_settings.cnf and generate.sh script and adjust them if required. Currently used values is for reference only.
Got to AlexaClientSDK/tools/Gui/certificates
Run generate.sh script (choose something simple for password when asked).
Adjust SampleApp config:
Set websocketCertificateAuthority, websocketCertificate and websocketPrivateKey path configuration in sampleApp part of SDK config
Also set websocketInterface and websocketPort settings (use default if don't want to do changes to JS).
The generated certificates are at ${SDK_DIR}/tools/Gui/certificates}

1.2.3.2. Configure CA as trusted and use client Certificates
1.2.3.2.2. Firefox Instructions (Tested on Ubuntu 16.04 with Firefox 62.0)
In Firefox go to Preferences
On the left panel choose Privacy & Security
Go to Security→Certificates section (Should be at the bottom) and click View Certificates
Under Your Certificates import client.p12.
Under Authorities, import ca.cert
1.2.3.2.3. Chrome Instructions (Ubuntu 16.04 with Chrome 69/Raspberry pi3 with Chromium)
This should be almost identical ti Firefox ones. Accessing https://localhost:8933/ can show HTTP Error 426, but you can ignore this error.

## Build the Alexa sample app

Note: You may need to adjust portaudio and websocketpp paths if they were not installed in /workspace

1. Build app

```
cd /workspace/alexaClientSDK
mkdir build
cd build
cmake -DENABLE_WEBSOCKET_SERVER=ON -DWEBSOCKETPP_INCLUDE_DIR=</path/to>/websocketpp-0.8.1 -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl -DGSTREAMER_MEDIA_PLAYER=ON -DCMAKE_BUILD_TYPE=DEBUG -DPORTAUDIO=ON -DPORTAUDIO_LIB_PATH=</path/to>/portaudio/lib/.libs/libportaudio.a -DPORTAUDIO_INCLUDE_DIR=</path/to>/portaudio/include/ ../AlexaClientSDK
make
```

2. Buid front end (TODO what does this actually mean?, Is there a better way to phrase this?

```
cd /workspace/alexaClientSDK/AlexaClientSDK/GUI/js
# In the package.json file replace ApmlRenderer to point to the umd directory that was created in the ApmlRenderer package in the previous build step.
# If you running into issues with nm because of residual files left behind do rm -rf package-lock.json node_modules and start a fresh build.
npm install
npm run build
```
## Run

1. Run app
```
AlexaClientSDKConfig.json is generated from following the github page linked above, note: your device may not be whitelisted to receive APML, however you should still be able to use the frontend with the existing AVS templates.
```

2. Setup browser to use imported certificate
Launch SasmpleApp.
Open https://localhost:8933/ in browser, choose MMSDK_Client_Cert when asked, enter password and press "Always Allow"
Open AlexaClientSDK/GUI/js/dist/index.html as usual.
Enjoy secure channel in between GUI and AVS SDK.

3. Run the frontend

```
# add insecure=1 (after loading in the browser) if running without SSL
cd /workspace/alexaClientSDK/AlexaClientSDK/GUI/js
open ./dist/index.html
 
 
# For chrome - to run chrome in shell mode and extended memory debugging
# same comment here add/remove insecure=1
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --app="file:///workspace/alexaClientSDK/AlexaClientSDK/GUI/js/dist/index.html?insecure=1" --app-shell-host-window-size=500x400 --enable-precise-memory-info

```

## Interact with Alexa

This will open your default web browser, 

```
# add insecure=1 (after loading in the browser) if running without SSL
cd /workspace/alexaClientSDK/AlexaClientSDK/GUI/js
open ./dist/index.html
 

# For chrome - to run chrome in shell mode and extended memory debugging
# same comment here add/remove insecure=1
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --app="file:///workspace/alexaClientSDK/AlexaClientSDK/GUI/js/dist/index.html?insecure=1" --app-shell-host-window-size=500x400 --enable-precise-memory-info
```

This will display device chrome with a tap-to-talk button, click the tap to talk button and try the following utterances:

| Utterance | Template |
|-----------|----------|
| What is the weather? | WeatherTemplate |
| Who is Courtney Barnett? | BodyTemplate2 |
| Add 'buy cereal' to my todo list / Show me my todo list | ListTemplate1 |
| Play David Bowie on iHeart Radio | Render Player Info |
| What does petrichor mean? | BodyTemplate1 |
