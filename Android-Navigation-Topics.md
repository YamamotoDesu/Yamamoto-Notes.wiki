# 1. Set Navigation
## Adding the Navigation Components to the Project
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

## Adding the Navigation Graph to the Project
* ### In the Project window, right-click on the res directory and select New > Android resource file. 
<img width="999" src="https://user-images.githubusercontent.com/47273077/155869995-bcc934d8-3144-45e4-af93-2ff989a355bb.png">


* ### Select Navigation as the resource type, and give it the file name of navigation. Make sure it has no qualifiers. 
<img width="942" src="https://user-images.githubusercontent.com/47273077/155870109-781924af-f3f0-46b3-9478-546dbb0b8867.png">

## Set the Navigation Host Fragment in the Activity Layout
activity_main layout
* It needs to know which navigation graph resource to use, so add the app:navGraph attribute and have it point to the navigation graph resource - @navigation/navigation.
* DefaultNavHost = true, which means that this navigation host will intercept the system back key
```kotlin
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical">
                    android:name="androidx.navigation.fragment.NavHostFragment"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    app:navGraph="@navigation/navigation"
                    app:defaultNavHost="true"
                    />
        </LinearLayout>

</layout>
```

## Adding the Title and Game Fragments to the Navigation Graph 
* Within the navigation editor, click the add button. 
<img width="807"  src="https://user-images.githubusercontent.com/47273077/155870414-afb0b6c7-0cfc-4522-8f69-0285be3dbc8b.png">

## Connecting the two Fragments with an Action 
<img width="962" src="https://user-images.githubusercontent.com/47273077/155870877-3d0878c0-9f3c-4a45-b389-a841ea18f37a.png">

<img width="1034" src="https://user-images.githubusercontent.com/47273077/155872199-eeed099b-dafa-4169-94fb-8fd48a32ddfb.png">

## 6. Navigating when the Play Button is Hit
```kotlin
binding.playButton.setOnClickListener(
        Navigation.createNavigateOnClickListener(R.id.action_titleFragment_to_gameFragment))

```
