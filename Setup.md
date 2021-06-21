# Introduction

Basic instructions for how to get yourself setup and using the auto-docker in your own environment.  Should be doable in under an hour.

# Steps
## 1. New Repository
### A. Generate new Repo
You should start by forking this repository with the "Use this Template" button, making sure to **NOT** select the option for _Include all Branches_, which should create a new repository with just the develop branch.  You should rename this fork to something better matching your own needs.  The CI should fail at this point, so it can be ignored.

### B. Setup badges
In the _README.MD_, you should now update the badges to reflect your repository, on lines 4 and 5.  To do this, replace the references to "https://github.com/utsw-bicf/auto-docker" with "https://github.com/YourOrganization/YourNewRepoName".  You may also at this point wish to add or change any other relevant information in the _README.MD_ pertinent to either your organization or planned use of this repository.  This is most easily accomplished with the following script:
```sh
# GitHub username or organization name (change from utsw-bicf)
OWNER=utsw-bicf
# Repository name (change from auto-docker)
REPO=auto-docker

# Perform substitutions
sed "s/utsw-bicf\/auto-docker/$OWNER\/$REPO/g" README.md > tmp && mv -f tmp README.md

```

### C. Setup relations.yaml
Rename _template_relations.yaml_ to overwrite _relations.yaml_.

### D. Create A New Branches
Commit and push your changes, then fork this updated branch into a new branch called **main**.  This branch will be where images should be merged in from **DEPLOY_BRANCH** once they have been determined to be ready for release and lock down.  Any image that you are not 100% done with building should live in either its own branch, or in **DEPLOY_BRANCH**.  Note that if you want this branch to be called anything other than **main**, you will have to go thru the code to change all references to the main branch.

If you want your **DEPLOY_BRANCH** to be anything other than **develop**, this is where you should create that branch as well.

## 2. Repository Secrets
You will need to setup the following repository secrets.  While Git does a decent job of hiding these in the logs, we recommend using common sense and not calling any of these directly in your code if you can avoid it.  We also setup a user account for our Docker Hub that is not tied to any single user, to avoid potential compromising personal credentials, as well as ease of use. **Note: Account will need full ownwer privilages to push and make changes to docker repository. For DockerHub they need to be owner.**

###  DEPLOY_BRANCH
This should be set to something other than **master** or **main**.  The default, if you chose _Include all Branches_ is **develop**.

### DOCKERHUB_ORG
This is the default Docker Hub organization name, or more correctly, the first part of the *docker push* command, prior to the slash:
```sh
docker push ${DOCKERHUB_ORG}/${image_name}:${image_version}
```
If you are using a customized repository, and not Docker Hub, this is where you would put the information to point to that instead.

### DOCKERHUB_UN
The user-name to log in to your Docker Hub account for pushing images.

### DOCKERHUB_PW
The password associated with the above user name.

### DOCKERHUB_URL
The URL for the image repository.  While technically optional if you are using the default DockerHub, it is still recommended to set to "None" in that instance.  Otherwise, should be set to the URL specified.  For example, if you are hosted on [quay.io](https://quay.io/), this should be set to "quay.io".

## 3. Setup _base_
If you have not created and pushed your own base image, then create a new branch from the **DEPLOY_BRANCH**, and in this new branch, rename the existing _base_ directory to whatever would make sense for your organization (ie we are the BICF, so we use _bicfbase_), use `git mv`.  Once the CI passes, merge into **DEPLOY_BRANCH**.

If you have created your own base image already, then do not create a new branch, simply create the directory structure as seen in _base_, with the name and version sub-directory, and copy your existing Dockerfile there, then remove _base_.  You will need to have a _unittest.yaml_ as well, so the end file structure should be this:
```sh
bicfbase/1.0.0/Dockerfile
bicfbase/1.0.0/unittest.yml
```
Repeat this process for any other existing images you have which you want to be pulled in.  At this step, so long as you remain in the **DEPLOY_BRANCH**, it should not attempt to rebuild the images.

Make any changes to the Dockerfile or Dockerfiles that you wish (such as adding, or removing programs, changing OS, etc).  Push to Git, and all tests should pass.  You should re-pull your branch back down, as it will have modified _relations.yaml_ to include your new base image.  At this point, it should have also built and pushed your base image to DockerHub.  If you do not want it to be public, you should verify on DockerHub that it is set to private, as this system will follow whatever your default settings are.  There is currently no way to flag an image as public or private from within our system.

Once this is done, you can then merge or pull this new branch into your **DEPLOY_BRANCH**.

## 4. Cleaning Up
Once you have completed it and the CI is passing, you should now merge your **DEPLOY_BRANCH** into the **main** branch, and verify that the _relations.yaml_ file now contains your base image.

## 5. Setup **DEPLOY_BRANCH**
Pull **main** one more time, then merge **main** into **DEPLOY_BRANCH**.  These two branches should now be in sync.

# That's All
Assuming everything went well, you should be all setup.  Please see the Using Auto-Docker article for what to do next.

#NOTE
For now, the system only supports images assuming they will be public.  We are working on a fix to allow for DockerHub repositories to be private.
