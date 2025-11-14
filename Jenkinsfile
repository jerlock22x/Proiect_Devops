pipeline {
    agent any
    
    // Variabile: Definirea numelui imaginii și a ID-ului credențial (pe care îl vom crea în Pasul 7)
    environment {
        DOCKER_IMAGE = "jerlock/devops-app:${env.BUILD_NUMBER}"
        // ID-ul credentialelor Docker pe care le vom configura in Jenkins
        DOCKER_HUB_CREDENTIAL_ID = 'docker-hub-credentials'
    }

    stages {
        stage('Checkout Code') {
            steps {
                // Preia codul sursa din Git (e implicit cand definim pipeline-ul)
                echo "Code checked out from SCM."
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    // Ruleaza comanda Docker build
                    sh "docker build -t ${DOCKER_IMAGE} ."
                    echo "Docker image ${DOCKER_IMAGE} built successfully."
                }
            }
        }
        
        stage('Test Application') {
            steps {
                // Ruleaza scriptul 'test' definit in package.json
                sh 'npm test' 
                echo "Unit tests passed."
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                script {
                    // Autentificare in Docker Hub folosind ID-ul credentialelor
                    // Acesta ruleaza 'docker login' in spatele scenei
                    withCredentials([string(credentialsId: DOCKER_HUB_CREDENTIAL_ID, variable: 'DOCKER_HUB_PASS')]) {
                         sh "echo ${DOCKER_HUB_PASS} | docker login -u jerlock --password-stdin"
                    }
                    
                    // Impinge (push) imaginea in Docker Hub
                    sh "docker push ${DOCKER_IMAGE}"
                    echo "Image pushed to Docker Hub: ${DOCKER_IMAGE}"
                }
            }
        }
        
        stage('Deploy Application (Simulat)') {
            steps {
                // In scenariul real, aici ai rula SSH catre un server (productie/staging)
                // si ai rula imaginea de pe acel server.
                echo "Simulating deployment on a target server..."
                sh "docker run -d --rm -p 8081:8080 --name running-app-${env.BUILD_NUMBER} ${DOCKER_IMAGE}"
                echo "Application deployed on port 8081. Build: ${env.BUILD_NUMBER}"
            }
        }
    }
    
    post {
        always {
            // Curata imaginea locala dupa ce s-a terminat push-ul (optional, pentru spatiu)
            sh "docker rmi -f ${DOCKER_IMAGE}"
        }
        failure {
            echo 'Pipeline failed. Check logs.'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
