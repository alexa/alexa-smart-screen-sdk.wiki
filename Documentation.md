# Alexa Smart Screen and TV SDK Documentation

Synopsis

## Requirements

**Software**

- This SDK is dependent on the Alexa Voice Service (AVS) C++ Device SDK. You must [download and install the SDK](https://github.com/alexa/avs-device-sdk/wiki) on your system and initialize it before you can use the Alexa Smart Screen and TV Device SDK.

- APL HTML5 Renderer

**Hardware**

**Libraries**

The SDK also depends on Asio, websocketpp, OpenSSL and the dependencies of those libraries. The Alexa Smart Screen and TV Device C++ Client libraries are tested with the following versions of these dependencies:

| Name | Description | Minimum Version |
|--|--|--|
| Asio C++ library | An asynchronous input/ouptut library that enables websocketpp [https://think-async.com/](https://think-async.com/) | TBD |
| websocketpp | A stand-alone websocket client/server library that implements the websocket protocol [https://github.com/zaphoyd/websocketpp](https://github.com/zaphoyd/websocketpp) | TBD |
| OpenSSL | An open source secure socket layer implementation used by many services [https://www.openssl.org/source/](https://www.openssl.org/source/) | TBD |

## Intall Dependencies 

### Install the Alexa Presentation Library (APL) HTML Renderer 
Download and compile...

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

## Setup Security Certificates

## Build

## More information

| [Quickstarts]() | [How-to Guides]() | [APIs and Reference]() |  [Concepts]() |  [Resources]() |  [Support]() |
|-----------------|---------------|--------------------|-----------|----------|--|