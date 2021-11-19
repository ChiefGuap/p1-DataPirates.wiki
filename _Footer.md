# P1-DataPirates RPI DEPLOYMENT GUIDE

***

[Direction for dropdown](https://dev.to/asyraf/how-to-add-dropdown-in-markdown-o78)

## Setting Up the Java Web Application

***

<details>
<summary>Set up the Java Web Application</summary>
- make sure to type these commands in the pi terminal

    + Java is two pieces (JDK and JRE), both parts are needed in order to run and build
        + $ sudo apt update
        + $ sudo apt upgrade
    + Commands below will install java runtime environment
        + $ sudo apt install default-jre
        + $ java -version
    + These commands install the java development kit
        + $ sudo apt install default-jdk
        + $ javac -version
    + Commands bellow install maven
        + $ sudo apt update
        + $ sudo apt upgrade
        + $ sudo apt install maven
        + $ mvn -version
</details>

<details>
<summary>This is where we clone, build, and test our project in the pi terminal</summary>

    + Commands bellow install maven
        + $ sudo apt update
        + $ sudo apt upgrade
        + $ sudo apt install maven
        + $ mvn -version

    + Clone, build and test Java Web Application
        + $ cd
        + $ git https://github.com/ChiefGuap/p1-DataPirates.git
        + $ cd p1-DataPirates
        + $ mvn spring-boot:run

- Test on localhost browser
- localhost:8080
</details>


<details>
<summary>Port Forwarding and Freedom Domain</summary>
</details>

