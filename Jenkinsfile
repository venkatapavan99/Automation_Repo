pipeline {
    agent any 

    tools {
        maven 'maven'
    }

    stages {

        stage("Checkout") {
            steps {
                git branch: 'main',
                    url: "https://github.com/venkatapavan99/Automation_Repo.git"
            }
        }

        stage("Build") {
            steps {
                    sh "mvn clean compile"
            }
        }

        stage("Test") {
            steps {
                    sh "mvn test"
            }
        }
        stage("Package") {
            steps {
                sh "mvn package"
            }
        }
    }
}
