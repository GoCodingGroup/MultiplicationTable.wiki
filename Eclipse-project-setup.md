## Necessary Tools to follow this guide:
  * [Git for Windows](https://git-for-windows.github.io/)  
  * [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
  * [Gradle](https://gradle.org/gradle-download/) See [here](https://github.com/GoCodingGroup/MultiplicationTable/wiki/Gradle-install-help) or [here](https://docs.gradle.org/current/userguide/installation.html?_ga=1.227741533.1103002020.1469367729) for installation help.
  * [Eclipse](http://www.eclipse.org/)

## Installation Steps:
* Open Git bash
* Navigate to your desired directory using "cd"/"mkdir" and enter:  
```
$ git clone https://github.com/GoCodingGroup/MultiplicationTable.git  
$ cd MultiplicationTable  
$ git checkout -b develop origin/develop  
$ gradle eclipse  
```

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/bash.png" alt="What it should look like" width="80%"></p>

* Open Eclipse and create a new workspace folder (File -> Switch Workspace -> Other)  
**NOTE:** you _can_ choose an existing workspace but this *might* mess with our current gradle config. Look at the error fixing section section for information

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse1.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse2.png" alt="What it should look like" width="80%"></p>

* Execute these in Order:  
-> Select "File" -> "Import" -> "Git" -> "Projects from Git" -> "Existing local repository" -> "Add..." -> "Browse" -> Choose directory "MultiplicationTable" that you cloned into in step 3 -> "Finish" -> Select "MultiplicationTable" and hit "next" -> Select "Import existing Eclipse projects" and hit "next" -> Choose the MultiplicationTable project and hit "Finish".

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse3.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse4.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse5.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse6.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse7.png" alt="What it should look like" width="80%"></p>


## Error fixing:
* If eclipse spews out tons of errors stating "Access restriction: ...":  
  -> Highlight the project root in eclipse's Package explorer -> hit alt+enter -> Java Build Path -> Select the tab "Libraries" -> Highlight "JRE System Library [...]" -> Hit "Edit..." on the right -> Select "Workspace default JRE" -> Finish -> Apply -> OK

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse8.png" alt="What it should look like" width="80%"></p>

<p align="center"><img src="https://github.com/GoCodingGroup/MultiplicationTable/raw/tutorial_img/tutorial/tutorial_setup/eclipse9.png" alt="What it should look like" width="80%"></p>
