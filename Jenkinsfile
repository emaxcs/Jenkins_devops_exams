pipeline {

    agent any

    environment {
        DOCKER_ID = "emaxcs"
        DOCKER_TAG = "v.${BUILD_ID}.0"
    }

    stages {

        // Construction des images Docker

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t $DOCKER_ID/movie-service:$DOCKER_TAG ./movie-service

                    docker build -t $DOCKER_ID/cast-service:$DOCKER_TAG ./cast-service
                '''
            }
        }

        // Lancement de tous les services

        stage('Docker Compose') {
            steps {
                sh '''
                    export DOCKER_TAG=$DOCKER_TAG

                    docker compose up -d

                    sleep 20

                    docker compose ps
                '''
            }
        }

        // Test de l'application

        stage('Test Application') {
            steps {
                sh '''
                    echo "TEST MOVIE DOCS"
                    curl --fail http://localhost:8001/api/v1/movies/docs
                    echo "TEST CAST DOCS"
                    curl --fail http://localhost:8002/api/v1/casts/docs
                    echo "TEST NGINX MOVIE ENDPOINT"
                    curl --fail http://localhost:8080/api/v1/movies/docs
                    echo "TEST NGINX CAST ENDPOINT"
                    curl --fail http://localhost:8080/api/v1/casts/docs
                '''
            }
        }

        // Publication sur DockerHub

        stage('Docker Push') {

            environment {
                DOCKER_PASS = credentials('DOCKER_HUB_PASS')
            }

            steps {
                sh '''
                    echo "$DOCKER_PASS" | docker login -u "$DOCKER_ID" --password-stdin

                    docker push $DOCKER_ID/movie-service:$DOCKER_TAG

                    docker push $DOCKER_ID/cast-service:$DOCKER_TAG

                    docker logout
                '''
            }
        }

        // Déploiement DEV

        stage('Deploy DEV') {

            environment {
                KUBECONFIG = credentials('config')
            }

            steps {
                sh '''
                    m -rf ~/.kube/
                    mkdir ~/.kube/
                    ls
                    cat $KUBECONFIG > ~/.kube/config
                    helm upgrade --install app charts --namespace dev --set image.repository=$DOCKER_ID/movie-service --set image.tag=$DOCKER_TAG --set service.type=NodePort --set service.nodePort=30000
                    kubectl get pods -n dev
                '''
            }
        }

        // Déploiement QA

        stage('Deploy QA') {

            environment {
                KUBECONFIG = credentials('config')
            }

            steps {
                sh '''
                    m -rf ~/.kube/
                    mkdir ~/.kube/
                    ls
                    cat $KUBECONFIG > ~/.kube/config
                    helm upgrade --install app charts --namespace qa --set image.repository=$DOCKER_ID/movie-service --set image.tag=$DOCKER_TAG --set service.type=NodePort --set service.nodePort=30001
                    kubectl get pods -n qa
                '''
            }
        }

        // Déploiement STAGING

        stage('Deploy STAGING') {

            environment {
                KUBECONFIG = credentials('config')
            }

            steps {
                sh '''
                    m -rf ~/.kube/
                    mkdir ~/.kube/
                    ls
                    cat $KUBECONFIG > ~/.kube/config
                    helm upgrade --install app charts --namespace staging --set image.repository=$DOCKER_ID/movie-service --set image.tag=$DOCKER_TAG --set service.type=NodePort --set service.nodePort=30002
                    kubectl get pods -n staging
                '''
            }
        }

        // Déploiement PROD uniquement sur MASTER

        stage('Deploy PROD') {

            when {
                branch 'master'
            }

            environment {
                KUBECONFIG = credentials('config')
            }

            steps {

                timeout(time: 15, unit: 'MINUTES') {

                    input message: 'Do you want to deploy in production?',
                          ok: 'Yes'
                }

                sh '''
                    m -rf ~/.kube/
                    mkdir ~/.kube/
                    ls
                    cat $KUBECONFIG > ~/.kube/config
                    helm upgrade --install app charts --namespace prod --set image.repository=$DOCKER_ID/movie-service --set image.tag=$DOCKER_TAG --set service.type=NodePort --set service.nodePort=30003
                    kubectl get pods -n prod
                '''
            }
        }
    }

    // Nettoyage après exécution

    post {

        //always {
            // Debug docker compose sh 'docker compose down'
        //}

        success {
            echo 'Pipeline OK !'
        }

        failure {
            echo 'Pipeline KO !'
        }
    }
}
