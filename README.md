Git & GitHub Basics
This section explains the basic concepts of Git and GitHub and the commonly used commands required to manage code repositories.

1. What is Git?
Git is a distributed version control system used to track changes in source code during software development.

Features
Tracks changes in files

Allows multiple developers to collaborate

Maintains version history

Helps revert to previous versions if needed

Benefits
Easy collaboration

Safe code management

Backup of project history

2. What is GitHub?
GitHub is a cloud-based platform used to host Git repositories online.

It allows developers to:

Store code remotely

Collaborate with other developers

Manage projects

Track issues and updates

GitHub integrates with Git to allow developers to push and pull code from remote repositories.

3. Creating a GitHub Account
Steps to create an account:

Go to the GitHub website.

Click Sign Up.

Enter your email, username, and password.

Verify your email.

Your GitHub account will be created.

Once created, you can create repositories and upload your projects.

4. Using Git
Git is used through the command line or tools like VS Code.

Common Git operations include:

Initializing a repository

Tracking files

Committing changes

Pushing code to GitHub

5. Configuring Git
Before using Git, you should configure your username and email.

Example:

Bash

git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
This information is attached to your commits.

6. Git with VS Code
Visual Studio Code provides built-in Git support.

Features include:

Source control panel

Commit changes

Push and pull repositories

View file differences

This allows developers to manage Git operations directly inside the editor.

7. Git Clone Command
The clone command is used to copy a repository from GitHub to your local machine.

Example:

Bash

git clone repository_url
Example:

Bash

git clone https://github.com/username/project.git
This downloads the complete repository to your system.

8. Git Status Command
The status command shows the current state of the repository.

Example:

Bash

git status
It displays:

Modified files

Untracked files

Files ready to be committed

9. Git Add Command
The add command moves files to the staging area.

Example:

Bash

git add filename
Add all files:

Bash

git add .
This prepares the files to be committed.

10. Git Commit Command
The commit command saves changes permanently in the repository history.

Example:

Bash

git commit -m "Added new feature"
The message describes the changes made.

11. Git Push Command
The push command uploads local commits to GitHub.

Example:

Bash

git push origin main
This sends your code to the remote repository.

12. Git Init Command
The init command creates a new Git repository in a folder.

Example:

Bash

git init
This initializes the folder for version control.

Basic Git Workflow
Typical workflow when uploading a project:

Bash

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin repository_url
git push -u origin main