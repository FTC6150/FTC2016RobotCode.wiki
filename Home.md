Welcome to the FTC2016RobotCode wiki!

#Setting up for Development#

I have created here a series of step that need to be followed to set up the development environment for this project.

1. Set up Android Studio (look up on the Android Studio site for help or click [here](https://developer.android.com/sdk/index.html)).

2. Download the zip file for the robot's new control system from [here](https://github.com/ftctechnh/ftc_app) (the link is on the right side of the page under the menu and it says download ZIP).

3. Unzip the dowloaded zip file called **ftc_app-master.zip** in the directory/folder that you wish to put the robot code in and it will unzip the file **ftc_app-master**.

4. Load up Android Studio. 

5. If your previous project opens up go to the **File > Close Project** so that the current window disappears and a new smaller menu window pops up. If it doesn't show your previous project just skip this step.

6. In the smaller menu that pops up click on **Import Project(Eclipse ADT, Gradle, etc.)** and navigate to your directory/folder that you unziped the **ftc_app-master** into and click on the project and then click on **OK**.

7. Ignore any warnings and alarms you get as I will lead you through how to get rid of them and have a functional project.

8. Now navigate to the **Tools > Android > SDK Manager** and open it up.

9. If your SDK Manager that opened up says Default Settings at the top left of the window then click on **Lauch Standalone SDK Manager (located at the bottom of the window)**. If your SDK manager does not say Default settings in the top left then skip this step.

10. At This point you should see the SDK Manager which is white and contains lots of option with checkboxes to the left of the options. Click **Deselect All** at the bottom of the window.

11. Now navigate to the tools folder at the very top and check the box next to **Android SDK Build-Tools**
which says **21.1.2** under the **rev** column. Then navigate down to the folder called **Android 4.4.2(API 19)** and the check the box next to it. **If you are windows make sure to navigate down to the Extras folder and check the box next to Google USB Driver.**

12. Click on **install packages** in the bottom right and then accept all the license information and click **install**.

13. Once the install finishes, restart Android Studio and open up the project again and it should be go to go for some **crazy robot fun**.

Try reading the readme at the bottom of the link [here](https://github.com/ftctechnh/ftc_app) because it explain what you are getting from the downloaded zip file in detail such as tutorials and documentation and PDFs that explain the programming and mechanical changes that are happening this year.