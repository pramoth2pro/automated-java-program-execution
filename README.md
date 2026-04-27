# Automated Java Program Execution with Jenkins

This project demonstrates a simple Jenkins pipeline that automates the execution of a Java program.

## Project Structure
- `src/helloWorld.java` → A simple Java program that prints "Hello, Jenkins!"

## Jenkins Pipeline
The pipeline performs the following steps:
1. Clone the repository
2. Compile the Java program using `javac`
3. Run the program using `java`
4. Print the output in the Jenkins console

## How to Use
1. Install Jenkins and configure Java + Git.
2. Create a new pipeline job in Jenkins.
3. Add the following `Jenkinsfile` to the repository:

```groovy
pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/pramoth2pro/automated-java-program-execution.git'
            }
        }
        stage('Compile Java Program') {
            steps {
                sh 'javac src/helloWorld.java'
            }
        }
        stage('Run Program') {
            steps {
                sh 'java -cp src helloWorld'
            }
        }
    }
}
