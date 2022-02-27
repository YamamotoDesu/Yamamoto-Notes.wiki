## 1. Adding the Navigation Components to the Project
Project build.gradle 
```gradle
buildscript {
    ext {
        ...
        version_navigation = "2.3.0"
        ...
    }
```

App build.gradle file
```gradle
dependencies {
    ...
    implementation "android.arch.navigation:navigation-fragment-ktx:$version_navigation"     
    implementation "android.arch.navigation:navigation-ui-ktx:$version_navigation"
}
```

## 2. Adding the Navigation Graph to the Project
* ### In the Project window, right-click on the res directory and select New > Android resource file. 
<img width="999" src="https://user-images.githubusercontent.com/47273077/155869995-bcc934d8-3144-45e4-af93-2ff989a355bb.png">


* ### Select Navigation as the resource type, and give it the file name of navigation. Make sure it has no qualifiers. 
<img width="942" src="https://user-images.githubusercontent.com/47273077/155870109-781924af-f3f0-46b3-9478-546dbb0b8867.png">