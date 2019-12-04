## Search Setup

*`AndroidManifest:`*

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.CALL_PHONE" />
```

*`App build.gradle:`*

```javascript
....

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.nanorep.search:ui:2.1.1'
    implementation 'com.nanorep.search:engine:2.1.1'
    implementation 'com.google.code.gson:gson:2.8.5'
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
    implementation "com.android.support:design:$androidSupportVer"
}
```

> **Note:** Follow the Sample Application in order to view the full Gradle and Manifest files