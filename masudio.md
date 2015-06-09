## June 4
Getting "cannot find symbol class ClientCertRequest"? Change the API level to 22 - it may have reverted for who knows what reason ... use API 21+ (use 22). 

answer: http://stackoverflow.com/a/29728706<br/>
fix - https://github.com/Dev4X/MVP-Prototype/blob/master/platforms/android/CordovaLib/project.properties#L13 (should say 22)
NOTE: when I got a dragon touch, it stopped working and I had to revert back to 19 from 22 in a few places to get it to work.  Dragon touch doesn't have the lollipop update.  So I think the error will happen on a device running api 21 or greater - the fix is to increase minSdkVersion.

getting "Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE]"?  Uninstall the app from the device - it's because it's already installed.

answer: http://stackoverflow.com/questions/11891848/install-failed-update-incompatible-when-i-try-to-install-compiled-trebuchet-apk