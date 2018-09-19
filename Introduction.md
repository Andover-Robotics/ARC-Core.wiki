# Welcome to ARC-Core!

ARC-Core is a shared codebase for Andover Robotics that includes helper classes, functions, and system abstractions. This page will guide your installation and initialization of ARC-Core for your team.

_Problem with this page? [Create a new issue.](https://github.com/Andover-Robotics/ARC-Core/issues/new)._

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

At the welcome page of Android Studio, select _Check out project from Version Control_, and select _GitHub_ at the dropdown (or alternatively, select _Git_ and click _Log in with GitHub_ at the left bottom corner).

Then, after setting _Auth Type_ to _Password_, type your credentials and click _Login_.

You will be prompted to select a repository to clone. Pick the repository you have just forked, and press _Clone_.

Android Studio
## Testing our Examples

If you would like to view our examples for the `DriveTrain` class, navigate to the `com.andoverrobotics.core.examples` package. You can use the following file tree to help you find it:

![Package located under TeamCode/java](https://i.imgur.com/Eq65P3k.png)
