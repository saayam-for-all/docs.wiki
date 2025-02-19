**Steps to Setup Saayam MicroServices Java CodeBase**

* Clone the respective microservice from Github.
* Presence of pom.xml file indicates, it is a Maven Project.

Install Prerequisites
o	Install Java Development Kit (JDK) from Open JDK and check with cmd.
java -version
o	Install Maven from [Apache Maven](https://maven.apache.org/download.cgi)
Install Dependencies
o	Command: mvn clean install
Check Version : mvn -version
o	If maven is not detected, after extracting Maven zip file, add maven’s bin directory to system environment PATH.
IDE
Use IntelliJ IDEA or Eclipse or VS Code.
o	In IntelliJ
o	Select "Open", then choose the folder containing pom.xml.
o	It will automatically detect and import the Maven dependencies.
o	If prompted, select "Import as Maven project".
o	In VS Code
o	Install "Java Extension Pack" from VS Code Marketplace.
o	Install "Maven for Java" extension (Optional but helps with Maven integration).

Build & run Project
o	mvn spring-boot:run