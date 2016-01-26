# Octohooks.badevops.com

A framework and method for registering actions to the Blue Acorn octohooks github hook registered for all Blue Acorn or associated repositories.

Octohooks determines and registers the github hooks for your repository based off of the folder structure in the hooks directory of this repository. 

The folder structure is as follows:
```
hooks/
--<username>/
----<repository>/
```
so for the devops-docker repository for BlueAcornInc organization would look like the following:
```
hooks/
--BlueAcornInc/
----devops-docker/
------repo-example-1.js
------repo-example-2.js
```

Organizations can also have scripts associated with them.  To register an action with the BlueAcornInc organization the folder structure would look as follows:
```
hooks/
--BlueAcornInc/
----org-example-1.js
----org-example-2.js
----devops-docker/
------repo-example-1.js
------repo-example-2.js
```

All files are run asynchronously.

The framework for creating these files will be shown [here]().