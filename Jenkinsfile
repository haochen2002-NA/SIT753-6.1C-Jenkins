pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Use Maven to compile the Java source code and package the application as a JAR.'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Run JUnit unit tests with Mockito to check individual components in isolation.'
                echo 'Run integration tests with Maven Failsafe to verify that the service and database work together.'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Use SonarQube to check the source code for bugs, duplication and coding standard violations.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Use Snyk Code to scan the source code for security vulnerabilities.'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Use AWS CodeDeploy to deploy the packaged JAR to a staging EC2 instance.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Use REST Assured to verify that the staging API can save and retrieve data through the database.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Use AWS CodeDeploy to release the same tested JAR to production EC2 instances.'
            }
        }
    }
}
