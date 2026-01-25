All interpreted languages like Java, Python etc have the well-known "cold start" problem. To avoid this, we need to convert these interpreted archives into GraalVM executables and deploy them as either Lambda functions or Docker containers. Following is the process suggested by Gemini LLM:

To convert a Java-based JAR file into a native executable for AWS Lambda and avoid the cold start problem, you should use GraalVM Native Image technology and deploy your application as an AWS Lambda Custom Runtime. This process involves compiling the Java bytecode into a standalone machine-code binary ahead-of-time (AOT), which eliminates the need for the traditional Java Virtual Machine (JVM) at runtime. 
Key Steps for Conversion and Deployment
Set Up Your Project for GraalVM:
Add the necessary GraalVM Native Image build plugins to your project's build configuration (Maven or Gradle).
Major Java frameworks like Spring Boot (version 3+), Quarkus, and Micronaut provide excellent, often out-of-the-box, support to simplify this configuration and handle the complexities of static analysis required by AOT compilation (e.g., reflection).
Build the Native Executable:
Use the build plugins to compile your application into a native executable. This process is resource-intensive and often performed within a specialized build environment, such as a Docker container, to ensure compatibility with the Amazon Linux 2 or 2023 environment used by AWS Lambda.
The build command will typically look something like mvn -Pnative native:compile if you're using Maven.
Prepare the Deployment Package:
The output of the build process is a single, self-contained executable file.
Create a .zip archive that includes this executable and a bootstrap file. The bootstrap file is a small script that tells the AWS Lambda environment how to run your native executable. The executable itself should be named bootstrap if you use a default setup, or your bootstrap script should call the executable.
Deploy to AWS Lambda:
When creating or updating your Lambda function, choose the Custom runtime as the environment.
Upload your .zip deployment package.
Configure any necessary function settings, such as memory (native executables typically require less memory than JVM-based functions). 
Alternative: AWS Lambda SnapStart 
If modifying your build process for GraalVM is too complex, a simpler, infrastructure-based solution for Java functions is to use AWS Lambda SnapStart. 
How it works: When you publish a new version of your function, Lambda initializes the function and takes an encrypted snapshot of the memory and disk state. On subsequent cold starts, Lambda restores the execution environment from this cached snapshot instead of starting from scratch, drastically reducing latency.
Enabling: You can enable it with a single setting in the AWS Management Console by navigating to your function's Configuration tab, selecting Edit, and changing the SnapStart attribute to PublishedVersions.
Compatibility: SnapStart is currently available for Java runtimes (Java 11 and later) and requires no code changes. It is a very effective way to reduce cold starts without implementing custom runtimes or native image compilation. 

For Pyhon based code:
Yes, you can create a GraalVM runtime for Python-based code using GraalPy, which is the high-performance implementation of Python for the JVM built on GraalVM. 
GraalPy allows you to:
Run pure Python code with performance that is often faster than CPython after JIT compilation.
Embed Python code and libraries within Java applications seamlessly using the GraalVM polyglot API.
Generate a standalone native executable of your Python application (or a polyglot Java/Python application), which results in a single, compact binary with fast startup times and reduced resource usage.
Use many popular Python data science and machine learning packages like NumPy and PyTorch (with experimental support for native extensions). 
Getting Started
You can install GraalPy as a standalone interpreter or integrate it into a Java project: 
As a standalone interpreter: Use a version manager like pyenv or download the distribution from the GitHub releases and run your scripts with the graalpython launcher.
Embedded in a Java application: Add GraalPy as a Maven or Gradle dependency to your Java project. You can then use the [GraalVM Maven plugin](https://www.graalvm.org/jdk24/reference-manual/python/) to build a native executable that includes all Python dependencies. 
For more details and documentation, you can visit the official [GraalPy page](https://www.graalvm.org/python/) on the [GraalVM website](https://www.graalvm.org/latest/graalvm-as-a-platform/language-implementation-framework/).