# Java Hello World Application

A simple Java Hello World application that demonstrates basic Java programming concepts.

## Prerequisites

- Java Development Kit (JDK) 11 or higher
- Apache Maven 3.6.0 or higher

## Building the Project

### Using Maven

```bash
mvn clean package
```

This command will:
1. Clean any previous builds
2. Compile the Java source code
3. Package the application as a JAR file (`HelloWorld.jar`)

### Output

The compiled JAR file will be located at:
```
target/HelloWorld.jar
```

## Running the Application

### Using Java directly

```bash
java -jar target/HelloWorld.jar
```

### Expected Output

```
Hello, World!
```

## Creating an Executable (.exe)

To convert the JAR file into a Windows executable (.exe), you can use Launch4j:

### Option 1: Using Launch4j GUI

1. Download Launch4j from [http://launch4j.sourceforge.net/](http://launch4j.sourceforge.net/)
2. Open Launch4j GUI
3. Configure:
   - Output file: `HelloWorld.exe`
   - JAR: Point to `target/HelloWorld.jar`
   - Main class: `com.example.HelloWorld`
4. Click "Build wrapper"

### Option 2: Using Launch4j Maven Plugin

Add this to your `pom.xml` inside the `<build><plugins>` section:

```xml
<plugin>
    <groupId>org.bluestemsoftware.open.maven.plugin</groupId>
    <artifactId>launch4j-maven-plugin</artifactId>
    <version>1.7.25</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>launch4j</goal>
            </goals>
            <configuration>
                <headerType>console</headerType>
                <jar>target/HelloWorld.jar</jar>
                <outfile>target/HelloWorld.exe</outfile>
                <downloadUrl>https://java.com/download</downloadUrl>
                <supportUrl>https://github.com</supportUrl>
                <classPath>
                    <mainClass>com.example.HelloWorld</mainClass>
                </classPath>
                <jre>
                    <minVersion>1.8.0</minVersion>
                    <jdkPreference>preferJre</jdkPreference>
                    <runtimeBits>64/32</runtimeBits>
                </jre>
                <versionInfo>
                    <fileVersion>1.0.0.0</fileVersion>
                    <txtFileVersion>1.0.0.0</txtFileVersion>
                    <productVersion>1.0.0.0</productVersion>
                    <txtProductVersion>1.0.0.0</txtProductVersion>
                    <companyName>Example Company</companyName>
                    <fileDescription>Hello World Application</fileDescription>
                    <internalName>HelloWorld</internalName>
                    <legalCopyright>Copyright 2024</legalCopyright>
                    <originalFilename>HelloWorld.exe</originalFilename>
                    <productName>Hello World</productName>
                </versionInfo>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Then run:
```bash
mvn clean package
```

This will generate `HelloWorld.exe` in the target directory.

## Project Structure

```
.
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── HelloWorld.java
├── pom.xml
└── README.md
```

## License

This is a sample project for educational purposes.
