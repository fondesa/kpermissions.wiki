This page will help you to discover all the currently supported features of this library. The main sections are the following:

* [Configuration](#configuration)
* [Permission Request](#permission-request)
* [Check current status](#check-current-status)
* [Runtime handler](#runtime-handler)
* [Injection](#injection)
* [Memory leaks](#memory-leaks)
* [Under the hoods](#under-the-hoods)

Configuration
-------
The main method to start the creation of a request is the extension function ```permissionsBuilder()``` that can be used from an ```Activity``` or a ```Fragment```.
The only necessary configuration that must be provided to create a new ```PermissionRequest``` is the permission's set that must be requested. Depending on your needs, you can provide one or more permissions for each request.

_Example:_
```kotlin
// This is the most basic request.
val request = permissionsBuilder(Manifest.permission.CAMERA).build()
```

You can define also a custom `RuntimePermissionHandlerProvider`. If not specified, its default is used (`FragmentRuntimePermissionHandlerProvider`).

_Example:_
```kotlin
val request = permissionsBuilder(Manifest.permission.CAMERA, Manifest.permission.SEND_SMS)
        // Specifies a custom RuntimePermissionHandlerProvider.
        .runtimeHandlerProvider(MyRuntimePermissionHandlerProvider())
        // Build the request
        .build()
```

To find more information about `RuntimePermissionHandlerProvider`, go [here](#runtime-handler).

Permission request
-------
To receive the result of a permissions request, you can add a listener to the request before sending it in one of the following way:
#### 1. Standard listener
Recommended if you have a centralized management of the events.
```kotlin
// "this" must implement PermissionRequest.Listener.
request.addListener(this)
// Send it when necessary.
request.send()
```
#### 2. In-line callback
Recommended if you haven't a centralized management of the events.
```kotlin
// "this" must implement PermissionRequest.Listener.
request.addListener { result ->
    // Handle the result.
}
// Send it when necessary.
request.send()
```

The result received from a permissions request contains a list of `PermissionStatus` (`List<PermissionStatus>`), one for each requested permission. The result list has the same size and the same order of the list of the requested permissions.
The `PermissionStatus` contains the permission which is related to.
The possible statuses which can be received in a callback are:
- `PermissionStatus.Granted` -> the requested permission is granted
- `PermissionStatus.Denied.Permanently` -> the requested permission is denied and the user checked "never ask again" in the permissions dialog OR the request is being executed under API 23 (where runtime permissions don't exist)
- `PermissionStatus.Denied.ShouldShowRationale` -> the requested permission is denied, but not permanently. This status can't be returned under API 23

So, under API 23 only `PermissionStatus.Granted` and `PermissionStatus.Denied.Permanently` can be returned depending on their presence in the manifest.

Multiple listeners can be attached to the same request and they can be removed with the following methods:
```kotlin
// Remove a specific listener.
request.removeListener(specificListener)
// Removes all the listeners.
request.removeAllListeners()
```

Check current status
-------

To check the current permissions status without sending a request, you have two possibilities which return the same result:
```kotlin
// Extension on Activity.
checkPermissionsStatus(Manifest.permission.SEND_SMS, Manifest.permission.ACCESS_FINE_LOCATION)
// OR
request.checkStatus()
```
They will return a list of `PermissionStatus` (`List<PermissionStatus>`), one for each requested permission. The result list has the same size and the same order of the list of the requested permissions.
The possible statuses which can be received from these APIs are:
- `PermissionStatus.Granted` -> since API 23 the requested permission is already granted. Since API 23 the permission isn't listed in the manifest
- `PermissionStatus.Denied.Permanently` -> under API 23 the permission isn't listed in the manifest. This status can't be returned since API 23
- `PermissionStatus.Denied.ShouldShowRationale` -> the requested permission is denied, but not permanently, this status can't be returned under API 23
- `PermissionStatus.RequestRequired` -> the requested permission requires a runtime request to establish its status (it can be either permanently denied or never asked). This status can't be returned under API 23

This API returns the same result of sending a permission request under API 23.

Runtime handler
-------
To manage the runtime permissions since Android M there are two main components:
- ```RuntimePermissionHandlerProvider```
- ```RuntimePermissionHandler```

#### RuntimePermissionHandlerProvider ####
This provider is used to provide an instance of ```RuntimePermissionHandler``` when the request is built. The provided instance of ```RuntimePermissionHandler``` must be available instantly.
You can cache the instance of ```RuntimePermissionHandler``` to use it for all the requests, but you need to manage its lifecycle manually.

#### RuntimePermissionHandler #### 
Used to handle the runtime permissions since Android M. This component must persist across configuration changes or save its state because the permissions' request is partially handled by the OS. The entire lifecycle of the runtime permissions is specified inside this component, so, in order to implement a custom lifecycle, you need to specify a custom ```RuntimePermissionHandlerProvider``` that will provide your custom ```RuntimePermissionHandler```.

Injection
-------
This library is built also to easily inject the `PermissionRequest` instances inside the components which uses them. 

_Example_

If you use _Dagger_, you can provide the implementation of a `PermissionRequest` and use that request inside of a presenter without relying on the Android framework.
In this way, the permissions' management can be easily mocked and tested.

Memory leaks
-------
By default, the attached listeners are retained during orientation change. This could bring to a potential memory leak if you don't manage your listeners properly.

To avoid memory leaks, it's recommended to remove the attached listeners when the instance that holds the ```PermissionRequest``` is destroyed or to attach the listeners in a method always executed during the the instance's lifecycle.

_Example_

Considering an ```Activity``` that wants to check the status of a permission when an action is done by the user, it's recommended to build the request and attach its listeners at ```Activity.onCreate()``` and send it when the action is done. This avoids a potential memory leak when the ```Activity``` is rotated and doesn't require the detaching of the listeners.

Under the hoods
-------
By default this library uses ```ContextCompat``` APIs to check the permissions below Android M and a ```Fragment``` to check the runtime permissions since Android M.
The ```Fragment``` is used to filter the callbacks to ```onRequestPermissionsResult()```.

The usage of a ```Fragment``` has **not** a real performance impact because:
- it's light-weight
- it hasn't no UI at all
- it's shared between permissions' requests
- it's retained across configuration changes