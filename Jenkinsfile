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
      sh 'cp -r $WORKSPACE/* C:/inetpub/MyPortfolio-NodeJS/'
      }
    }
    
  }


}
