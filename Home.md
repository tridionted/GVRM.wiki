# How Git Version Release Manager
We have a large number of Extensions stored in one folder, and committed to Git, but we need to track the version information of each Extension that is release, as these folders contain just a couple of files, it seems overkill to create a repo for each one, and we`re not big enough to warrant a full CD solution so this is our solution.

All of the Extensions are stored in one Git repository in the following hierarchy

Inside each Extension folder there is a version.txt file that is in the following format

* Version: the current version that has been packaged for deployment
* SHA1: the hash of the commit that this version was built using
* BuildDate: when this version was built
* ProjectName: the name of this project

# Release procedure
Once you have completed your change for an extension and you are ready to deploy your changes

* Make sure all the changes are pushed back in to Git and that your local repo is fully up-to-date
* Run the ‘Build release.bat’ file this will call the open source tool “Git Version Release Manager” which will automatically run through the following
 * Check there are no Untracked, UnStaged or Uncommited changes
 * Check that your repo is the latest version
 * Update the version.txt file with the following info
    * Version: increment the version number by 1
    * SHA1: the hash of the last commit
    * BuildDate: Current date and time
    * ProjectName: the name of this project
 * Create a zip file with all the files for this release in it, with the following naming convention “{PROJECTNAME}-{VERSION}.zip in the root of the extension folder
 * Copy the version.txt file to any other paths specified in the ‘Build release.bat’ within the release zip file. This is to make sure the version.txt sits alongside the released extension, for tracking at later date.
 * Stage the updated Version.txt file in the root of this extension
 * Commit the new Version.txt file to GIT and Tag it in the following format GVRM-“{PROJECTNAME}-v{VERSION}
 * Push the changes to GIT

You will now have a zip file which includes the version info and hash of the commit used to build it, which can be used if there is a problem later and you need to find out which version of the code was used.