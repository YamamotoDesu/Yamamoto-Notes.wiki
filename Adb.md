## How to set up Adb 

<img width="889 src="https://user-images.githubusercontent.com/47273077/159111080-e66740d2-17ac-44c9-a8ee-4be9be2b4dc6.png">

Adding a path variable is done using the terminal on Mac/Linux.
Ex.
```
export PATH=$PATH:/Users/yamamotokyou/Library/Android/sdk/platform-tools
```

Open a Terminal
Create a .bash_profile file if you don’t have one already. This is a configuration file for bash) - it’s executed when you start bash:
touch ~/.bash_profile
Open up the ~/.bash_profile file in your preferred text editor:
open ~/.bash_profile
Add the following to your .bash_profile file and save:
export PATH=<Path to platform-tools>:$PATH
Either restart your terminal, or enter:
source ~/.bash_profile
Ensure you can run adb by typing:
adb
