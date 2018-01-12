This page will help you to discover all the currently supported features of this library. The main sections are the following:

* [Configuration](#configuration)
* [Callbacks](#callbacks)
* [Runtime handler](#runtime-handler)
* [Nonce](#nonce)
* [Memory leaks](#memory-leaks)

Configuration
-------
The main method to start the creation of a request is the extension function ```permissionsBuilder()``` that can be used from an ```Activity``` or a ```Fragment```.
The only necessary configuration that must be provided to create a new request is the permission's set that must be requested. Depending on your needs, you can provide one or more permissions for each request.

_Example_:
```kotlin
// This is the most basic request.
val request = permissionsBuilder(Manifest.permission.CAMERA).build()
```

You can define also a few others customizations that are optional. If not specified, the defaults are used.

_Example_:
```kotlin
// This is the most customized request.
val request = permissionsBuilder(Manifest.permission.CAMERA, Manifest.permission.SEND_SMS)
        // Specifies a custom RuntimePermissionHandlerProvider.
        .runtimeHandlerProvider(MyRuntimePermissionHandlerProvider())
        // Specifies a custom PermissionNonceGenerator.
        .nonceGenerator(MyPermissionNonceGenerator())
        // Build the request
        .build()
```

To find more information about `RuntimePermissionHandlerProvider`, go [here](#runtime-handler).

To find more information about `PermissionNonceGenerator`, go [here](#nonce).

Callbacks
-------




Runtime handler
-------




Nonce
-------





Memory leaks
-------



