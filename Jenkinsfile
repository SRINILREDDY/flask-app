@Library("srinil") _
pipeline {
    agent {label 'srinil'}
    stages{
            stage('clone'){
                steps {
                    checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'github-token-add', url: 'https://github.com/SRINILREDDY/flask-app.git']])
                }
            }
            stage('build'){
                steps{
                    sh 'whoami'
                    sh 'id'
                    sh 'docker ps'
                    dockerBuild()
                }
            }
            stage('deploy'){
                steps{
                    dockerDeploy()
                }
            }
            stage('test'){
                steps{
                    testApp()
                }
            }
        }
}
