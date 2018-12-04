## Alexa Smart Screen and TV SDK Documentation

Synopsis

## Requirements

**Software**
- Installed AVS Device SDK (link)

**Hardware**

## Install Dependencies

| Name | Description |
|--|--|
| Asio C++ library | An asynchronous input/ouptut library that enables websocketpp [https://think-async.com/](https://think-async.com/) |
| websocketpp | A stand-alone websocket client/server library that implements the websocket protocol [https://github.com/zaphoyd/websocketpp](https://github.com/zaphoyd/websocketpp) |
| OpenSSL | An open source secure socket layer implementation used by many services [https://www.openssl.org/source/](https://www.openssl.org/source/) |

### Ubuntu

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

### MacOS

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

### Raspberry Pi

## Download 

## Setup Security

## Build