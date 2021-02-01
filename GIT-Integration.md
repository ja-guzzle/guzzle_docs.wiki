## Table of Contents
* **[Background](#background)**
* **[Data-ops in Action](#data-ops-in-action)**
* **[Versioning](#versioning)**
* **[Integrating Guzzle with Github](#integrating-guzzle-with-github)**
* **[Registering the OAuth application in Github ](#registering-the-oauth-application-in-github-)**
* **[Creating the repository](#creating-the-repository)**
* **[Integrating Git in Guzzle](#integrating-git-in-guzzle)**
* **[Versioning in Guzzle](#versioning-in-guzzle)**
* **[Overview](#overview)**
* **[Git actions from Guzzle](#git-actions-from-guzzle)**
* **[How to use Gitflow in Guzzle.](#how-to-use-gitflow-in-guzzle.)**
* **[Overview](#overview)**
* **[How to work with Gitflow in Guzzle and Github](#how-to-work-with-gitflow-in-guzzle-and-github)**
* **[Create release package from Github](#create-release-package-from-github)**
* **[Conclusion ](#conclusion-)**


## Background
### Data-ops in Action
![image](https://guzzledevops.blob.core.windows.net/github/d12e694d75bd885dd2cd4e030959418c.png)

### Versioning
1. Versioning of job definition is the most important element of Innovation pipeline
![image](https://guzzledevops.blob.core.windows.net/github/dac096db26236e5e9bd6ca665857581e.png)
1. Guzzle builds in a native support for Git to enable wide range of git-flows which organization may desire
1. Considering all the job definitions in Guzzle are captured as plain transparent yml files, this can easily be versioned, reviewed and merged if there are concurrent development
1. Like application software development even for data engineering job configs, Git integration should only be ENABLED in the non-production environment. The purpose is to let developer make the config in separate feature or release branches , test them and push to final master branch and subsequent environment like production.  


## Integrating Guzzle with Github
Integrating a git repository for your Guzzle installation will entail following:
### Registering the OAuth application in Github 
1. For every Guzzle instance (or Guzzle installation) you will be required to register OAUth application in Github
![image](https://guzzledevops.blob.core.windows.net/github/fd2e2f1ce6096b19855cd391dce54fe7.png)
1. Enter all the required details namely: 
```

Application name: guzzlemp4-dev
Home Page: https://guzzlemp4.southeastasia.cloudapp.azure.com:8082/
Redirect URL: https://guzzlemp4.southeastasia.cloudapp.azure.com:8082/integration/git
```
![image](https://guzzledevops.blob.core.windows.net/github/6211d3a6b0b4c55bfa2383dd83f93a20.png)
1. Once Application is registered, Github shall provide you the details of Client ID and Client Secret
![image](https://guzzledevops.blob.core.windows.net/github/46f98a803fdb5f2d55378cfbe7f4bb96.png)

**Note:** The OAuth application can be created under the individual or organization
### Creating the repository
1. You can create a repository in Github or use existing repository. 
1. The repository can be created under individual's account or organization
1. Guzzle supports both private and public repositories
1. To create repository, login to Github account, go to Repositories and click New. Ensure the repository is initialized.
![image](https://guzzledevops.blob.core.windows.net/github/f67e3618bda72fb82aa2281ec5c026d2.png)
1. Also ensure that user account that shall be used to integrate git with Guzzle should have "Name" defined in public profile:
![image](https://guzzledevops.blob.core.windows.net/github/feeae8b1338f471f888e1572847fd83b.png)
**Note: ** This repository can be either in the same user or organization as the OAuth Application or not. Both OAuth  and repository are independent component of the setup

### Integrating Git in Guzzle
1. Login to Guzzle using userid which has Admin role and go to Git settings
1. Enter the Client ID, Client Secret and Redirect URI and click on "Enable Git"
![image](https://guzzledevops.blob.core.windows.net/github/b605167e00ca5da83d8f5fb37c2ca79f.png)
1. This will redirect you to login to Github and authorize the OAuth application: guzzlemp4-dev to be able to access the public and private repositories in your account (personal repository) or those owned by your organization.  Permit this access
![image](https://guzzledevops.blob.core.windows.net/github/37bca1ffe513e26cde9df9fde8d8c2aa.png)
1. After OAuth flow (authorization), you will be directed to Guzzle. Enter the repository owner (this could be individual's account or organization) and tab-out. This will refresh list of repositories that are accessible under that owner
![image](https://guzzledevops.blob.core.windows.net/github/d657c53028fdd8ff6c578917bf2c3705.png)
1. After you select repository, Guzzle will prompt to select the Collaboration branches to be used. Once done click on Enable GIT
![image](https://guzzledevops.blob.core.windows.net/github/67f5815c0e2ce1b47a3f973741df55b9.png)
1. Once enabled you will notice in Job Config screen, Guzzle shall show Git setting option on Top Right
![image](https://guzzledevops.blob.core.windows.net/github/3a7ee8b51298705812426c016f98ca5a.png)
1. Also Guzzle will commit all the existing configs into the github repository  and you should see following folders showing up in the repo. Do take note that Guzzle will only clone the files in $GUZZLE_HOME/confg/default configs (which does not include spark and phsyical end points):
![image](https://guzzledevops.blob.core.windows.net/github/a93ec235e5f40b17791c8c39b8d537b4.png)
1. When working on Guzzle once GIT is enabled, user will will be able to view the configs in Default mode but all edits will be enforced via Git mode. This enforces all configs get versioned. When in Git mode every config changes that is done in Guzzle will end up getting commited to git repo cloned locally (a local clone is done on guzzle vm for every user session) and then pushed to server (Github)
![image](https://guzzledevops.blob.core.windows.net/github/86ea6b7493cf81b0427efb56e2bf588d.png)

## Versioning in Guzzle
### Overview
1. Every user that is logging in to Guzzle will use his/her personal github account to enable Guzzle to work on the git repo configured in guzzle env.  
![image](https://guzzledevops.blob.core.windows.net/github/ba424d6d76dcad281ae91fc78ae3a0cd.png)
1. The user will have to have access minimum contributor permission to the repository that is configured in Guzzle's GIT setting to be able to save and push the changes .
1. User will be asked to Authorize OAuth app defined above to access the repositories which user has access to. All the configs saved by this guzzle user  will be comitted and pushed to githug using the github account account that will be used in authorization flow
![image](https://guzzledevops.blob.core.windows.net/github/7a5b804a3a27e05069657bf53e684281.png)
**Note: ** As part of Authorization flow, access token is generated and stored in guzzle repo for the user. 

### Git actions from Guzzle
1. All the changes done by user will Saved into Guzzle repo. The commits are tracked using users' own user id
![image](https://guzzledevops.blob.core.windows.net/github/cdaa2e9d3b9a889eebb856282847f56b.png)
![image](https://guzzledevops.blob.core.windows.net/github/9b94a8a30909168e788762eedfa08d39.png)
1. User can always create feature branches from within the Guzzle and make the changes in these branches
![image](https://guzzledevops.blob.core.windows.net/github/2afc7014cc52b633e517f9ad0f12e9f7.png)
![image](https://guzzledevops.blob.core.windows.net/github/772356c1048213fd1f75e4595ff28442.png)
1. User can also request pull request from guzzle to merge the feature branches to master or collaboration branch configured in guzzle
![image](https://guzzledevops.blob.core.windows.net/github/2923929f8f4976337816c433f6026542.png)
This brings users to github allows user to review the commits and submit pull request
![image](https://guzzledevops.blob.core.windows.net/github/6a05b0a06a6ffc0f17b946bbfe69cacf.png)
1. User can also pull the latest repository before making any changes to ensure he/she can see the latest changes which are present on github 
![image](https://guzzledevops.blob.core.windows.net/github/ef100f4253d84b35cfafe7126841f45e.png)
![image](https://guzzledevops.blob.core.windows.net/github/e2df3f262f6af2c884c600b045ea1367.png)
1. If there are conflicts (in cases where multiple users are working on same branch), Guzzle shall prompt conflict dialog if the two user are making conflicting changes on same job yml
![image](https://guzzledevops.blob.core.windows.net/github/b72ec45b79238447a3572290f97ccf3f.png)

## How to use Gitflow in Guzzle.
### Overview
![image](https://guzzledevops.blob.core.windows.net/github/b010a418b331d08dd6b9a3406862bf58.png)
1. Gitflow is widely adopted workflow for collaborative development of large software, code view and managing the branches. Gitflow is described [here](https://datasift.github.io/gitflow/IntroducingGitFlow.html#:~:text=GitFlow%20is%20a%20branching%20model,and%20scaling%20the%20development%20team). Its full proof and should be applicable for most project of any size
1. The data projects can simply use this as-is with exception of not using release branches (explained below)
1. master branch is only updated through pull request (instead of direct commits)
1. Team lead has access to merge into develop branch after code review or is allowed to commit into develop branch
1. master branch is updated upon deployment of enhancements or any hot-fix are in production (in future such deployments may happen by CD pipeline and the commit is done via them)
1. All the changes done optionally in feature branch created from “develop” (for enhancements) ; or directly in develop branch. Hotfix branch created on need basis to make production fixes. Recommended to use feature branches if possible. 
1. develop and master are long lived branches. hotfix, and feature are short-lived. Release branches are required if the testing cycle are long and "develop" branch has to move to next major release
1. In most projects there will not be design and build of parallel releases, the testing (SIT/UAT) fixes will be done directly in develop branch for current release till the release goes to production 
1. The develop branch shall be tagged for every release into  to QA env for (SIT and eventually for QA and Prod – once respective testing is successful)
1. The hot-fix will use the same CD pipeline as main release with assumption that there is NO ongoing release being tested in SIT/QA
1. The structure of git repo will mirror the target directory structure in Guzzle VM to keep the deployment simple as unzipping the tar-gz

### How to work with Gitflow in Guzzle and Github
1. Make "develop" as the collaboration branch in Guzzle's GIT setup  
![image](https://guzzledevops.blob.core.windows.net/github/af6b567ab54dda52015cb69fb571bf24.png)
1. Restrict the master and develop branches so that restricted people can push to it (in Github)
![image](https://guzzledevops.blob.core.windows.net/github/1e8d4c72467cab97da1a17dafa00207a.png)
1. master branch should be configured to enforce pull request review before merging. Same can be done for develop branch if we want to enforce feature branches (in Github)
![image](https://guzzledevops.blob.core.windows.net/github/a9728d2f1d3d5af537436e72d757f583.png)
1. The feature branches on  develop can be created directly from guzzle once "develop" is setup as collaboration branch in Guzzle 
![image](https://guzzledevops.blob.core.windows.net/github/a6d9929c995ded20322952f0400599b2.png)
1. hotfix branches can be crated from master branches again from guzzle. Ensure current branch is "master". This is typically done when we want to do hotfix on production code which is what master branch is carrying (remember that master branch always represent's production code- not current release)
![image](https://guzzledevops.blob.core.windows.net/github/e511b406e27f496a2e370570e8f44516.png)
1. Pull request can be raised for any branches (by activating that branch and clicking on Setting ) from Guzzle. The target branch to merge to can is always develop which can be changed in github ui: 
    - feature->develop: for merging the changes from feature branch to main release branch which is "develop"
    - hotfix->master (to merge the changes of hotfix to master once the code is deployed)

    ![image](https://guzzledevops.blob.core.windows.net/github/e7fc5fc5177ef0a0335fddaad5a95a27.png)
    ![image](https://guzzledevops.blob.core.windows.net/github/b49104a6628084b4fdd65aed1052d85b.png)
    - hotfix->develop (to merge the code from hotfix to current deveop branch so that the fix is part of current release codeline) 

    ![image](https://guzzledevops.blob.core.windows.net/github/c1a87eef7f8986aa31d40acc64954482.png)
    - develop->master : upon releasing the release/enhancement which is being tested and build develop to production 
1. Any branches can be deleted from guzzle - specially the short-lived branches like hotfix and feature. Make sure the branch to be deleted is not acive (example in below we have made develop as active, but it can be any branch other than hotfix2 which is to be deleted). Wait for few second for Guzzle to show notification that branch is deleted
![image](https://guzzledevops.blob.core.windows.net/github/4293e7875bd7e64e8d38d5ce4cbb6c63.png)

## Create release package from Github
1. Release package can be created by using Github to download delta config changes between current master branch and develop branch in
1. The zip folder can then be promoted to production (or next higher environment) and unzipped inside $GUZZLE_HOME/conf/default
1. While the migration steps above will move any datastore defined in non-prod to prod, the connection information of same will have to be configured manually in production environment.
1. Like connection information as stated in above point, also computes configurations in guzzle are assumed to independent between prod and non-prod and and hence they have to be defined manually 




## Conclusion 
1. Guzzle native integration with Github allows developer to seamlessly version the config as they make the changes from Guzzle UI
1. Ability to work with specific branches created wither in github or within guzzle and able to submit pull request makes it easy to achieve git-workflows which organization make desire to







