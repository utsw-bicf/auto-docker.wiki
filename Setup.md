# Introduction

Basic instructions for how to get yourself setup and using the auto-docker in your own environment.  Should be doable in under an hour.

# Steps
## 1. Forking
You should start by forking this repository with the "Use this Template" button, making sure to select the option for _Include all Branches_ if you want to have it pre-set like we have it.  Even if you select this, you will still have to setup the secrets in the next section.

You can create the branches yourself, if that is necessary.

You should then rename the fork to suite your needs.

## 2. Repository Secrets
You will need to setup the following repository secrets.  While Git does a decent job of hiding these in the logs, we recommend using common sense and not calling any of these directly in your code if you can avoid it.  We also setup a user account for our Docker Hub that is not tied to any single user, to avoid potential compromising personal credentials, as well as ease of use.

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

## 3. Setup _base_
While in the **DEPLOY_BRANCH** branch, copy the _base_ image directory (do not delete for now), or create your own, using the existing _base_ as a template.  This new directory will be the base image for your organization.  Example, we are BICF, so we chose to name ours _bicfbase_
```sh
rsync -a base bicfbase
``` 

If you create your own, it must have both the *Dockerfile* and *unittest.yml* files inside of a version directory:
```sh
bicfbase/1.0.0/Dockerfile
bicfbase/1.0.0/unittest.yml
```

The *unittest.yml* must also have at least one valid test.

Once all this is done, commit, push and re-pull your **DEPLOY_BRANCH** branch.  You should then merge or pull your **DEPLOY_BRANCH** into the **main** branch.  At this point, all CI should pass.

## 4. Cleaning Up
Once you have successfully pulled your **main** branch again, and verified that the _relations.yaml_ file now contains your base image, you can now remove the pre-existing _base_ directory.
After removing the directory, remove the references to the original _base_ from _relations.yaml_
Commit and push.  This time, the CI will fail, but don't worry, it is supposed to, and this failure can be ignored at this time.

## 5. Setup **DEPLOY_BRANCH**
Pull **main** one more time, then merge **main** into **DEPLOY_BRANCH**.  These two branches should now be in sync.

## 6.README Updates
The continuous integration configuration should now be complete. Now update README.md files to reference your new repository:

```sh
# GitHub username or organization name (change from utsw-bicf)
OWNER=utsw-bicf
# Repository name (change from auto-docker)
REPO=auto-docker

# Perform substitutions
sed "s/utsw-bicf\/auto-docker/$OWNER\/$REPO/g" README.md > tmp && mv -f tmp README.md

```


# That's All
Assuming everything went well, you should be all setup.  Please see the Using Auto-Docker article for what to do next.
