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
        sh 'npm ci'
      }
    }

    stage ('Deploy') {
      steps {
      sh 'cp -r ./* C:/inetpub/MyPortfolio-NodeJS/'
     // sh 'cd "$WORKSPACE" && cp -r ./* C:/inetpub/MyPortfolio-NodeJS/' 
      }
    }
    
  }


}
