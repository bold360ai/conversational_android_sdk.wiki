# Search Setup

## Hosting App's Manifest:

**Requested permissions:**

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.CALL_PHONE" />
```

## Hosting App's build.gradle:

**Imports:**


```javascript
...

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.nanorep.search:ui:2.1.1'
    implementation 'com.nanorep.search:engine:2.1.1'
    implementation 'com.google.code.gson:gson:2.8.5'
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.60"
    implementation "com.android.support:design:$androidSupportVer"
}
...
```

> **Note:** For farther information follow the Sample Application in order to view the full Gradle and Manifest files