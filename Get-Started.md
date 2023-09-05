# Get Started as a Bulo Developer!

This is where your journey with Bulo as a Developer starts.  
Before telling you about the Best practices...  
...the current features in development...  
...and how to efficiently join the team...   
<br/>
please let me show you how to install and run Bulo on your machine.

## 1. Start the Backend (Standalone). 

As of June 2023, Bulo server can run in Standalone or in Microservices. As we aim for a quick start, we will focus here on how to start Standalone mode.

### A. Prerequisites  

- **Java 17 (LTS) is required to run the project. Please install Java on your machine (Download Java 17.0.2 from [OpenJDK](https://jdk.java.net/archive/) or any other Java 17 versions from other sources)**  
- We build the project with Maven (version 3.8.x or higher). 

### B. Clone the repository
On your machine, open the terminal at a convenient location and clone the project like this:  

```shell
git clone git@github.com:maukaim/Bulo-Project.git
```  


<br/>  
_Following instructions are to be followed on the terminal, but you can use your preferred IDE for that._


### C. Build the application
In a terminal, go into the 'back-end' folder of the project, and package everything to see if the project works on your machine:  

```shell
cd Bulo-Project
cd back-end
#Build the project. You need maven and Java to be already installed.
mvn clean package
```  

### D. If success, you can run the standalone application .jar by running this simple command (for version 1.0.0-SNAPSHOT of the app):

```shell
java -jar app-modules/standalone/standalone-app/target/application-standalone-1.0.0-SNAPSHOT.jar
```

Here you are ! The Standalone app should be running locally. You can double check that by opening your Browser and accessing the swagger page of the backend API `http://localhost:10020/swagger-ui/`.  
For Microservices, there is more specificities around services dependencies and Kafka setup. _Tutorial coming soon..._  


## 2. Start the Frontend. 

_Coming soon..._