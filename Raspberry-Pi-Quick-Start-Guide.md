This guide provides step-by-step instructions for setting up the Alexa Smart Screen SDK on a Raspberry Pi 3 Model B running [Raspbian Stretch with Desktop](https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-04-09/2019-04-08-raspbian-stretch.zip). The instructions on this page will guide you through obtaining the SDK, installing and building the SDK, and running the included sample app.

**Note**: If you receive any error messages as you perform the steps below, check the [Troubleshooting Guide](https://github.com/alexa/alexa-smart-screen-sdk/wiki/Troubleshooting-Guide), which addresses several common build errors.

## Required Hardware and Software

### Raspberry Pi 3 Model B
* CPU
  * Quad Core
  * 1.2 GHz
  * ARMv8 recommended (ARMv7 minimum)
* GPU
  * OpenGL ES 2.0
  * 1080p30 H.264/MPEG-4 AVC high-profile decoder (only necessary if the device is supposed to display video)
* Flash storage
  * 100MB available for Alexa
* RAM
  * 1 GB, 300 MB available for Alexa (100 MB when a running browser can be reused)

### Operating System
* **Raspbian Stretch With Desktop** - You'll need to download [Raspbian Stretch with Desktop](https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-04-09/2019-04-08-raspbian-stretch.zip) and [install it on your Raspberry Pi](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to successfully complete this procedure.
   **NOTE**: **Raspbian Buster** is not currently supported.  

### Browser
A browser built on the Webkit/Chromium-based web engine that supports the following features:
* ECMAScript 2015, ECMAScript 6 ([ES6](https://en.wikipedia.org/wiki/ECMAScript#6th_Edition_-_ECMAScript_2015))
* HTTP/2 ([RFC 7540](https://tools.ietf.org/html/rfc7540))
* HTML5 Webkit/Chromium-based web engine
* [WebSocket++](https://www.zaphoyd.com/websocketpp), [ASIO](http://think-async.com/Asio/index.html)

### Additional Required Hardware
* **Micro-USB power cable** for Raspberry Pi
* **Micro SD Card** (Minimum 16 GB, recommended 32 GB)
* **USB 2.0 Mini Microphone** - Raspberry Pi does not have a built-in microphone; to interact with Alexa you'll need an external one to plug in.
* **Earbuds** or **External Speaker** with 3.5mm audio cable
* **USB Keyboard & Mouse** 
* **HDMI Monitor**
* **Internet connection** - Ethernet or 2.4 GHZ WiFi

## Register an AVS device on the developer portal and create a security profile

Before you can download and install the AVS Device SDK and the Alexa Smart Screen SDK, you'll need to [register an AVS device and create a security profile](https://developer.amazon.com/docs/alexa-voice-service/register-a-product.html#). Upon completion, you'll download a config.json file that contains your client ID and client secret. These are used to retrieve access and refresh tokens to authorize your interactions with Alexa. Save the `config.json` file somewhere easily accessible, as you will need it in the steps below.

## Set up your environment

To set up your development environment on your Raspberry Pi:

1. Make sure you have Stretch:
```
    more /etc/os-release
```
You should see the following output:
```
    PRETTY_NAME="Raspbian GNU/Linux 9 (stretch)"
    NAME="Raspbian GNU/Linux"
    VERSION_ID="9"
    VERSION="9 (stretch)"
    VERSION_CODENAME=stretch
    ID=raspbian
    ID_LIKE=debian
    HOME_URL="http://www.raspbian.org/"
    SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
    BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```

2. Run the following command:
```
    sudo apt-get update
```

3. Create a directory structure for the SDKs and dependencies. Type the following commands to create the required directories:
```
    cd /home/pi
    mkdir sdk_folder
    cd sdk_folder
    mkdir sdk-build sdk-source third-party sdk-install db
```

4. You'll need to install some dependencies. The AVS Device SDK requires libraries to:
* Maintain an HTTP/2 connection with AVS
* Play Alexa TTS and music
* Record audio from the microphone
* Store records in a database

First, run:
```
    sudo apt-get -y install \
    git gcc cmake build-essential libsqlite3-dev libcurl4-openssl-dev libfaad-dev \
    libssl-dev libsoup2.4-dev libgcrypt20-dev libgstreamer-plugins-bad1.0-dev \
    gstreamer1.0-plugins-good libasound2-dev doxygen
```

Second, PortAudio is required to record microphone data. Run this command to install and configure PortAudio:
```
    cd /home/pi/sdk_folder/third-party
 
    wget -c http://www.portaudio.com/archives/pa_stable_v190600_20161030.tgz
    tar zxf pa_stable_v190600_20161030.tgz
 
    cd portaudio
    ./configure --without-jack
```

Once that command has completed, run `make`:
```
    cd /home/pi/sdk_folder/third-party/portaudio
    make
```

`commentjson` is required to parse comments in `AlexaClientSDKConfig.json`. Run this command to install `commentjson`:
```
    pip install commentjson
```

## Download and build the AVS Device SDK

1. Clone version 1.15 of the AVS Device SDK into the `sdk-source` folder as follows:
```
    cd /home/pi/sdk_folder/sdk-source
    
    git clone --single-branch --branch v1.15 git://github.com/alexa/avs-device-sdk.git
```

2. Configure a `cmake` command for the AVS Device SDK as follows. Ignore any warnings about missing `GTEST` libraries.

```
    cd /home/pi/sdk_folder/sdk-build
    
    cmake /home/pi/sdk_folder/sdk-source/avs-device-sdk \
    -DGSTREAMER_MEDIA_PLAYER=ON \
    -DPORTAUDIO=ON \
    -DPORTAUDIO_LIB_PATH=/home/pi/sdk_folder/third-party/portaudio/lib/.libs/libportaudio.a \
    -DPORTAUDIO_INCLUDE_DIR=/home/pi/sdk_folder/third-party/portaudio/include \
    -DCMAKE_BUILD_TYPE=DEBUG \
    -DCMAKE_INSTALL_PREFIX=/home/pi/sdk_folder/sdk-install
```

3. Run `make install` to build the AVS Device SDK. This will take around two hours. Ignore any warnings about things that will change in future GCC versions.
**Note**: You may be tempted to use a multi-threaded build, but we don't recommend this, because doing so can cause the Raspberry Pi to overheat or run out of memory.
```
    make install
```

## Generate a configuration file

1. Locate the `config.json` file that you downloaded when you registered your AVS device on the developer portal.

2. Copy it to your `Install` folder:
```
    cp {{download-location}}/config.json /home/pi/sdk_folder/sdk-source/avs-device-sdk/tools/Install
```

3. Run the following command to generate the configuration file. The default device serial number is `123456`. Be sure to use a unique value for each of the devices you're testing.
```
    cd /home/pi/sdk_folder/sdk-source/avs-device-sdk/tools/Install
    bash genConfig.sh config.json \
    {{device-serial-number}} \
    /home/pi/sdk_folder/db \
    /home/pi/sdk_folder/sdk-source/avs-device-sdk \
    /home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json
```

4. Open the configuration file (`/home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json`) in a text editor and add the following inside the first set of curly braces:
```
    "gstreamerMediaPlayer":{
     "audioSink":"alsasink"
    },
```

5. **IMPORTANT**: Create a backup copy of your `AlexaClientSDKConfig.json` file. Subsequent builds will reset the contents of this file.

## Test the microphone, record, and play functions

1. A fresh Raspbian Stretch image requires updates to the `~/.asoundrc` file before you can test the microphone. If there is no `~/.asoundrc` file, create an empty one. Open `~/.asoundrc` in a text editor, replace the contents with the following lines, and save the file:
```
    pcm.!default {
      type asym
      playback.pcm {
        type plug
        slave.pcm "hw:0,0"
      }
      capture.pcm {
        type plug
         slave.pcm "hw:1,0"
      }
    }
```

2. To ensure the microphone is capturing audio data, run this command:

```
    sudo apt-get install sox -y && rec test.wav
```

If everything works, you should see a message indicating that audio is recording. To exit, type Ctrl-C.


## Verify the AVS Device SDK build

1. To confirm that you have installed and configured the AVS Device SDK, run the AVS Device SDK sample app and try a few test Alexa commands:
```
    cd /home/pi/sdk_folder/sdk-build
    PA_ALSA_PLUGHW=1 ./SampleApp/src/SampleApp ./Integration/AlexaClientSDKConfig.json DEBUG9
```

2. Wait for the sample app to display a message like this:
```
    ##################################
    #       NOT YET AUTHORIZED       #
    ##################################
    ################################################################################################
    #       To authorize, browse to: 'https://amazon.com/us/code' and enter the code: {XXXX}       #
    ################################################################################################
```

3. Use a browser to navigate to the URL specified in the message from the sample app.

4. If requested to do so, authenticate using your Amazon user credentials.

5. Enter the code specified in the message from sample app.

6. Choose "Allow".

7. Wait for the sample app to report that it is authorized, and that Alexa is idle. It will look something like this:
```
    ###########################
    #       Authorized!       #
    ###########################
    ########################################
    #       Alexa is currently idle!       #
    ########################################
```

8. You can now test out the AVS Device SDK sample app with the enabled microphone on your laptop:
* Press **t + Enter** to ask Alexa a question. You do not need to include "Alexa" at the start of your question. For example, try, "What time is it?" or "How is the weather?"
* Press **q + Enter** to quit and exit the app.

## Download and build the APL Core Library

The Alexa Smart Screen SDK has two components: the APL Core Library and the SDK itself. You will need to build both of these components before you can run the Smart Screen SDK sample app.

To learn more about the APL Core Library, see [APL Core Library README](https://github.com/alexa/apl-core-library/blob/master/README.md).

To download and build the APL Core Library:

1. Download version 1.2 of the [APL Core Library](https://github.com/alexa/apl-core-library) as follows:
```
    cd /home/pi/sdk_folder
    mkdir apl-core-library
    cd apl-core-library
    git clone --single-branch --branch v1.2 git://github.com/alexa/apl-core-library.git
```

2. Create and enter a `build` directory, configure `cmake`, and build the APL Core Library as follows:
```
    cd /home/pi/sdk_folder/apl-core-library
    mkdir build
    cd build
    cmake ..
    make
```

## Install Alexa Smart Screen SDK dependencies   

The Alexa Smart Screen SDK depends on WebSocket++, ASIO, NodeJS, npm, and the dependencies of those libraries. The Alexa Smart Screen SDK client libraries are tested with the following versions of these dependencies:

| Dependency     | Minimum Version |
| :------------- | :------------- |
| [WebSocket++](https://github.com/zaphoyd/websocketpp) | -0.8.1 |
    | [asio](https://think-async.com/Asio/) | 1:1.10.6-3 |
        | [NodeJS](https://nodejs.org/en/download/) | 12 |

1. Install WebSocket++ as follows:
```
    cd /home/pi/sdk_folder/third-party
    wget https://github.com/zaphoyd/websocketpp/archive/0.8.1.tar.gz -O websocketpp-0.8.1.tar.gz
    tar -xvzf websocketpp-0.8.1.tar.gz
    sudo apt-get -y install libasio-dev --no-install-recommends
```

2. Install ASIO as follows:
```
    cd /home/pi/sdk_folder/third-party
    sudo apt-get -y install libasio-dev --no-install-recommends    
```

3. Install NodeJS 8 and npm 8 as follows:
```
    cd /home/pi/sdk_folder/third-party
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs
```

## Download and build the Alexa Smart Screen SDK

1. Download the Alexa Smart Screen SDK as follows:
```
    cd /home/pi/sdk_folder
    
    mkdir alexa-smart-screen-sdk
    cd alexa-smart-screen-sdk
    git clone git://github.com/alexa/alexa-smart-screen-sdk.git
```

2. Create a `build` folder for the Alexa Smart Screen SDK, for example:
```
    cd /home/pi/sdk_folder
    mkdir ss-build
    cd ss-build
```

3. Configure `cmake` as follows:
```
    cmake -DCMAKE_PREFIX_PATH=$HOME/sdk_folder/sdk-install \
    -DWEBSOCKETPP_INCLUDE_DIR=$HOME/sdk_folder/third-party/websocketpp-0.8.1 \
    -DDISABLE_WEBSOCKET_SSL=ON \
    -DGSTREAMER_MEDIA_PLAYER=ON \
    -DCMAKE_BUILD_TYPE=DEBUG \
    -DPORTAUDIO=ON -DPORTAUDIO_LIB_PATH=$HOME/sdk_folder/third-party/portaudio/lib/.libs/libportaudio.a \
    -DPORTAUDIO_INCLUDE_DIR=$HOME/sdk_folder/third-party/portaudio/include/ \
    -DAPL_CORE=ON \
    -DAPLCORE_INCLUDE_DIR=$HOME/sdk_folder/apl-core-library/aplcore/include \
    -DAPLCORE_LIB_DIR=$HOME/sdk_folder/apl-core-library/build/aplcore \
    -DYOGA_INCLUDE_DIR=$HOME/sdk_folder/apl-core-library/build/yoga-prefix/src/yoga \
    -DYOGA_LIB_DIR=$HOME/sdk_folder/apl-core-library/build/lib \
     ../alexa-smart-screen-sdk
```

4. Build the Alexa Smart Screen SDK as follows:
```
    make
```

## Test the Alexa Smart Screen SDK Sample App

1. Run the sample app as follows:
```
    cd /home/pi/sdk_folder/ss-build
    PA_ALSA_PLUGHW=1 ./modules/Alexa/SampleApp/src/SampleApp -C 
    /home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json -C
    /home/pi/sdk_folder/alexa-smart-screen-sdk/modules/GUI/config/SmartScreenSDKConfig.json -L INFO
```

If you receive any error messages at this step, check the [Alexa Smart Screen SDK Troubleshooting Guide](https://github.com/alexa/alexa-smart-screen-sdk/wiki/Troubleshooting-Guide), which addresses several common sample app execution errors. You can also try running the sample again, changing the verbosity level from `INFO` to `DEBUG9`.

2. The first time you run the sample app, you'll need to follow the instruction shown in the console to authorize Alexa with your account.

3. Open a Chrome or Firefox browser window on your Raspberry Pi.

4. In the browser, navigate to
```
    file:///home/pi/sdk_folder/ss-build/modules/GUI/index.html
```

5. Click the blue Alexa logo at the bottom of the browser window or press the `T` key on the keyboard. You'll see the status message "Listening...".

6. Try speaking to Alexa, using skills such as the following.
   **NOTE**: If you try more than one skill, be sure to exit each one by saying "Stop" or "Cancel" or "Quit" before trying the next one.
- What's the weather?
- Tell me a joke
- What does a corgi look like?
- Play Jeopardy
- Open Kayak
- Open Food Network

## Modify the Smart Screen SDK configuration file for your device 

For guidance on using the config to define your device's visual capabilities, functionality, and supported server communication, see the [Smart Screek SDK Configuration Specification](https://github.com/alexa/alexa-smart-screen-sdk/blob/master/modules/GUI/config/SmartScreenSDKConfig.md).