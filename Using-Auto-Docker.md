# Introduction
This suite is setup assuming that you will use the base image you created with the _Setup_ page as the ultimate parent for all your images.  The existing _base_ image file is built of the publicly available _Ubuntu:18.04_ image, with some of the more common tools (such as _git_, _parallel_, _pbzip2_, and a handful of others) installed, and is meant to be fairly light-weight.  While you are not required to use our _base_ image by any means, it is advised to have something similar, as it will lock down these tools in one image, instead of having to download them every time you build.

This page is a general overview of how the suite is intended to be used, but we are always learning new tips and tricks, so this will mostly be the basics.

# Requirements
The system is setup such that from the Git repository's root directory, all your containers will have their own directory, with versioned sub-directories, and that within the sub-directories, there will always be a _Dockerfile_ and a _unittest.yml_ file.

## Versioning containers
All container versions are three-tiered (i.e. '1.0.0'), and the versioned sub-directories reflect the version of the container, not necessarily the tool itself (though you are free to use that if you wish, so long as it is a three-tiered version number, or you can make it so).

When it comes to versions of the tools themselves, we generally append that to the tool name, so for example, we have Java 12 and Python 3.7 images in addition to our _base_ image:
```sh
base/1.0.0
java12/1.0.0
python3.7/1.0.0
```
It is up to your discretion how deep you want to go with the versioning, but the key thing is the container's versioned sub-directories must have this three-tiered version number to function within the tool as written.  Going forward, when *version* is mentioned, it will refer only to the container version and the versioned sub-directory.

You can also have as many versioned sub-directories as you want for each container.

### Version number changes
The system will not let you "go back" in terms of version numbers.  If you commit a new version of an image, the new version number must be greater than the old version number (i.e. you cannot go from version 1.0.0 to 0.9.0).  The following is our schema, and while not required, it has worked well for us, and follows common practice in software development.

Starting from the most minor, a change to the third number would indicate a minor bug fix or patch, something which the user may or may not even notice in functionality (such as running a quick patch, or updating a program within an image).  We refer to these as "patch versions", and this would result in the following:
```sh
base/1.0.0
base/1.0.1
```

A change to the middle number is more severe, and would indicate that there might be some functionality changes, like you added a new program or added a new option like using a different type of compression.  For us, the key here is that, to the user, the end result _SHOULD _be the same, or at least functionally identical, and any existing scripts that call the old image _SHOULD_ still function, but you can no longer guarantee this.  We refer to these as "minor versions", and the result would be this type of structure:

```sh
base/1.0.0
base/1.1.0
```

Finally, the first number indicates a major version change.  With this, the indication is that there is no longer any guarantee or probability that older scripts would work the same or yield the same result, like changing the programs within, removing options, etc.  We call these major versions, and the result is this type of structure:
```sh
base/1.0.0
base/2.0.0
```

## Branches
All images are meant to be created as a branch off the **DEPLOY_BRANCH**, and merged into there.  While you can do this directly off of **main**, it is really not advisable.  Once a build is finished (at the discretion of the creator), it can be merged back into the **DEPLOY_BRANCH**, and from there into **main** eventually.

The reason for this is that once an image is in the **main** branch, it is locked down, and the system will not let you modify the image any further, or push it to the Docker Hub, without removing it entirely from **main**.  On  **DEPLOY_BRANCH**, it is still relatively easy to make a change and merge it back in, but once it is on **main** it is locked.

The way that we think of it is like this:
**Image_Branch**: Your working code, which you are building and testing yourself, and are not ready for group or public consumption
**DEPLOY_BRANCH**: Images that you are comfortable having others test and use within your organization, but are not published yet (though they might be public)
**main**: Images which are public and have been published, so cannot be changed

Finally, the system is setup so that there can only be ***ONE*** new Dockerfile per branch commit.  You can change any number of other files if you wish, but there can be only one Dockerfile.

## Creating Issues (Optional)
We have found that creating issues in addition to branches is a good way to keep track of who is doing what in the repository, as well as version control and tracking purposes.  While the format is up to the user, if you choose to do this, we recommend the following information be included:
* The programs and associated version numbers required for this image
* The URLs for any installation instructions and downloads
* Any time crunch considerations
* What programs would be tested for validation, and how they should be verified (we mostly use a simple version verification)

From there, on certain versions of Git (such as GitLab), you can also tie the branch to the issue, which makes it even easier.

