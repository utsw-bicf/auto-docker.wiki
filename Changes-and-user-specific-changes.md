<hr>

# v1.1.0
**User Facing**
* Split testing categories into tests for images and tests for auto-docker
* Fixed recursion bug when adding image

**Notes**
When migrating from v1.0.0 to v1.1.0 you must manually edit the **relationships.yaml** file and remove images not built by the repository organization in **latest**.

<hr>

# v1.0.0
**User Facing**
* Migrated from bash to python for building and testing
* Added in wiki for updated instructions
* Added unit test for auto-docker functionality


<hr>

# v0.1.0
**INITIAL BETA VERSION**\
Intial beta release of auto-docker code.
This is the prototype version written in bash and using github actions.
<hr>