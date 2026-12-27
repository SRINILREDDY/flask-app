@Library("shared") _
pipeline {
    agent {label 'srinil'}
    stages{
        stage('clone'){
            steps {
                cloneRepo(
                    'https://github.com/SRINILREDDY/flask-app.git','main'
                    )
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
                    dockerDeploy('docker compose down')
                }
            }
            stage('test'){
                steps{
                    testApp()
                }
            }
        }
}
