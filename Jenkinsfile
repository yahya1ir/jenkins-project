
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Clonage') {
            steps {
                git credentialsId: 'github-token',
                    url: 'https://github.com/yahya1ir/jenkins-project.git',
                    branch: 'main'
            }
        }

        stage('Setup') {
            steps {
                bat '''
                if exist venv rmdir /s /q venv

                "C:\\Users\\yahya\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m venv venv

                venv\\Scripts\\python.exe -m pip install --upgrade pip

                venv\\Scripts\\python.exe -m pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                bat 'venv\\Scripts\\python.exe -m pytest tests/ -v'
            }
        }

        stage('SAST - Bandit') {
            steps {
                bat 'venv\\Scripts\\python.exe -m bandit -r src/ -ll --skip B104'
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                bat '''
                "C:\\Users\\yahya\\AppData\\Local\\Microsoft\\WinGet\\Packages\\Gitleaks.Gitleaks_Microsoft.Winget.Source_8wekyb3d8bbwe\\gitleaks.exe" dir .
                '''
            }
        }

        stage('Docker Diagnostic') {
            steps {
                bat '''
                echo ===== JENKINS USER =====
                whoami

                echo ===== DOCKER LOCATION =====
                where.exe docker

                echo ===== DOCKER CONTEXT =====
                docker context show

                echo ===== DOCKER CONNECTION =====
                docker version

                echo ===== DOCKER HOST =====
                echo %DOCKER_HOST%
                '''
            }
        }

        stage('Docker Build + Scan') {
            steps {
                bat '''
                docker build -t mon_app:latest .

                "C:\\Users\\yahya\\AppData\\Local\\Microsoft\\WinGet\\Packages\\AquaSecurity.Trivy_Microsoft.Winget.Source_8wekyb3d8bbwe\\trivy.exe" image mon_app:latest
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                powershell '''
                $app = Start-Process `
                    -FilePath "venv\\Scripts\\python.exe" `
                    -ArgumentList "src/app.py" `
                    -PassThru `
                    -NoNewWindow

                try {
                    Start-Sleep -Seconds 5

                    docker run --rm `
                        ghcr.io/zaproxy/zaproxy:stable `
                        zap-baseline.py `
                        -t http://host.docker.internal:5000

                    if ($LASTEXITCODE -ne 0) {
                        throw "OWASP ZAP scan failed"
                    }
                }
                finally {
                    Stop-Process -Id $app.Id -Force `
                        -ErrorAction SilentlyContinue
                }
                '''
            }
        }

        stage('Clean') {
            steps {
                bat '''
                if exist venv rmdir /s /q venv
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline DevSecOps réussi'
        }

        failure {
            echo 'Pipeline échoué - faille détectée'
        }

        always {
            echo 'Fin du pipeline DevSecOps'
        }
    }
}
