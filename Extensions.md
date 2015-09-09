## Overview

Extensions are the primary way of interfacing between Bento Box and some other third-party module, such as Express. Extensions have full access to the Bento Box API. They can request application configuration properties, publish and subscribe to collections, accept user-configuration, and return a public API. Extensions need to be registered with Bento Box using the `use` method, and will extend the abstract extension object included with Bento Box.

## Available Methods

### init(...)

This is the first method called by Bento Box and should be used for any extension initialization. All additional arguments passed to the `use` method will be passed directly to this method.

### getRequestedConfig()

This method is called directly after `init()` to request application configuration properties. The method should return either a String or an Array of Strings.

### getAccessors()

This method is called directly after `getRequestedConfig()` to initialize the public API returned by the `use` method. The method should return a value.

### ready(bentoBox, config)

This is the final method called by Bento Box. Two arguments will be passed to the method: the Bento Box instance, and the requested config properties. This is where the extension could start publishing or subscribing to collections.