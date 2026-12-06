pipeline {
  agent any

  stages {
    stage ('Checkout') {
      steps {
        checkout scm 
      }
    }

    stage ('Install') {
      steps {
        sh 'npm ci --omit=dev'
      }
    }

    stage ('Deploy') {
      steps {
      sh 'cp -r C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/NodeJS-Website-CICD-Windows-Server/* C:/inetpub/MyPortfolio-NodeJS/'
      }
    }
    
  }


}
