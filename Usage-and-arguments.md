#usage

Assuming that your Git repo is in C:/foo then you can use the following commands.

###### Create a new release from scratch:
       GitVersionReleaseManager "c:/foo/bar project" --create
###### Update a release:
       GitVersionReleaseManager "c:/foo/bar project" --create
###### Update version of release:
       GitVersionReleaseManager "c:/foo/bar project"
###### Update version of release, but exclude sample.txt:
       GitVersionReleaseManager "c:/foo/bar project" --exclude sample.txt
###### Update version of release, and put version file in root and in /foo in zip
       GitVersionReleaseManager "c:/foo/bar project" --versionFilePaths foo

#arguments
*  folder (pos. 0)           Required. the folder containing the files for this release.
*  -c, --create              Create new version file in selected folder
*  -f, --versionFilePaths    put version file in these additional folders within zip, path releative to zip root.
*  -e, --exclude             exclude the following files from the release
*  --help                    Display this help screen.
*  --version                 Display version information.

