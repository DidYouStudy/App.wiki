After the removal of the remnants of "SampleApp", if you still have the old app name in Android Studio it is normal. It is because your local IDE files are not pushed to git.
To have "DidYouStudy" as local project name, go to your /.idea directory and simply replace all instances of "SampleApp" by "DidYouStudy" in .name and workspace.xml.
These changes are purely visual and local.