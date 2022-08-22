# Introduction
There are a few main design pattern decisions behind `iot-cardboard-js` aka _cardboard_.  These include Adapters, Cards, Boards, Components, Models, and Interfaces.  This document will give a brief overview of these elements, starting with the diagram below, which gives an overview of the interaction between Cards/Components and Adapters.  The `KeyValuePairCard` will be used as an example to help explain these concepts.

> Note: This diagram does **not** capture all of the interfaces and concepts behind the codebases' design.  It's instead meant as an example to illustrate the interaction between certain concepts.

![Card / Interface / Adapter diagram](https://github.com/microsoft/iot-cardboard-js/blob/main/docs/img/cardboard_interface_diagram.png)


# Adapters
Adapters in cardboard are a way to adapt backend specific logic into backend agnostic interfaces used by UI components.  Adapters are classes which implement these interfaces.

Example:
We have a `KeyValuePairCard` which requires calling a function called `getKeyValuePairs()`.  In order to implement this `getKeyValuePairs()` method for multiple backend services, we create an interface for this method called `IKeyValuePairAdapter` which knows only about it's required inputs and the shape of the returned data.

This interface may look something like the following:

```ts
export interface IKeyValuePairAdapter {
    getKeyValuePairs(
        id: string,
        properties: readonly string[],
        additionalParameters?: IGetKeyValuePairsAdditionalParameters
    ): AdapterReturnType<KeyValuePairAdapterData>;
}
```

We can then create Adapters for different backend services by composing these interfaces.  To create an adapter for Pink Platypus Platform Inc. (PPP) for example, we create a PinkPlatypusPlatformAdapter class which extend the `IKeyValuePairAdapter` interface.  The PPP adapter will request key value pair data from the PPP backend and transform the returned data into a the cardboard interface for key value pair data.  Now all cards/components which require the `getKeyValuePairs()` method, such as the `KeyValuePairCard` will support the PPP API!

Adapters are often constructed with an `authService` and instance identifier for the backend with which they communicate.  

To make building adapter methods easier and less error prone, we created the `AdapterMethodSandbox` class which can be used to sandbox the token fetching and networking intricacies of adapter methods.

# Telemetry
The library itself does not log to any external telemetry services. All usage and debugging telemetry is emitted via a callback that can be registered in the `TelemetryService` by calling `registerTelemetryCallback`. This callback will get invoked anytime an event is emitted by the code. The `type` of event will be included so the callback can decide which types and levels of events to emit as the hosting application sees fit.

```ts
    import {
       TelemetryService,
       Telemetry,
       TelemetryTypes
    } from '@microsoft/iot-cardboard-js';

    const telemetryCallback = useCallback(
        (telemetry: Telemetry.TelemetryItem) => {
            switch (telemetry.type) {
                case TelemetryTypes.TelemetryType.metric:
                    appInsightsInstance.appInsights.trackMetric(
                        // {... convert to AI object }
                    );
                    break;
                case TelemetryTypes.TelemetryType.event:
                    appInsightsInstance.appInsights.trackEvent(
                        // {... convert to AI object }
                    );
                    break;
                case TelemetryTypes.TelemetryType.request:
                    break;
                case TelemetryTypes.TelemetryType.exception:
                    appInsightsInstance.appInsights.trackException(                        
                        // {... convert to AI object }
                    );
                    break;
                case TelemetryTypes.TelemetryType.trace:
                    appInsightsInstance.appInsights.trackTrace(
                        // {... convert to AI object }
                    );
                    break;
                default:
                    // unhandled type
                    break;
            }
        },
        []
    );
    useEffect(() => {
        TelemetryService.registerTelemetryCallback(telemetryCallback);
    }, [telemetryCallback]);
```

# Interfaces
This codebase uses TypeScript to strongly type the interfaces which make up cardboard.  To see how this is useful, consider the following example:

`KeyValuePairCard` takes a React prop of **type** `IKeyValuePairAdapter`.  The `IKeyValuePairAdapter` interface is backend agnostic and can be implemented by any adapter, therefore `KeyValuePairCard` can take an instance of **any** adapter which implements that interface.

# Cards (deprecated)
Cards are React components which can be used by both Boards and in a standalone context.  Cards should use the `BaseCard` component to wrap their rendered elements.  This will ensure that error handling, loading states, theming, and localization is consistent between all cards.

# Boards (deprecated)
Boards represent a dashboard of Cards.  The Board component deserializes a board specification object into a dashboard of cards.

# Components
Coming soon.
# Models
Coming soon.
