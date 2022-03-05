## 1. How to remove extra space between the Navigation Bar and the Scroll View?
<img width="490" src="https://user-images.githubusercontent.com/47273077/156862635-a8e22aad-85eb-46b2-8d55-bdc236bc9fab.png">

### Why the current issue is there
From iOS 7 to iOS 10, when we add a Navigation Bar on top of any ViewController, then Xcode provides us an option to make the Navigation bar translucent. So that we can see through the Navigation Bar and the scrolling of the page can be seen through the navigation bar.

Now the reason for the issue is that when a Scroll View is added in the ViewController and Navigation Bar is set and translucent, the ScrollView leaves a margin from the main view for navigation bar. But the navigation bar added on the run time and it moves the main view downed so that Navigation Bar can fit on the top. 

### Set the Translucent option for Navigation Bar to “False”
<img width="882" src="https://user-images.githubusercontent.com/47273077/156862771-63ece7fd-6da2-4ff7-a5e9-87a8f4bbcafd.png">

### Set the Scroll Edge option for the Appearance to “True”
<img width="836" src="https://user-images.githubusercontent.com/47273077/156862888-78babaca-c3eb-4889-8c0b-c8e7626e9182.png">

## Now run your app
<img width="490" src="https://user-images.githubusercontent.com/47273077/156862960-b8940907-58e4-4738-b6a1-257286f73f98.png">

-----

## [2. NavigationBarButtons](https://github.com/YamamotoDesu/NavigationBarButtons)

-----

