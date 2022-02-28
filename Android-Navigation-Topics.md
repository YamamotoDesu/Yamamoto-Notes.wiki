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

Project build.gradle(7.0) 
```gradle
buildscript {
    ext {
        ...
        version_navigation = "2.4.0-alpha02"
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

App build.gradle file(gradle 7.0)
```gradle
dependencies {
    ...
    implementation "androidx.navigation:navigation-fragment:$version_navigation"
    implementation "androidx.navigation:navigation-ui:$version_navigation"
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

* ## Pattern 1
<img width="1034" src="https://user-images.githubusercontent.com/47273077/155872199-eeed099b-dafa-4169-94fb-8fd48a32ddfb.png">

* ## Pattern 2
<img width="938" src="https://user-images.githubusercontent.com/47273077/155872895-a88a8afe-2e5d-41fd-ae71-7fab65556a36.png">

## Navigating when the Button is Hit

* ## Pattern 1
```kotlin
binding.playButton.setOnClickListener(
        Navigation.createNavigateOnClickListener(R.id.action_titleFragment_to_gameFragment))

```


* ## Pattern 2
```kotlin
                } else {
                        // We've won!  Navigate to the gameWonFragment.
                        view.findNavController().navigate(R.id.action_gameFragment_to_gameOverFragment)
                    }
                } else {
                    // Game over! A wrong answer sends us to the gameOverFragment.
                    view.findNavController().navigate(R.id.action_gameFragment_to_gameOverFragment)
                }
```

------

# 2.  Set the pop behavior to popTo Fragment inclusive

## Without setting the pop behavior inclusive🙅‍♂️
<img width="492" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/WithoutPopUpTo.gif">


## Set the pop behavior to popTo gameFragment inclusive
<img width="1025" src="https://user-images.githubusercontent.com/47273077/155879342-c2b70ebc-5c28-4da5-8b2f-501fef84b18a.png">

<img width="492" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/WithPopUpTo.gif">

# 3. Link the NavController to the ActionBar with NavigationUI.setupWithNavController.

<img width="345" src="https://user-images.githubusercontent.com/47273077/155884388-c96eb1d2-5b08-4fa2-b664-6bf2c1ae37d4.png">

MainActivity  
```kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        @Suppress("UNUSED_VARIABLE")
        val binding = DataBindingUtil.setContentView<ActivityMainBinding>(this, R.layout.activity_main)
        val navController = this.findNavController(R.id.myNavHostFragment)
        NavigationUI.setupActionBarWithNavController(this, navController)
    }

    override fun onSupportNavigateUp(): Boolean {
        val navController = this.findNavController(R.id.myNavHostFragment)
        return navController.navigateUp()
    }
```

# 4. Menu 
<img width="937" src="https://user-images.githubusercontent.com/47273077/155885051-8b0ef5de-d38b-4108-8c71-53272e2e921c.png">

<img width="909" src="https://user-images.githubusercontent.com/47273077/155885177-d8c62115-5baa-4f70-a5e0-cd594bb70c5d.png">

<img width="715" src="https://user-images.githubusercontent.com/47273077/155885527-8972f413-096c-49dc-9d50-0954c9f79f5f.png">

<img width="1053" src="https://user-images.githubusercontent.com/47273077/155885629-26a0a14a-de73-4c08-819f-8abbfa38766d.png">

<img width="517" src="https://user-images.githubusercontent.com/47273077/155885733-73da6a65-56e0-443c-b164-3727282cff64.png">

```kotlin
    override fun onCreateOptionsMenu(menu: Menu, inflater: MenuInflater) {
        super.onCreateOptionsMenu(menu, inflater)
        inflater?.inflate(R.menu.overflow_menu, menu)
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return NavigationUI.onNavDestinationSelected(item!!, view!!.findNavController())
                || super.onOptionsItemSelected(item)
    }
```

<img width="492" src="https://github.com/YamamotoDesu/Yamamoto-Notes/blob/main/menu.gif">


# 5. Add the parameters to the action  
## Add safe-args dependency to project Gradle file  
Project build.gradle
```gradle  
dependencies {
   …

    classpath "android.arch.navigation:navigation-safe-args-gradle-plugin:$version_navigation"
}
```

App build.gradle
```gradle 

apply plugin: 'kotlin-kapt'

apply plugin: 'androidx.navigation.safeargs'


```

## Set Actions 
<img width="701" src="https://user-images.githubusercontent.com/47273077/155903602-f227df6c-a4fa-42f4-90c5-77915dd83a6d.png">

```kotlin  
view.findNavController().navigate(GameFragmentDirections.actionGameFragmentToGameWonFragment())

view.findNavController().navigate(GameFragmentDirections.actionGameFragmentToGameOverFragment())

```

## Add Arguments using the navigation editor
<img width="718" src="https://user-images.githubusercontent.com/47273077/155906221-5fc7e038-24ab-4f52-9080-759a9b5c8f18.png">  

```kotlin  
view.findNavController().navigate(GameFragmentDirections.actionGameFragmentToGameWonFragment(numQuestions, questionIndex))

```

