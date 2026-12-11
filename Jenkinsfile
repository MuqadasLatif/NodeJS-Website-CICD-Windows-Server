
pipeline {

    agent any

    tools {
        nodejs "NodeJS-24"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/MuqadasLatif/NodeJS-Website-CICD-Windows-Server.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Deploy Files') {
            steps {
                bat '''
                if not exist "C:\\inetpub\\wwwroot\\NodeJS-Website-CICD-Windows-Server" mkdir "C:\\inetpub\\wwwroot\\NodeJS-Website-CICD-Windows-Server"

                xcopy "%WORKSPACE%\\*" "C:\\inetpub\\wwwroot\\NodeJS-Website-CICD-Windows-Server\\" /E /I /Y
                '''
            }
        }

        stage('Restart Application') {
            steps {
                bat '''
                set "PATH=%PATH%;C:\\Users\\dell\\AppData\\Roaming\\npm"

                call pm2.cmd restart NodeJS-Website-Portfolio
                '''
            }
        }

    }
}
