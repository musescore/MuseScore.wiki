To test a pull request, open the pull request (in this example, we will look at [#13629](https://github.com/musescore/MuseScore/pull/13629)). Scroll down till you see one of the following

![image](https://user-images.githubusercontent.com/88136054/195996786-e799858a-b914-4139-a90a-0fe0f852496c.png)


Or you might see this,

![image](https://user-images.githubusercontent.com/88136054/195996718-eb4f2302-9456-42b8-89cb-59e9f25de59b.png)

Click on the green checkmark (or sometimes it might be a red cross) and you should get a list of tests like this

![image](https://user-images.githubusercontent.com/88136054/195996874-c17c237a-a30d-44c5-9c0d-36a755d276c6.png)

Or like this

![image](https://user-images.githubusercontent.com/88136054/195996863-9b30d3a4-b784-4df7-80ae-b79be0ce511e.png)

If you are testing to see if a PR is working, then you should click on one of the following (according to your system):

![image](https://user-images.githubusercontent.com/88136054/195996942-943b46b3-0c71-4632-b1ef-9e286f4358a8.png)

**There are other Windows tests, but those are not the ones you want**

Now, you should be on a similar looking page. Click on Summary in the top left corner

![image](https://user-images.githubusercontent.com/88136054/195997394-cf047389-7513-460c-b158-9d8e98dbcc33.png)

Finally, scroll down to the Artifacts section where you should be able to see the following

![image](https://user-images.githubusercontent.com/88136054/195997463-a7a251b9-bf7f-482b-ab9d-770c60868320.png)

Click on that link and download and save the zip. Then extract its contents. Find the correct file. In case of Linux, it will be an AppImage. For other operating systems, search for something along the lines of MuseScore4 and open that executable file