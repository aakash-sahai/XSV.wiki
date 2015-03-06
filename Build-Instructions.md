# XSV Build Instructions

The XSV application is written in Java and has only a few dependencies. It is structured as a Maven project so all the dependencies are pulled in automatically. The build process is straightforward:

* Clone the GIT repository
* Make sure you have Java 7 SDK installed
* From the top-level directory execute the following commands:  
```shell
    mvn clean    
    mvn compile package    
```
* To execute the XSV parser type:  
```shell
    mvn exec:java <schematic file>  
```

The above command will parse and print the schema in the JSON format. Note that the graphic viewer is work in progress currently and instructions will be posted when it is available. Also, the first alpha release would bundle all the dependencies and will have wrappers to run the Java application.