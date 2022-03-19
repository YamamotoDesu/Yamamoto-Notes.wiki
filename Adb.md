## How to set up Adb 

<img width="759" src="https://user-images.githubusercontent.com/47273077/159111123-89e35af4-b6d1-4079-a7ff-a5db6811371d.png">


### Adding a path variable is done using the terminal on Mac/Linux.  
Ex.
```
export PATH=$PATH:/Users/yamamotokyou/Library/Android/sdk/platform-tools
```

* Open a Terminal  
* Create a .bash_profile file if you don’t have one already. 
* This is a configuration file for bash) - it’s executed when you start bash:  
```
touch ~/.bash_profile  
```

* Open up the ~/.bash_profile file in your preferred text editor:  
```
open ~/.bash_profile  
```

* Add the following to your .bash_profile file and save:  
```
export PATH=<Path to platform-tools>:$PATH  
```

* Either restart your terminal, or enter:  
```
source ~/.bash_profile  
```

* Ensure you can run adb by typing:  
```
adb  
```