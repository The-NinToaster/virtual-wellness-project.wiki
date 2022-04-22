# Usage of this fork

This fork hosts some fixes and commits regarding exclusively for hosting. 

The website is built upon this fork. This fork must be kept up with commits on `main` on the upstream to be reflected on the deployed website. 

# Deploying from this fork

There are two ways to deploy from this fork. 

The first one involves connecting this repository to Heroku (the way it used to be). As of the time of writing this there has been a serious bug regarding access rights with accounts connected to Heroku so this method may not work. 

The second method is through the Heroku CLI. 

Before going into this, please read about repositories with multiple remotes: https://www.cloudsavvyit.com/2464/how-to-use-git-with-multiple-remote-repositories/ 

and familiarize yourself with commandline git: https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html


To do this, follow these instructions: 

1. Clone this repository 
2. Download and Install the Heroku CLI https://devcenter.heroku.com/articles/heroku-cli
2. Log in to the Heroku CLI 
3. open a terminal and go to the cloned repository folder 
4. From there, run `heroku git:remote`, which will add a new remote upstream. 
5. To deploy from the latest local commit, run `git push heroku`
6. To push any changes to the repository, run `git push origin`

From here, any changes pushed to the `origin` remote will go to the repository in github, and any changes pushed to the `heroku` remote will go to the copy of the repository heroku has, build it and deploy it. 

If you can't remember what remote has which alias, run `git remote -v`. 

# Keeping the Fork up to date 

Doing this is simple. The easiest way is to go to the webpage of the repository on GitHub and at the top you will see this dialog: 
![image](https://user-images.githubusercontent.com/31828869/164575828-46bab9f5-b606-4a8f-ad6f-eb4427c43c67.png)

You can fetch any commits you are behind from UPEI-Android/virtual-wellness-project by pressing the Fetch Upstream Button. However, do not merge any commits from this fork to the upstream unless absolutely necessary! This fork is meant to be some commits ahead. Of course, for any harmless changes, syncing the forks together is okay. For bigger fixes please open a pull request and have it compare across forks.  

