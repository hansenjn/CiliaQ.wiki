<p align="center">
<i>Answer provided on 23rd of October 2020.</i>
</p>

1. Close all running FIJI / ImageJ software on your computer.
2. Navigate in the system explorer to the directory where your FIJI / ImageJ software is located.
3. Enter the ImageJ / FIJI folder (Note for Mac users: you can enter the Imagej / FIJI directory only by right-click on the FIJI or ImageJ icon and selecting *show content*.).
4. In the FIJI / ImageJ directory: navigate to the plugins folder.
5. Delete the currently installed version of the plugin (e.g. the CiliaQ plugin version v0.1.3 would be named "CiliaQ_-0.1.3-SNAPSHOT.jar")
6. Place the .jar-file of the version that you aim to install into that folder (you can download the .jar file of any version from the respective release note on the [release page](https://github.com/hansenjn/CiliaQ/releases) (Scroll down on that page to find an earlier version of CiliaQ), the file is named e.g. "CiliaQ_-0.2.2.jar" or "CiliaQ_-0.1.4-SNAPSHOT.jar")
7. From the next launch of FIJI / ImageJ on, the chosen version is installed and available in the plugins > CiliaQ menu.

Note: if you installed CiliaQ through the CiliaQ update site (see [Installing CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Installing-CiliaQ)), the Fiji updater installs the newest version again at its next update. To stay with an earlier version, e.g. to finish a project with the version you started it with (results of different versions should not be pooled), do not apply the CiliaQ updates in the updater. Or in case you applied it and want to go back, you can manually uninstall the plugin and reinstall an older version as explained above. Also note that the menu entry contains the version number (e.g. *CiliaQ v0.2.1*). Thus, when you change the version, you need to change the call of CiliaQ in your macros as well, if you want to apply them with the other version.
