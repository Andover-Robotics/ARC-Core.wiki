# Welcome to ARC-Core!

ARC-Core is a shared codebase for Andover Robotics that includes helper classes, functions, and system abstractions. This page will guide your installation and initialization of ARC-Core for your team.

_Problem with this page? [Create a new issue](https://github.com/Andover-Robotics/ARC-Core/issues/new)._

## Prerequisites

Before proceeding, your computer must have the following:
* The latest version of [Android Studio](https://github.com/ftctechnh/ftc_app/wiki/Installing-Android-Studio) or IntelliJ IDEA with the Android plugin
* A USB-A port for wired uploads (the rectangular one, where orientation matters)

You must also have a personal GitHub account in order to contribute to your team's code. [Sign up here.](https://github.com/join)

## Disable Instant Run

It is imperative that you disable Instant Run in Android Studio before uploading. Follow [this guide](https://github.com/ftctechnh/ftc_app/wiki/Disabling-Android-Studio-Instant-Run) to disable it.

## Fork our repository

Press the "Fork" button on the top right of [our repository](GitHub.com/Andover-Robotics/ARC-Core) to fork it. The forked repository should belong to the team's organization. Note that each team should have **one** fork.

## Import the project into Android Studio

When Android Studio first starts, it will prompt you to install the Android SDK and the emulators. Select the _Standard_ setup type.

![Selecting the Standard setup type](https://i.imgur.com/37vKnIu.png)

Unless you plan to do additional Android development on your own, follow the configuration below in order to save storage space.

![Untick _Android Virtual Device_ and _Performance_](https://i.imgur.com/Vv1woiw.png)

Android Studio will eventually install the libraries you have selected. This will take a while. Afterwards, you will be greeted with the startup screen. Select _Check out project from Version Control_, and select _GitHub_ at the dropdown (or alternatively, select _Git_ and click _Log in with GitHub_ at the left bottom corner):

![Android Studio startup menu](https://i.imgur.com/hET9mjd.png)

Change Auth Type from _Token_ to _Password_, and enter your GitHub account credentials.

![Logging in with GitHub](https://i.imgur.com/tGtL7S2.png)

If the entered credentials are correct, the following dialog will be shown. Ensure that you are either the owner or a collaborator of your team's repository. Then, select the team repository using the URL dropdown (highlighted), choose a local location to store your team's code, and click _Clone_.

![Repository selection dialog](https://i.imgur.com/Mxf2PX2.png)

If Android Studio prompts you to import an existing Gradle project, do so. It will perform a Gradle build:

![Performing the Gradle build](https://i.imgur.com/eC1IwFn.png)

During the Gradle build, errors like the following may occur:

![Missing target error](https://i.imgur.com/3SIEPtN.png)

Whenever you encounter these errors, clicking on the tip below the error will usually solve the problem. You may also encounter the following dialog:

![Gradle Update recommended](https://i.imgur.com/fmnewZn.png)

Newer Gradle versions are okay, but make sure that Instant Run is turned off before uploading.

Within 1 minute, the Gradle build should be complete.

## Testing our Examples

On the left side of Android Studio you will find the Project tab. If your Gradle build succeeded, you may navigate to our Drivetrain usage examples:

![Package located under TeamCode/java](https://i.imgur.com/VOeVYsc.png)

To open a Java class, perform a double click on it. To upload it onto the Robot Controller **(NOT the Driver Station. Double check!)**, plug the phone into your computer and click the *Run* button at the top right corner:

![Uploading code](https://i.imgur.com/8FLTYKG.png)