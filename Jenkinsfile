@Library("srinil") _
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
