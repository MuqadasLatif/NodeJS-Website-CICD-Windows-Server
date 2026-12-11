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
      sh 'cp -r ./* C:/inetpub/NodeJS-Website-CICD-Windows-Server/'
     // sh 'cd "$WORKSPACE" && cp -r ./* C:/inetpub/NodeJS-Website-CICD-Windows-Server/' 
      }
    }

  stage('Start App') {
    steps { 

          bat '''
                set PATH=%PATH%;C:\\Users\\dell\\AppData\\Roaming\\npm
                pm2 restart  Portfolio-nodeJS-deploy
                '''
        }
    }
}
}
    
  }



set PM2=C:\\Users\\dell\\AppData\\Roaming\\npm\\pm2.cmd  //mine   
