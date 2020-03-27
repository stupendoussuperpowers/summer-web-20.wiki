
Repository for IECSE Web Summer Project 2020, contains the resources as well as links to help you with the tasks.

# Introduction to Git and Github
- Git is an open-source system, that is used for version control while developing software. It is used for tracking changes, and is meant for easy collaborations.
- Github is where you can host your git repositories, and collaborate using git on the internet. Github can be used from the browser or from the git command line.

# Installation
 - Instructions to install git on Linux, MacOS and Windows can be found here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

# Setting up this repository on your computer
 - Open Git Bash and create a new Folder on your computer, using `mkdir summer-web-20`
 - Clone the repository using `git clone https://github.com/stupendoussuperpowers/summer-web-20.git`
 - Move to this directory using `cd summer-web-20`
# Instructions
 - Create a new branch with your name using the command `git checkout -b <branch-name>`, with branch name in format
 	`<first-name>"-"<last-name>`. eg.- `git checkout -b <your-name-here>`.
 
 - All commits should be made to your own branch, **Never commit to master**. To prevent this always check what branch you're on before committing any changes, command to check current branch `git branch`, command to checkout(change to) a branch, `git checkout <branch-name>`.
 
 - To pull solutions after they are uploaded to master, change branch to master and do a git pull.  
 	`git checkout master`  
 	`git pull origin master`
 
 - Steps to submit your code.
 	* Add files to be committed using the command `git add .` (the "." after add means all files in the current directory will be added)
 	* Add a descriptive commit message for the same. Command- `git commit -m "<msg>"`.  
    Format - `Task #<task-no.> : description`. Mention any errors or issues in the code in the commit message, if any.
 	
  * Finally, push your code. command - `git push origin <branch-name>`
  

 	```
    git checkout -b <your-name-here> // you only need to run this command once, to create your branch
 	git checkout <your-name-here>	// to make sure you are in your own branch
 	git add .	// adds all files and subfolders to be committed in the current directory
 	git commit -m "Task #0: description"
 	git push origin <your-name-here>
    ```