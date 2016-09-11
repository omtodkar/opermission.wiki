#Welcome to oPermission wiki !

---
**oPermission** is library to reduce the developer's efforts implementing android run-time permissions boilerplate. It is very simple to implement. With **oPermissions** it is not necessary to check for API or Build version requesting permissions. oPermissions have an **AutoExecute** mode, if application is running on API < 23 **oPermission** will automatically execute respective `@GrantedPermission` or `OPermission` with `true` annotated method(s). Library also supports MVP, MVVM, MVC, etc. architectural patterns.

---

##How to Use

First create a `PermBean`, it is just a wrapper for permission(s) and their rationale message(s) to be displayed.

```java
// Just a permission with no message.
PermBean bean = new PermBean(Manifest.permission.READ_PHONE_STATE);
```
OR
```java
// Multiple permission example.
PermBean permBean = new PermBean();

// wrapper of permissions.
permBean.put(Permission.READ_PHONE_STATE, "Your rationale message to be shown for READ_PHONE_STATE");

// usually keep both message same as android ask for Location group permission.
String locMessage = "Your rationale message to be shown for LOCATION";
permBean.put(Permission.ACCESS_FINE_LOCATION, locMessage);     
permBean.put(Permission.ACCESS_COARSE_LOCATION, locMessage);

permBean.put(Permission.WRITE_EXTERNAL_STORAGE, 
            "Your rationale message to be shown for WRITE_EXTERNAL_STORAGE");
```

Then build a request using `RequestPermission`.

```java
// for single permission with no rationale messages.
RequestPermission.on(MainActivity.this)
        .with(PermBean.create(Permission.READ_PHONE_STATE))
        .request();

// for multiple permissions with rationale messages.
RequestPermission.on(MainActivity.this)
        .with(permBean)
        .request();
```

In case you are using some architectural patterns such as MVP, MVVM, etc. you can use something like this.

```java
final int PERMISSION_REQUEST_CODE = 1001

// prepare permission request.
RequestPermission
        .on(this)
        .with(permBean)
        
        // optional
        .code(PERMISSION_REQUEST_CODE)
        
        // optional in case you wish to turn on request process logging.
        .debug() 
        
        // set your class instance where annotated methods are declared.
        .setResultTarget(mPresenter)
        .request();
```
    
---
    
You can get results in two ways:
* Create respective methods for expected results with annotations `OPermission` or `@GrantedPermission` and `@DeniedPermission`.
* Create a local `BroadcastReceiver` to get all asked permissions result arrays.

*Annotation based results*

```java
/**
 * <p>Executes this method on permission result.
 * Converts result in a boolean result.</p>
 *
 * @param isGranted a boolean value on permission result.
 */
@OPermission(value = Permission.WRITE_EXTERNAL_STORAGE)
void onStoragePermission(@Result boolean isGranted) {
    if (isGranted) {
        mView.updateView("\n Write Storage Granted");
    } else {
        mView.updateView("\n Write Storage Denied");
    }
}

/**
 * <p>Executes this method on permission results.
 * Converts result in a boolean result.</p>
 *
 * @param isGranted True only if all permissions are granted else False.
 */
@OPermission(values = {Permission.ACCESS_COARSE_LOCATION, Permission.ACCESS_FINE_LOCATION})
void onLocationPermission(@Result boolean isGranted) {
    if (isGranted) {
        mView.updateView("\n Location status Granted");
    } else {
        mView.updateView("\n Location status Denied");
    }
}

/**
 * Executes method on READ_PHONE_STATE method is granted.
 */
@GrantedPermission(permission = Manifest.permission.READ_PHONE_STATE)
void onReadPhonePermissionGranted() {
    mView.updateView("\n Read Phone status Granted");
}

/**
 * Executes method on READ_PHONE_STATE method is denied.
 */
@DeniedPermission(permission = Manifest.permission.READ_PHONE_STATE)
void onReadPhonePermissionDenied() {
    mView.updateView("\n Read Phone status Denied");
}

```
    
*Results via Local Broadcast Receiver*

```java
//...
LocalBroadcastManager.getInstance(this).registerReceiver(mReceiver, 
                new IntentFilter(RequestPermission.PERMISSION_RESULT_BROADCAST));

//...
private BroadcastReceiver mReceiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
    
        Bundle extras = intent.getExtras();
        String[] grantedPermissions = extras.getStringArray(RequestPermission.GRANTED);
        String[] deniedPermissions = extras.getStringArray(RequestPermission.DENIED);

        if (grantedPermissions != null) {
            // onReceive: Granted Permission array
        }
        if (deniedPermissions != null && deniedPermissions.length > 0) {
            // onReceive: Denied Permission array
        }
    }
};
```

>####NOTE
 Some permissions from `Manifest.permission` are introduced after API > 16, so it is strongly recommended use oPermission's `Permission` value(s) to ask permission(s) in case you are using **AutoExecute** mode.
 
##License
    Copyright (C) 2016 Omkar Todkar
    
    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at
    
    http://www.apache.org/licenses/LICENSE-2.0
    
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.