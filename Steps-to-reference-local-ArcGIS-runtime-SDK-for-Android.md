I would like to provide following steps to reference local ArcGIS runtimer SDK for Android. 

1) Download the SDK from Developers site: https://developers.arcgis.com/en/sign-in/

2) Create an Android project in Android Studio.

3) Add native libs: <br>
3.a) Create a /src/main/jniLibs/ folder in your app module. <br>
3.b) From the root of your SDK download directory, copy the /libs/[platform]/folder into the jniLibs folder created in the step above. Here, platform refers to the platform architecture your device is running (armeabi, armeabi-v7a, and x86). Total folders=3. <br>
3.c) Copy jar files from <android-sdk)/libs/ folder to <your-project>/app/libs/ folder. Total jar files=5. <br>

4) Update dependencies of your app's module. <br>
`dependencies {`<br>
   ` compile fileTree(include: ['*.jar'], dir: 'libs')` <br>
   ` compile fileTree(include: ['**'], dir: 'jniLibs')` <br>
   ` compile 'com.android.support:appcompat-v7:22.2.0'` <br>
}

5) Gradle may complain about duplicate files in your build apk. You can exclude those files by adding the packagingOptions directive to the android closure in your app module build.gradle file:<br>
`android {`<br>
    `...` <br>
    `packagingOptions {` <br>
        `exclude 'META-INF/LGPL2.1'` <br>
        `exclude 'META-INF/LICENSE'` <br>
        `exclude 'META-INF/NOTICE'` <br>
    `}` <br>
`}` <br>


6) Required permissions and features.<br>
`<manifest …..`<br>
 ` <uses-permission android:name="android.permission.INTERNET" />` <br>
 `   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />` <br>
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />` <br>
`….` <br>
`</manifest>`<br>