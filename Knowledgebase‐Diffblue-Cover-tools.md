Use Diffblue Cover tools to generate JUnit automatically

## 1. Add the JUnit dependency and jacoco-maven-plugin
We need to add the JUnit dependency and the jacoco-maven-plugin in the pom.xml.

```
<dependency>
	<groupId>org.junit.jupiter</groupId>
	<artifactId>junit-jupiter</artifactId>
	<version>5.8.2</version>
</dependency>
```

```
<!-- Jacoco plugin -->
<plugin>
	<groupId>org.jacoco</groupId>
	<artifactId>jacoco-maven-plugin</artifactId>
	<version>0.8.8</version>
	<executions>
		<execution>
			<goals>
				<goal>prepare-agent</goal>
			</goals>
		</execution>
		<execution>
			<id>report</id>
			<phase>test</phase>
			<goals>
				<goal>report</goal>
			</goals>
		</execution>

		<execution>
			<id>post-unit-test</id>
			<phase>test</phase>
			<goals>
				<goal>report</goal>
			</goals>
			<configuration>
				<!-- Sets the path to the file which contains the execution data. -->
				<dataFile>target/jacoco.exec</dataFile>
				<!-- Sets the output directory for the code coverage report. -->
				<outputDirectory>target/jacoco-ut</outputDirectory>
			</configuration>
		</execution>
	</executions>
</plugin>
```

## 2. Install Diffblue Cover
In IntelliJ, go to the Plugins and install Diffblue Cover.

<img width="1206" alt="image" src="https://github.com/saayam-for-all/docs/assets/17155291/688bdd86-dca5-4d9b-830c-07bee3a03ab5">


## 3. How to use Diffblue Cover to generate JUnit tests
After restarting IntelliJ, go to the Java development directory, choose the Java class you want to test, right-click it, and select “Write Tests” from the menu. Diffblue Cover will automatically generate tests for the existing methods in the class.

<img width="513" alt="image" src="https://github.com/saayam-for-all/docs/assets/17155291/46056b29-1605-484f-9bad-10879cb06feb">


## 4. Automatically generate JUnit code
Once the tests are generated, you can find the corresponding JUnit test files in the test directory.

<img width="482" alt="image" src="https://github.com/saayam-for-all/docs/assets/17155291/2ef24bb0-4402-448f-ae58-12d104c4578d">


## 5. Review coverage test report 
Finally, in the Terminal run `mvn clean test` to execute the covertage tests. I have configured the `jacoco-maven-plugin` in the `pom.xml` to output the coverage report to the `target/jacoco-ut` directory. You can view the test report by using the command `open target/jacoco-ut/index.html`.

<img width="514" alt="image" src="https://github.com/saayam-for-all/docs/assets/17155291/86c63806-e7ed-4868-a226-aaf3dd806bd8">
<img width="1099" alt="image" src="https://github.com/saayam-for-all/docs/assets/17155291/9f27a97d-aa4a-4de6-b7df-9b70b280c629">


