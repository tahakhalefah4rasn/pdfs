For Linux, the process is very similar to the Windows approach we used, but instead of an .exe, we will generate a .deb (for Debian/Ubuntu/Mint) or an .rpm (for Fedora/RedHat).
Since you are running this for an industrial-grade application, I recommend the .deb format as it's the most common for Linux desktop users.
1. Prerequisites for Linux
To create a Linux installer, jpackage requires certain system tools to be installed on your Linux build machine:
For .deb: You need fakeroot and dpkg-dev.
For .rpm: You need rpm-build.
You can install these on Ubuntu/Debian using:
Bash
 
Plain Text
sudo apt update
sudo apt install fakeroot dpkg-dev


## 2. Updated Build Commands
Since we are using the Shaded (Fat) JAR approach to avoid the PDFBox module errors, follow these two steps:
Step A: Build the JAR
Run this to ensure your target folder has the latest version of your application:
Bash
 
Plain Text
mvn clean package


Step B: Generate the Linux Installer
Run the jpackage command. Note that we change the --type to deb and adjust the naming conventions for Linux:
Bash
 
Plain Text
jpackage --type deb \
  --dest target/dist \  --name tipos-adapter \  --input target \  --main-jar tiposAdapter-1.0-SNAPSHOT.jar \
  --main-class org.rasn.tiposadapter.Launcher \
  --linux-shortcut \
  --linux-menu-group "Office" \
  --linux-app-category "Utility" \
  --vendor "RASN" \
  --description "Industrial PDF to XML Adapter"


## 3. Key Differences for Linux
Naming: Linux package names should generally be lowercase and use hyphens instead of camelCase (e.g., tipos-adapter instead of TiposAdapter).
Installation Path: By default, jpackage installs the application to /opt/tipos-adapter.
The Launcher: It will create a binary in /usr/bin (via a symlink) so you can launch the app by simply typing tipos-adapter in the terminal.
## 4. How to Install & Test
Once the command finishes, you will find a file named tipos-adapter_1.0-1_amd64.deb in target/dist/.
To test the installation on your machine:
Bash
 
Plain Text
sudo apt install ./target/dist/tipos-adapter_1.0-1_amd64.deb


## Pro-Tip: Creating a Desktop Icon
If you want a specific icon for the Linux launcher, add the --icon flag to your jpackage command pointing to a .png file (Linux prefers PNG or XPM for icons, unlike Windows which requires .ico).
Bash
 
Plain Text
--icon src/main/resources/icons/app-icon.png
Are you planning to distribute this as a standalone package, or do you need to bundle any specific Linux drivers for the industrial machines it connects to?
