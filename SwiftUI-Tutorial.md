**Overview**

SwiftUI is a framework that is still pretty new, having been released in 2019. It still uses the Swift language and Xcode but has a few differences in the way development works and looks.


**Getting Started**

![image](https://user-images.githubusercontent.com/60676890/234665633-529cf5a6-3884-4ea0-bb01-d51c51774806.png)

When creating your project in Xcode, the interface pull down menu will allow you to choose between storyboard and SwiftUI, and you will pick SwiftUI. "import SwiftUI" will already be in the first file that is automatically created, and you can copy paste that into any additional files that might need it later.

![image](https://user-images.githubusercontent.com/60676890/234666088-e26c907a-381e-4278-854c-ed701af1117b.png)




**Step by Step**
You will start off with a basic ContentView file that display "Hello World" with a small globe image on the live preview.

![image](https://user-images.githubusercontent.com/60676890/234666335-228f0431-8d8d-4c1d-9b2d-7a043f1d4407.png)

You can sort your project files in whatever way makes you comfortable, for tutorial purposes I created folders for the View, ViewModel, and Model since the MVVM is the typical design of a SwiftUI application.

![image](https://user-images.githubusercontent.com/60676890/234770192-b0c0c7a5-2ed8-4f5c-a874-1ec6eb0b9002.png)

We will need to create swift files under these folders for the different required screens and functions.


Here is the body of the ListView file where you will need to add any buttons you need, mainly the "add to list" and "edit" options.
![image](https://user-images.githubusercontent.com/60676890/234772036-e78c7a71-7556-4a3e-a3f8-4be74444f739.png)


In the ListViewRow swift file, you will create the little checkmark options to select and unselect items from the list.
![image](https://user-images.githubusercontent.com/60676890/234772488-de370875-407c-4f40-918f-c3ce5782eeb0.png)


Here is the design for the model part of the program, we declare some variables here such as the Strings for the text displays and Boolean for checking items.
![image](https://user-images.githubusercontent.com/60676890/234785612-93c28184-e0c7-4717-a298-19101cc5b68f.png)

Here is the ViewModel design where you can set up an array for the list of items and also include some default items if needed. 
![image](https://user-images.githubusercontent.com/60676890/234787209-13d0fea6-0968-4654-9a1b-6df208b4e332.png)

Also in the ViewModel is where functions are declared, these are some basic functions such as moving, adding, deleting, but there could be many more in an improved application.
![image](https://user-images.githubusercontent.com/60676890/234787628-bb433262-16d6-449e-b4ad-4bf40b9cdc07.png)


Here is the main body of the "add" screen in the AddView Swift file for when you want to add to the list, you want to make sure you have a textbox for the user to enter characters. You can also change the design of some of these, such as the textbox background color.
![image](https://user-images.githubusercontent.com/60676890/234771568-7f768578-937d-4bc0-8f2f-9b4b00fa563b.png)


**Conclusion**

This tutorial is a great start to learning a basic setup for a checklist application in Xcode using SwiftUI. While this might not be the exact path others use, it can be very organized compared to similar methods. This checklist application is pretty flexible in a way that you can continue adding many unique features in the future as this is just a basic idea. For example you could add dates and times and turn it into a reminder or alert app without having to start from scratch.

**See Also**

https://developer.apple.com/tutorials/swiftui

https://www.hackingwithswift.com/quick-start/swiftui

https://www.hackingwithswift.com/books/ios-swiftui/introducing-mvvm-into-your-swiftui-project




