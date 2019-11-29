Complete the following step-by-step instructions to set up the Alexa Smart Screen SDK on a Raspberry Pi 3 Model B running [Raspbian Stretch with Desktop](https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-04-09/2019-04-08-raspbian-stretch.zip). The instructions guide you through obtaining the SDK, installing and building the SDK, and running the included sample app.

**Note**: If you receive any error messages as you perform the following steps, see the [Troubleshooting Guide](https://github.com/alexa/alexa-smart-screen-sdk/wiki/Troubleshooting-Guide), which addresses several common build errors.

## Hardware and software requirements

### Raspberry Pi 3 Model B
* CPU
  * Quad Core
  * 1.2 GHz
  * ARMv8 recommended (ARMv7 minimum)
* GPU
  * OpenGL ES 2.0
  * 1080p30 H.264/MPEG-4 AVC high-profile decoder (only necessary if you want the device to display video)
* Flash storage
  * 100 MB available for Alexa
* RAM
  * 1 GB, 300 MB available for Alexa (100 MB when you can reuse a running browser)

### Operating system
* **Raspbian Stretch With Desktop** - Download [Raspbian Stretch with Desktop](https://downloads.raspberrypi.org/raspbian/images/raspbian-2019-04-09/2019-04-08-raspbian-stretch.zip) and [install it on your Raspberry Pi](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).
   **NOTE**: **Raspbian Buster** isn't currently supported.  

### Browser
A browser built on the Webkit/Chromium-based web engine that supports the following features:
* ECMAScript 2015, ECMAScript 6 ([ES6](https://en.wikipedia.org/wiki/ECMAScript#6th_Edition_-_ECMAScript_2015))
* HTTP/2 ([RFC 7540](https://tools.ietf.org/html/rfc7540))
* HTML5 Webkit/Chromium-based web engine
* [WebSocket++](https://www.zaphoyd.com/websocketpp), [ASIO](http://think-async.com/Asio/index.html)

### Additional required hardware
* **Micro-USB power cable** for Raspberry Pi
* **Micro SD card** (Minimum 16 GB, recommended 32 GB)
* **USB 2.0 mini microphone** - Raspberry Pi doesn't have a built-in microphone; to interact with Alexa you need an external one to plug in.
* **Earbuds** or **external speaker** with 3.5-mm audio cable
* **USB keyboard & pointer (such as a mouse)** 
* **HDMI monitor**
* **Internet connection** - Ethernet or 2.4 GHZ Wi-Fi

## Register an AVS device on the developer portal and create a security profile

Before you can set up your development environment on your Raspberry Pi, you must [register an AVS device and create a security profile](https://developer.amazon.com/docs/alexa-voice-service/register-a-product.html#). Upon completion, download the `config.json` file that contains your client ID and client secret. You need your client ID and client secret to retrieve access and refresh tokens to authorize your interactions with Alexa. Save the `config.json` file somewhere easily accessible. You will need this file in the following steps.

## Set up your environment

Before you can download and install the AVS Device SDK and the Alexa Smart Screen SDK, you must set up your development environment on your Raspberry Pi.

**To set up your development environment on your Raspberry Pi**

1. Open a command prompt, and enter the following command to make sure you have Stretch.
```
    more /etc/os-release
```
You should see the following output.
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

3. To create a directory structure for the SDKs and dependencies, enter the following commands.
```
    cd /home/pi
    mkdir sdk_folder
    cd sdk_folder
    mkdir sdk-build sdk-source third-party sdk-install db
```

4. You must install some dependencies. The AVS Device SDK requires libraries to do the following tasks:
* Maintain an HTTP/2 connection with AVS
* Play Alexa TTS and music
* Record audio from the microphone
* Store records in a database

  a. First, run the following commands.
  ```
    sudo apt-get -y install \
    git gcc cmake build-essential libsqlite3-dev libcurl4-openssl-dev libfaad-dev \
    libssl-dev libsoup2.4-dev libgcrypt20-dev libgstreamer-plugins-bad1.0-dev \
    gstreamer1.0-plugins-good libasound2-dev doxygen
  ```

  b. Second, run the following commands to install and configure PortAudio. You must have PortAudio to record microphone data.
  ```
    cd /home/pi/sdk_folder/third-party
 
    wget -c http://www.portaudio.com/archives/pa_stable_v190600_20161030.tgz
    tar zxf pa_stable_v190600_20161030.tgz
 
    cd portaudio
    ./configure --without-jack
  ```

  c. After that command has completed, run `make`.
  ```
    cd /home/pi/sdk_folder/third-party/portaudio
    make
  ```

  d. Run the following command to install `commentjson`. You must have `commentjson` to parse comments in `AlexaClientSDKConfig.json`. 
  ```
    pip install commentjson
  ```

## Download and build the AVS Device SDK

Now you're ready to download and build the AVS Device SDK.

**To download and build the AVS Device SDK**

1. To clone version 1.15 of the AVS Device SDK into the `sdk-source` folder, run the following commands:
```
    cd /home/pi/sdk_folder/sdk-source
    
    git clone --single-branch --branch v1.15 git://github.com/alexa/avs-device-sdk.git
```

2. Configure a `cmake` command for the AVS Device SDK and ignore any warnings about missing `GTEST` libraries.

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

3. To build the AVS Device SDK, run the command `make install`. This installation will take around two hours. Ignore any warnings about things that will change in future GCC versions.
**Note**: You might want to use a multi-threaded build, don't do this, because doing so can cause the Raspberry Pi to overheat or run out of memory.
```
    make install
```

## Generate a configuration file

Before you can test the AVS Device SDK, you must generate a configuration file for your device.

**To generate a configuration file**

1. Locate the `config.json` file that you downloaded when you registered your AVS device on the developer portal.

2. Copy the `config.json` file to your `Install` folder.
```
    cp {{download-location}}/config.json /home/pi/sdk_folder/sdk-source/avs-device-sdk/tools/Install
```

3. To generate the configuration file, run the following command. The default device serial number is `123456`. Be sure to use a unique value for each of the devices you're testing.
```
    cd /home/pi/sdk_folder/sdk-source/avs-device-sdk/tools/Install
    bash genConfig.sh config.json \
    {{device-serial-number}} \
    /home/pi/sdk_folder/db \
    /home/pi/sdk_folder/sdk-source/avs-device-sdk \
    /home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json
```

4. Open the configuration file (`/home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json`) in a text editor, and then add the following inside the first set of curly braces.
```
    "gstreamerMediaPlayer":{
     "audioSink":"alsasink"
    },
```

5. Create a backup copy of your `AlexaClientSDKConfig.json` file.
**Important**: Make sure you have a backup copy because subsequent builds reset the contents of this file.

## Configure the microphone and speaker

A fresh Raspbian Stretch image requires updates to the `~/.asoundrc` file before you can test the microphone.

**To configure the microphone and speaker**

1. If there's no `~/.asoundrc` file, create an empty one.

2. Open `~/.asoundrc` in a text editor, replace the contents with the following lines, and save the file.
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

## Verify the AVS Device SDK build

Before you install the APL Core Library and the Alexa Smart Screen SDK, you must verify the AVS SDK build.

**To verify the AVS Device SDK build**

1. To confirm that you have installed and configured the AVS Device SDK, run the AVS Device SDK sample app and try a few test Alexa commands.
```
    cd /home/pi/sdk_folder/sdk-build
    PA_ALSA_PLUGHW=1 ./SampleApp/src/SampleApp ./Integration/AlexaClientSDKConfig.json DEBUG9
```

Wait for the sample app to display a message like this.
```
    ##################################
    #       NOT YET AUTHORIZED       #
    ##################################
    ################################################################################################
    #       To authorize, browse to: 'https://amazon.com/us/code' and enter the code: {XXXX}       #
    ################################################################################################
```

2. Use a browser to navigate to the URL specified in the message from the sample app.

3. If requested to do so, authenticate by using your Amazon user credentials.

4. Enter the code specified in the message from the sample app.

5. Choose "Allow."

Wait for the sample app to report that it's authorized, and that Alexa is idle. The report will look something like this:
```
    ###########################
    #       Authorized!       #
    ###########################
    ########################################
    #       Alexa is currently idle!       #
    ########################################
```

6. You can now test out the AVS Device SDK sample app.

    a. To ask Alexa a question, press **t + Enter**. You don't need to include "Alexa" at the start of your question. For example, try, "What time is it?" or "How is the weather?"

    b. To quit and exit the app, press **q + Enter**.

## Download and build the APL Core Library

The Alexa Smart Screen SDK has two components: the APL Core Library and the SDK itself. You must build both of these components before you can run the Smart Screen SDK sample app.

To learn more about the APL Core Library, see [APL Core Library README](https://github.com/alexa/apl-core-library/blob/master/README.md).

**To download and build the APL Core Library**

1. To download version 1.2 of the [APL Core Library](https://github.com/alexa/apl-core-library), run the following commands.
```
    cd /home/pi/sdk_folder
    git clone --single-branch --branch v1.2 git://github.com/alexa/apl-core-library.git
```

2. To create and enter a `build` directory, configure `cmake`, and build the APL Core Library, run the following commands.
```
    cd /home/pi/sdk_folder/apl-core-library
    mkdir build
    cd build
    cmake ..
    make
```

## Install Alexa Smart Screen SDK dependencies   

The Alexa Smart Screen SDK depends on WebSocket++, ASIO, Node.js, npm, and the dependencies of those libraries. The Alexa Smart Screen SDK client libraries have been tested with the following versions of these dependencies.

| Dependency     | Minimum version |
| :------------- | :------------- |
| [WebSocket++](https://github.com/zaphoyd/websocketpp) | -0.8.1 |
| [asio](https://think-async.com/Asio/) | 1:1.10.6-3 |
| [Node.js](https://nodejs.org/en/download/) | 12 |

**To install Alexa Smart Screen SDK dependencies**

1. To install WebSocket++, run the following command.
```
    cd /home/pi/sdk_folder/third-party
    wget https://github.com/zaphoyd/websocketpp/archive/0.8.1.tar.gz -O websocketpp-0.8.1.tar.gz
    tar -xvzf websocketpp-0.8.1.tar.gz
```

2. To install ASIO, run the following command.
```
    cd /home/pi/sdk_folder/third-party
    sudo apt-get -y install libasio-dev --no-install-recommends    
```

3. To install Node.js 8 and npm 8, run the following command.
```
    cd /home/pi/sdk_folder/third-party
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs
```

## Download and build the Alexa Smart Screen SDK

Now you're ready to to download and build the Alexa Smart Screen SDK on your Raspberry Pi. 

**To download and build the Alexa Smart Screen SDK**

1. To download the Alexa Smart Screen SDK, run the following command.
```
    cd /home/pi/sdk_folder
    
    git clone git://github.com/alexa/alexa-smart-screen-sdk.git
```

2. To create a `build` folder for the Alexa Smart Screen SDK, run the following command.
```
    cd /home/pi/sdk_folder
    mkdir ss-build
    cd ss-build
```

3. To configure `cmake`, run the following command.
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

4. To build the Alexa Smart Screen SDK, run the following command.
```
    make
```

## Test the Alexa Smart Screen SDK sample app

Now that you've installed the Alexa Smart Screen SDK, you can test it by running the sample app.

**To test the Alexa Smart Screen SDK sample app**

1. To run the sample app, run the following command.
```
    cd /home/pi/sdk_folder/ss-build
    PA_ALSA_PLUGHW=1 ./modules/Alexa/SampleApp/src/SampleApp -C \
    /home/pi/sdk_folder/sdk-build/Integration/AlexaClientSDKConfig.json -C \
    /home/pi/sdk_folder/alexa-smart-screen-sdk/modules/GUI/config/SmartScreenSDKConfig.json -L INFO
```

If you receive any error messages at this step, check the [Alexa Smart Screen SDK Troubleshooting Guide](https://github.com/alexa/alexa-smart-screen-sdk/wiki/Troubleshooting-Guide), which addresses several common sample app execution errors. You can also try running the sample again, changing the verbosity level from `INFO` to `DEBUG9`.

2. The first time you run the sample app, follow the instruction shown in the console to authorize Alexa with your account.

3. On your Raspberry Pi, open a Chrome or Firefox browser window.

4. In the browser, navigate to the following file.
```
    file:///home/pi/sdk_folder/ss-build/modules/GUI/index.html
```

5. On the keyboard, press and hold the `A` key. The status message "Listening..." appears.

6. While pressing the `A` key, speak to Alexa, using skills such as those in the following list.
   **NOTE**: If you try more than one skill utterance, be sure to exit each one by saying, "Stop," "Cancel," or "Quit" before trying the next one.
- What's the weather?
- Tell me a joke.
- What does a corgi look like?
- Play Jeopardy.
- Open Kayak.
- Open Food Network.

## Modify the Smart Screen SDK configuration file for your device 

For information about how to use the configuration file to define your device's visual capabilities, functionality, and supported server communication, see the [Smart Screen SDK Configuration Specification](https://github.com/alexa/alexa-smart-screen-sdk/blob/master/modules/GUI/config/SmartScreenSDKConfig.md).