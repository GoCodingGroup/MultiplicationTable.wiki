## Necessary Tools to follow this guide:
  * Git client (windows only): https://git-for-windows.github.io/  
    - simply install
  * JDK 8 http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
  * Gradle toolset for automated project setup: https://gradle.org/gradle-download/  
    - Unzip to ~/gradle/  
    - Open ~/.bash_profile in a text editor (create if not present)  
    - insert `export PATH="$PATH:$HOME/gradle/bin/"`  
    - save and restart git bash if it is currently open  
    - enter `gradle --version` in git bash to verify that the installation worked correctly  
  * Eclipse http://www.eclipse.org/

## Installation Steps:
1. Open Git bash
2. Navigate to your desired directory using `cd`
3. `git clone https://github.com/GoCodingGroup/MultiplicationTable.git`
4. `cd MultiplicationTable`
5. `git co -b develop`
6. `gradle eclipse`
7. Open Eclipse and create a new workspace folder (File -> Switch Workspace -> Other)  
   - **NOTE:** you _can_ choose an existing workspace but this *might* mess with our current gradle config. Look at the error fixing section section for information
8. Execute these in Order:  
-> Select File -> Import -> Git -> Projects from Git -> Existing local repository -> Add -> Browse -> Choose directory "MultiplicationTable" that you cloned into in step 3 -> Finish -> Select MultiplicationTable and hit next -> Select "Import existing Eclipse projects" and hit next -> Choose the MultiplicationTable project and hit Finish.

## Error fixing:
* If eclipse spews out tons of errors stating "Access restriction: ...":  
  -> Highlight the project root in eclipse's Package explorer -> hit alt+enter -> Java Build Path -> Select the tab "Libraries" -> Highlight "JRE System Library [...]" -> Hit "Edit..." on the right -> Select "Workspace default JRE" -> Finish -> Apply -> OK
