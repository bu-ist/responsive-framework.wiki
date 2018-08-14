We use tags for hotfixes, because they are hotfixes for a specific release. No new release is needed - these are just meant to provide critical fixes for the framework at a certain point in time.

Before going through this process, you can use the process in Framework Development and Release Workflows to test your changes in a theme and make sure the Sass compiles correctly.

* Make sure Tags is expanded in Tower.
* Fetch all remotes, and in options, make sure Fetch All Tags is checked.
* Create a new local branch from the affected tag on origin.
* Publish the branch, naming it with the new tag.
* Commit and push your changes.
* **DO NOT FORGET TO BUMP THE VERSION IN BOWER.JSON.**
* Right click on the local branch in Tower. Select Create New Tag. Name it with the new tag. It will show in the Tags list.
* Right click on your local tag (it's not live yet!) and hit Publish (your tag name).
* Delete the remote branch - you don't need it anymore now that there is a tag.

Update the version number in each affected theme's `bower.json`, and then compile, push changes, and deploy.