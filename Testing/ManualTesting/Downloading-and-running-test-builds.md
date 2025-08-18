## Summary
- [Downloading Nightly Builds]
- [Downloading Builds from Pull Requests]
- [Running test builds]

## Downloading Nightly Builds
[Downloading Nightly Builds]: #downloading-nightly-builds

Every night, a test build is created from the very latest development version of MuseScore. You can download these test builds from the following server: https://ftp.osuosl.org/pub/musescore-nightlies/.  
<img width="600" alt="Scherm­afbeelding 2022-10-15 om 22 05 37" src="https://user-images.githubusercontent.com/48658420/196005682-840b1c84-3a4a-4c94-b7f0-ac47e1e58183.png">

Under "4.x (master)", click the "Nightly" link for your OS. (**Important:** don't use the "beta" link; currently, that only leads to a very outdated version.)

This should bring you to a page like this:  
<img width="600" alt="Scherm­afbeelding 2022-10-15 om 22 06 04" src="https://user-images.githubusercontent.com/48658420/196005695-ea32bae2-5f0e-4854-a0d0-a0a2b84bd3a8.png">

The builds are sorted by date; the newest one is at the top. You can also simply use the build called "Latest", which always points to the latest build.

## Downloading Builds from Pull Requests
[Downloading Builds from Pull Requests]: #downloading-builds-from-pull-requests

New fixes and changes are offered through [Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). This allows us to review and test the changes before they are promoted to the master branch.

When a developer opens or amends a Pull Request, a test build is created. This enables you to run their code without having to compile it yourself. But don't forget, their code hasn't been approved yet, so only do this if you trust the developer in question.

In order to download the test build:
 
1. [Sign in](https://github.com/login) to your GitHub account (it's free to [create one](https://github.com/signup) if you need to).

2. Navigate to the web page of the Pull Request. Here, we will use PR [#13774](https://github.com/musescore/MuseScore/pull/13774) as an example.

3. Switch to the "Checks" tab at the top of the page:  
    <img width="720" alt="Scherm­afbeelding 2024-08-20 om 14 05 28" src="https://github.com/user-attachments/assets/48892f44-4634-42cd-8dbd-9f62641c7ba8">

4. In the side bar, you should see among others:

    - Build: macOS
    - Build: Linux
    - Build: Windows

    You may need to scroll a bit to see them.

    Click the one corresponding to your OS. (Click on the name itself; _not_ on the little '>' icon in front of it, nor the `build_mu4` line below it.)

    Example for Windows:  
    <img width="720" alt="Scherm­afbeelding 2024-08-20 om 14 52 36" src="https://github.com/user-attachments/assets/476d2b9a-871c-49c5-8479-fae65bc98a08">


5. This should bring you to a page like this:  
    
    <img width="720" alt="Scherm­afbeelding 2024-08-20 om 14 55 17" src="https://github.com/user-attachments/assets/662af618-c7fd-4420-ab69-c668935c2b5d">


6. At the bottom of this page, in the "Artifacts" section, you should find a download link to download the test build:  
    
    <img width="720" alt="Scherm­afbeelding 2024-08-20 om 14 56 01" src="https://github.com/user-attachments/assets/417d67f1-4646-438a-86df-95dddb20ecea">


    If you can't click the artifact link then either the artifact has expired (they are deleted after 90 days) or you are not signed in to GitHub.


## Running Test Builds
[Running Test Builds]: #running-test-builds

Remember, test builds contain code that has not yet been checked and approved by our internal team. Only run test builds if you trust the developer in question. Always keep an external backup of important files.

### Linux

On Linux, the (unzipped) download is an AppImage. You can use it like any other AppImage.

### Windows

1. Extract the downloaded .zip file.
2. This should result in a .7z file. Use the [7-Zip](https://www.7-zip.org) tool to extract this file.
3. In the resulting folder, go to the `bin` subfolder, and double-click `MuseScore4.exe` to run it.

> [!NOTE]
> Nightly builds and builds from Pull Requests are not "installed"; you can simply run them. This helps to keep your computer clean, and to ensure that test builds don't interfere with stable builds.

### macOS

0. For Pull Request builds only: if the downloaded file is a .zip file, unpack it (for example using macOS's built-in Archive Utility). Otherwise, your browser has already unpacked it for you. Open the resulting folder.
1. Open the .dmg file. You should see something like this:  
    <img width="512" alt="Scherm­afbeelding 2022-10-15 om 22 48 35" src="https://user-images.githubusercontent.com/48658420/196006986-56f38d25-1062-4487-b9a2-40e85321326c.png">
2. To keep your applications folder clean, it is recommended that you _don't_ drag the MuseScore icon to your Applications folder.
3. Double-click the MuseScore icon to run the test build.

For Pull Request builds, some additional effort is required. To save resources, these builds are namely not "notarized" by Apple, even though they are (usually) just as safe as other builds. This causes an error message like this (sorry for the Dutch screenshot):
 
<img width="256" alt="Scherm­afbeelding 2022-10-15 om 22 59 05" src="https://user-images.githubusercontent.com/48658420/196007330-c63dfb37-eb6b-47b3-8807-b783449b4926.png">

Click "Cancel", then right-click or <kbd>Control</kbd>+click the MuseScore icon, and chose "Open".
 
<img width="500" alt="Scherm­afbeelding 2022-10-15 om 23 00 31" src="https://user-images.githubusercontent.com/48658420/196007377-96ee221b-2b16-45a8-93b4-d4f6a3ec65e0.png">

In older versions of macOS, the error dialog should reappear, but time with an _"Open anyway"_ option. Click this option.

Since around macOS 15 Sequoia, the _"Open anyway"_ option no longer appears. Instead, you need to go to the **Apple menu > System settings > Privacy & Security**, scroll down to **Security**, and you should see an option to allow the untrusted app you just attempted to run.

> [!NOTE]
> The allow untrusted app option disappears around 30 minutes after you try to run the untrusted program. If you don't see it, you need to double-click on the untrusted `.app` again, then go back to **System settings > Privacy & Security**.

> [!TIP]
> You'll have to repeat the above steps with each new build you want to run. To avoid this, you could run this command in Terminal:
> ```Bash
> # UNSAFE! Don't do this!
> sudo spctl --master-disable     # Disables macOS Gatekeeper.
> ```
> Then go to **System settings > Privacy & Security** and you should now see an option to allow applications from _"Anywhere"_, instead of just the App Store and trusted developers. However, you should think carefully before doing this because it will enable all untrusted software to run on your Mac, including viruses and ransomware, etc.