# March 18th

# DevOps



**One of the major areas of DevOps is building and maintainting Pipelines**



**CI/CD Pipelines are supposed to**
- Build package
- Deploy Application in various environments
- Run the Automated Tests for each environment and Generate Reports

![image](https://github.com/user-attachments/assets/554bc1b1-e9d0-4626-a2d3-af0b6a113db5)


### Preview Terms
- Artifact: Build result is an artifact, the package is most important one to be preserved
- Repository: A storage location which can maintain history (i.e. versions or revisions )



# March 19th

### Version Control Systems (VCS)
- This is a source code repository which stores code and also the history which represents
    - the changes done
    - who has done it
    - when it was done
- Generally Version Control Systems are designed for multi users.
- Any VCS will have repositories which developers(users) will get a copy or equivalent to copy in their local workstation
- They get or make changes from/to VCS

![image](https://github.com/user-attachments/assets/662c2609-5c30-4e5e-8631-7a95afd66477)


### Generations of Version Control Systems
**Client Server:**
#### Examples:
- Subversion
- TFS
- ClearCase
- Perforce
- Distributed

#### Examples:
- Mercurial
- Git

#### Basic Design of Git
- In Git every one (client, server) have repositories
- IF you have to create a server you need to install same software as client (git) and for server features (USer management, Connectivity) - you can install additional components


![image](https://github.com/user-attachments/assets/eda8cebd-6f91-4fc3-8eba-0af692f6e932)


#### Problem:
- I have a huge room full of books, i want to send them to new home.

![image](https://github.com/user-attachments/assets/90b0a969-a4ec-4297-acbb-2fc5feafadb7)

# March 20


### Git

- Git has five stages, initially we will be focusing on three areas

![image](https://github.com/user-attachments/assets/6773bcc1-673c-4feb-83eb-fda1dd188ebb)


### Git Basic configuration

- This configuration is done to set username and email id of the author
- git config --global user.name "<your-username>"
- git config --global user.email "<your-email>"
- Our current focus areas


![image](https://github.com/user-attachments/assets/bd390232-93de-48a4-aad5-8e71cf621ee9)


## Local Repository

- Create a new directory in your system and cd into it
- Now execute git init to initialize a git repository


![image](https://github.com/user-attachments/assets/56815daa-a66d-4e4b-abfc-8415038fd73d)



## Working Tree

- This is area of work for us
- In this we make changes, add/delete files etc

![image](https://github.com/user-attachments/assets/55d7952d-cbca-49da-bf3e-938612f5c454)


### Staging Area

- This is area where the changes can be staged to be part of a commit

**Other things to know**

- **log:** This represents the history of the repo.
- **status:** This command represents what is your current status. For git the ideal status is working tree == local repo
- **Tracked and Untracked files:** Tracked files represent the files which were part of any commit i.e. they are part of git repo, whereas untracked files are not part of the repo yet.


# March 22

### Git contd

#### Overview

![image](https://github.com/user-attachments/assets/bc5abe2d-aa74-4908-b20a-e542cb956fa2)


- Lets create a new repo
- Git doesnot consider empty folders as change. Git considers only files as changes
- Every commit will have a unique commit id

![image](https://github.com/user-attachments/assets/1dc30b71-92cd-4c22-bcef-3a03c11919d7)


- In Git we have a concept of reference object, We have two reference objects
    - branch
    - tag

- In Git by default we are working on a branch called as master
- According to our understanding so far, A branch points to the latest commit


**Commands used**

```
git log
git status
git log --oneline
git restore --staged <file path>
```

![image](https://github.com/user-attachments/assets/97457670-6fd4-4fdb-bae2-1ce17f32f155)

- Git internally uses SHA1 hash for everything

- **Commit:** This is hash of changes, parent commit, author, date time, message

**For git**

- file: blob
- folder: tree

# March 23

### Git Contd..

**To Staging Area**

- Add all changes git add -A
- Add only modified files but not untracked

**ignoring files**

- To ignore certain files, in the root folder of repository create a file called as .gitignore
- To remove all untracked files from working tree git clean -fd .

**Git branch**

- [Refer Here](https://www.atlassian.com/git/tutorials/using-branches) for docs
- Branch always points to latest commit on it
- In Git default branch is master and now a days majority of the organizations have moved to main as default branch.
- To rename branch git branch -m <new-name>
- To create a new branch git branch <new-branch-name>

![image](https://github.com/user-attachments/assets/c555b725-ca87-4401-a62b-e03a8d50eb49)

- To checkout to a branch (HEAD pointing to other branch)

![image](https://github.com/user-attachments/assets/d586bde0-cb00-4645-86d5-984d2140a2fb)


![image](https://github.com/user-attachments/assets/0a5f801b-c419-40eb-afa3-52c39ae76f36)


- Now lets do a couple of commits

![image](https://github.com/user-attachments/assets/6d1992ac-19c4-4685-b5c3-9bdefa1c9d00)

![image](https://github.com/user-attachments/assets/404f1e65-f6bc-4eac-a305-e26cd23614e5)

- Lets checkout to main

#### Git Tag

- [Refer Here](https://www.atlassian.com/git/tutorials/inspecting-a-repository/git-tag) for docs
- Tag always points to a specific commit


# March 25

### Branches

- Bringing the changes from one branch to another
    - Merging
    - Rebase
    - Cherry-pick (specific commits not complete branch)
- [Refer Here](https://www.atlassian.com/git/tutorials/using-branches/git-merge) for merge documentation

### Lab Setup

- I have create a local repo to simulate the below graph

![image](https://github.com/user-attachments/assets/27b336a8-8531-4d39-8c48-a9b827e3c0e5)

### Merge Instructions

- Always check out to destination branch (branch which wants changes)

```
git checkout <destination-branch-name>
```

- Execute the command to merge from the source branch (branch from which changes are requrired)

```
git merge <source-branch>
```

### Fast Forward Merge

- Overview

![image](https://github.com/user-attachments/assets/08d3894f-2104-4171-8e91-7a2df5910318)

- Commands

![image](https://github.com/user-attachments/assets/2cd94180-5ae1-495f-be7e-fc9f90b1f61f)

### Merge (Standard)

- Overview

![image](https://github.com/user-attachments/assets/39756edd-667b-47e7-92aa-a4b8c0ef6663)

- use the same commands

### Rebase

- Overview

![image](https://github.com/user-attachments/assets/0d47547d-e428-4e10-98d0-70ce77a33da4)

- [Refer Here](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase) for docs.

- **Commands:**
      - checkout to destination or target branch git checkout <destination-branch-name>
      - rebase from source branch git rebase <source-branch>

![image](https://github.com/user-attachments/assets/da73e882-b6db-43dd-baf9-f62deb4a44d1)

### Merge-conflicts

- [Refer Here](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts) for docs

![image](https://github.com/user-attachments/assets/65131ef7-ccde-4410-8257-9d3dd90a04ce)
