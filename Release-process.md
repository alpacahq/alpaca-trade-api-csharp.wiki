Prepare new release
* Do all development only in `develop` branch and merge changes into `master` only before release.
* This merge request (from `develop` to `master`) should contain version number update in `.csproj` file.
* After merging PR check GitHub action build results and fix build errors if required.
* Add tag into master branch in [semver](https://semver.org/) format (`v3.2.0-alpha` or `v4.0.0`) and push this tag into `origin` remote.
* Check build results again and if all steps completed without and issues open newly created GitHub draft release and update name and description with appropriate information about fixes/changes included in this release.
* Don't forget to remove **draft** status from release if it's **official** release ready to use by customers.