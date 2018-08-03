## Pre-requisites
Before you import the code make sure you've set up your Eclipse environment as explained in [[Setting up the Eclipse Environment|Setting-up-the-Eclipse-Environment]]

## Importing the code from the Git repository
The Archi code is stored in a <a href="http://en.wikipedia.org/wiki/Git_%28software%29">Git</a> repository at GitHub. You need to import a copy of the code into your Eclipse workspace. The code consists of a number of plug-ins or "projects".
        
The (read-only) URI for the Archi Git repository is:
<a href="https://github.com/archimatetool/archi">https://github.com/archimatetool/archi.git</a>

## Importing the code with the inbuilt EGit in Eclipse

1. From within Eclipse choose "File -> Import..."
2. In the wizard select "Git -> Projects from Git". Click "Next"

![import_git1](https://user-images.githubusercontent.com/600504/43650944-fc772dfe-9738-11e8-9e6d-a18a086f4f69.png)

3. Select "Clone URI" and then click "Next"

![import_git2](https://user-images.githubusercontent.com/600504/43651064-45a7a31e-9739-11e8-8e0c-eace500d7a0c.png)

4. Add the details for the repository's URI (see above) and then click "Next"</p>

![import_git3](https://user-images.githubusercontent.com/600504/43651095-5ac98d70-9739-11e8-87d9-b2443d4cf892.png)

5. Ensure that the "master" branch is selected (ignore all other branches taht you may see) and then click "Next"</p>
6. Choose a directory where you wish to store your local copy of the code and then click "Next"</p>
7. The code will be cloned and downloaded from the repository. This may take some time. When this is done, choose "Import existing projects" and then click "Next." </p>
8. Import all of the projects and then click "Finish"</p>
9. Your workspace should now contain all the projects (note - the actual projects may differ to those shown in this screenshot depending on how recent the code is):

You're not done yet! You'll see that the various projects have red crosses on them. We need to fix that in the next stage.

## Importing the projects into Eclipse

1. Choose "File->Import..." from the main menu in Eclipse
2. Select "General" and "Existing Projects into Workspace"
3. Select the root folder containing the Archi Projects that you got from the Git repository
4. Select all the Projects
5. Click "Finish"


## Next Steps
Now you are ready to move onto the next stage, [[Running and Debugging Archi|Running-and-Debugging-Archi]].