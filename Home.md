# Alexa Smart Screen and TV Device SDK Overview 
# This site, and all of it's subjects are in a DRAFT state. They are subject to change at any time.

The Alexa Smart Screen and TV Device SDK is a C++-based set of libraries that brings visual experience support to the Alexa Voice Service (AVS) Device C++ SDK...

## Components

* Alexa Presentation Library (APL)
* AVS C++ Device SDK


## Architecture

## AVS and the Smart Screen and TV Device SDK

The Alexa Smart Screen and TV Device SDK is a set of libraries that brings visual experience capabilities to your Alexa built-in products. You must download and install the [AVS C++ Device SDK](https://github.com/alexa/avs-device-sdk/wiki), the APL HTML renderer, and additional dependencies before you can use the Alexa Smart Screen and TV Device SDK.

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

## More information

| [Quickstarts]() | [How-to Guides]() | [APIs and Reference]() |  [Concepts]() |  [Resources]() |  [Support]() |
|-----------------|---------------|--------------------|-----------|----------|--|

