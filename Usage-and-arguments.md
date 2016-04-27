#usage
### Create a new release from scratch:
       GitVersionReleaseManager --create "c:/foo/bar project"
Update version of release:
  GitVersionReleaseManager "c:/foo/bar project"
Update version of release, but exclude sample.txt:
  GitVersionReleaseManager --exclude sample.txt "c:/foo/bar project"
Update version of release, and put version file in root and in /foo in zip
file:
  GitVersionReleaseManager "c:/foo/bar project"

  -c, --create              Create new version file in selected folder

  -f, --versionFilePaths    put version file in these additional folders within
                            zip, path releative to zip root.

  -e, --exclude             exclude the following files from the release

  --help                    Display this help screen.

  --version                 Display version information.

  folder (pos. 0)           Required. the folder containing the files for this
                            release.
