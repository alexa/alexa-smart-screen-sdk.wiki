# Getting Started 

The Alexa Smart Screen and TV Device SDK extends the [Alexa Device SDK](https://github.com/alexa/avs-device-sdk) to support visual experience capabilities for your Alexa built-in products. You must download and install the [AVS C++ Device SDK](https://github.com/alexa/avs-device-sdk/wiki), the [Alexa Presentation Language](https://developer.amazon.com/docs/alexa-presentation-language/apl-overview.html) (APL) [core-library](https://github.com/alexa/apl-core-library), and a few other dependencies before you can use this SDK.

## Architecture

This diagram illustrates the data flows between components that comprise the Alexa Smart Screen SDK.

![](https://m.media-amazon.com/images/G/01/mobile-apps/dex/sssdk/Alexa-voice-service_Medici_detailed-component-smart-screen-sdk._CB448357132_.png)

**AVS Device SDK**: The SDK for Alexa Voice Service, which implements Alexa intelligent voice control functionality.

**Capability Agents (CAs)**: Handle Alexa-driven interactions; specifically directives and events. Each capability agent corresponds to a specific interface exposed by the Alexa Smart Screen API. These interfaces include:

* **AlexaPresentation** - The interface for rendering Alexa Presentation Language (APL) documents.
* **TemplateRuntime** - The interface for PlayerInfo and Template cards (such as music cards and other static cards).
* **VisualCharacteristics** - The interface for reporting the physical properties of visual display devices (such as screen resolution, window size, and supported interaction modes).

**APL Core Client Reference Implementation**: This is the Alexa Smart Screen SDK's sample app. It has two components: a sample app and a Javascript-based GUI client app.

* **GUIManager**: Interface between the capability agents and the GUI
* **GUIClient**: Manages messages between the GUI and the rest of the sample app
* **APLCoreTextMeasurement**: Handles text measurement requests from the APL Core Library
* **APLCoreConnectionManager**: Manages the currently rendered APL document
* **APLCoreGUIRenderer**: Handles the creation of APL documents
* **WebSocketServer**: Reference implementation of a WebSocket-based messaging interface

**APL Core Library Engine**: An abstract engine for Alexa Presentation Language (APL) that manages not only APL document parsing and layout inflation, but also event handling, commands, and the rendering workflow.

**HTML Rendering Engine**: A Javascript-based GUI client app and APL view host that render the visual experience on the device.

* **WebSocket**: Reference implementation of a WebSocket client
* **APL Web ViewHost**: Parses the APL document received from the **APLCoreGUIRenderer**
* **Alexa GUI**: Renders the visual experience 