## Test images

We have added functionality to allow for test images to be built and tested but ***NOT*** pushed to the Docker Hub repository.  This is advisable while you are initially building and testing a new image.  To do this, append "test_" to the tool directory name.  For example:
```sh
test_base/1.0.0
```

With this, you can keep building and new images without pushing them and potentially making them public accidentally.  When the image is ready to be merged back into the **DEPLOY_BRANCH** simply do one more commit, removing the "test_" prefix.  We advise this on all new container builds until the user considers them stable.

## Terminated Images
There is a section in the _relations.yaml_ called "terminated".  This section is special, and should only be updated on the ***DEPLOY_BRANCH*** branch.  This is a process whereby the curator can mark an image as no longer requiring nor having eligibility for updating.  Marking an image as such should only be done by the curator, and only in the ***DEPLOY_BRANCH*** branch.

Marking an image as *terminated* in the _relations.yaml_ file means that whenever new images are built, and the system runs its checks on parent and child images for updating, the image will be ignored.  In short, it will not receive update requests like other images do when their parent images are updated.  some use-cases for this would be if there are licensing issues, or logins that make an automated build impossible.

The images and Dockerfiles are not deleted, they will remain in the repositories where they are stored.

## The Latest Tag
The way the system is currently setup, you cannot tag an image as "latest" and push it to Dockerhub automatically, however, you might notice that the most recent version pushed of any given image is shown under the "latest" heading in _relations.yaml_.  This is internal and will be discussed in the section talking about pushing without Dockerfile updates.

# Creating a New Image
The system will not stop you from creating images on either the **main** or **DEPLOY_BRANCH**, however, you should create a new image with a new branch to avoid collisions, and ideally with a new issue, though that is less necessary.

## 1. Create the Directory Structure
From the branch's root directory, create a file system like what was seen in the original _base_ image, with the tool name as the first directory, and the versioned sub-directory.

## 2. Create or Copy Your Files
Within the versioned sub-directory, there must be at least the two following files:
* **Dockerfile** which is the standard Docker build file
* **unittest.yml** which is a simple command/result unit test file for what you expect to be present in a functional version of your image.  An example file can be found in *[*base/1.0.0/unittest.yml*](https://github.com/utsw-bicf/auto-docker/blob/develop/base/1.0.0/unittest.yml "unittest.yml")*.

Any additional files required for installation may be placed here as well, such as any scripting files required by the image.  Be aware, these folders are available to anyone that you grant permissions to access this repository, so placing user names and passwords is not advised.  In general, we advise downloading these file within the image rather than putting them in this repository when possible.

Note that with the unit tests, it is recommended that you only test the first line or two, or however much is required to get a version number, __***and***__ URLs tend to not work very well, and can cause testing failures.

## 3. Push
That is it, once you push your branch, the CI will start building and testing your image.  If it is successful, it will also push to your iamge repository.  Note that if you did not append "test_" to the image, it will also create and commit a new *relations.yaml* file in the branch , meaning you will have to pull your image again before making any more changes locally.

From there you can merge the branch into **DEPLOY_BRANCH** if you created a new branch, and the CI is successful.

# Updating an Image

Functionally, this is very similar to creating a new image, but with one other feature.  This is written assuming that the image to be updated already exists in either the **DEPLOY_BRANCH** or **main**.  As before, it is recommended that you create a new issue, and that the new branch created be from the **DEPLOY_BRANCH**.

## 1. Create the updated directory
You will have to create a new versioned sub-directory if the image is locked down, or if you want to keep the original image secured for other reasons.  As stated above, version numbers can only go up, not down, though they can be increased by whatever increment you desire (i.e. you could go from 1.0.0 to 1.2.0 as long as the versioning is increasing).  Once this is done, you follow the same steps as the normal image creation.

## 2. Aftermath
This is where the key difference lies, and the _relations.yaml_ file comes into play.  When the system checks the _relations.yaml_ file, and sees that you are updating an existing container, it will spawn new issues alerting you if any child images need to be updated.

# Non-Dockerfile Changes
As stated earlier, you can only change one Dockerfile per branch, however you can change any other files.  Additionally, a changed Dockerfile is not required for a branch.  If the system detects a push without an updated Dockerfile, it will run tests and CI on all existing images which the system has tagged as "latest" in the _relations.yaml_ file, to verify that any script changes have not affected them.