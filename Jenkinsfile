pipeline {

    agent any

    environment {
        DOCKER_ID = "emaxcs"
        DOCKER_TAG = "v.${BUILD_ID}.0"
        IP_NODE = "34.252.192.78"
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
                    rm -rf ~/.kube
                    mkdir -p ~/.kube
                    cp "$KUBECONFIG" ~/.kube/config

                    # Déploiement avec Helm
                    helm upgrade --install movies-app ./app --namespace dev --create-namespace --set-string images.movieService.repository="${DOCKER_ID}/movie-service" --set-string images.movieService.tag="${DOCKER_TAG}" --set-string images.castService.repository="${DOCKER_ID}/cast-service" --set-string images.castService.tag="${DOCKER_TAG}" --set-string secrets.movieDbPassword="${MOVIE_DB_PASSWORD}" --set-string secrets.castDbPassword="${CAST_DB_PASSWORD}" --set nginx.service.nodePort="30000" --wait --timeout 5m
                '''
            }
        }

        stage('Test DEV') {
            steps {
                sh '''
                    echo "Test Movie API"
                    

                    echo "Test Cast API"
                    curl --fail http://$IP_NODE:30000/api/v1/casts/docs

                    echo "Tous les tests DEV sont OK"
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
                    rm -rf ~/.kube
                    mkdir -p ~/.kube/
                    cp "$KUBECONFIG" ~/.kube/config

                    # Déploiement avec Helm
                    helm upgrade --install movies-app ./app --namespace qa --create-namespace --set-string images.movieService.repository="${DOCKER_ID}/movie-service" --set-string images.movieService.tag="${DOCKER_TAG}" --set-string images.castService.repository="${DOCKER_ID}/cast-service" --set-string images.castService.tag="${DOCKER_TAG}" --set-string secrets.movieDbPassword="${MOVIE_DB_PASSWORD}" --set-string secrets.castDbPassword="${CAST_DB_PASSWORD}" --set nginx.service.nodePort="30001" --wait --timeout 5m
                '''
            }
        }

        stage('Test QA') {
            steps {
                sh '''
                    echo "Test Movie API QA"
                    curl --fail http://$IP_NODE:30001/api/v1/movies/docs

                    echo "Test Cast API QA"
                    curl --fail http://$IP_NODE:30001/api/v1/casts/docs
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
                    rm -rf ~/.kube
                    mkdir -p ~/.kube/
                    cp "$KUBECONFIG" ~/.kube/config

                    # Déploiement avec Helm
                    helm upgrade --install movies-app ./app --namespace staging --create-namespace --set-string images.movieService.repository="${DOCKER_ID}/movie-service" --set-string images.movieService.tag="${DOCKER_TAG}" --set-string images.castService.repository="${DOCKER_ID}/cast-service" --set-string images.castService.tag="${DOCKER_TAG}" --set-string secrets.movieDbPassword="${MOVIE_DB_PASSWORD}" --set-string secrets.castDbPassword="${CAST_DB_PASSWORD}" --set nginx.service.nodePort="30002" --wait --timeout 5m
                '''
            }
        }

        stage('Test STAGING') {
            steps {
                sh '''
                    echo "Test Movie API STAGING"
                    curl --fail http://$IP_NODE:30002/api/v1/movies/docs

                    echo "Test Cast API STAGING"
                    curl --fail http://$IP_NODE:30002/api/v1/casts/docs
                '''
            }
        }

        // Déploiement PROD uniquement sur MASTER
        stage('Debug Branch test') {
            steps {
                echo "BRANCH_NAME = ${env.BRANCH_NAME}"
                echo "GIT_BRANCH = ${env.GIT_BRANCH}"
                echo "CHANGE_BRANCH = ${env.CHANGE_BRANCH}"
            }
        }

        stage('Deploy PROD') {

            when {
                expression {
                    env.GIT_BRANCH == 'origin/master'
                }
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
                    rm -rf ~/.kube
                    mkdir -p ~/.kube/
                    cp "$KUBECONFIG" ~/.kube/config

                    # Déploiement avec Helm
                    helm upgrade --install movies-app ./app --namespace prod --create-namespace --set-string images.movieService.repository="${DOCKER_ID}/movie-service" --set-string images.movieService.tag="${DOCKER_TAG}" --set-string images.castService.repository="${DOCKER_ID}/cast-service" --set-string images.castService.tag="${DOCKER_TAG}" --set-string secrets.movieDbPassword="${MOVIE_DB_PASSWORD}" --set-string secrets.castDbPassword="${CAST_DB_PASSWORD}" --set nginx.service.nodePort="30003" --wait --timeout 5m
                '''
            }
        }

        stage('Test PROD') {
            when {
                expression {
                    env.GIT_BRANCH == 'origin/master'
                }
            }
            steps {
                sh '''
                    echo "Test Movie API PROD"
                    curl --fail http://$IP_NODE:30003/api/v1/movies/docs

                    echo "Test Cast API PROD"
                    curl --fail http://$IP_NODE:30003/api/v1/casts/docs
                '''
            }
        }
    }

    // Nettoyage après exécution

    post {

        always {
            sh '''
                docker compose down
                helm uninstall movies-app -n dev --ignore-not-found || true
                helm uninstall movies-app -n qa --ignore-not-found || true
                helm uninstall movies-app -n staging --ignore-not-found || true
                helm uninstall movies-app -n prod --ignore-not-found || true

                kubectl delete namespace dev --ignore-not-found=true
                kubectl delete namespace qa --ignore-not-found=true
                kubectl delete namespace staging --ignore-not-found=true
                kubectl delete namespace prod --ignore-not-found=true
            '''
        }

        success {
            echo 'Pipeline OK !'
        }

        failure {
            echo 'Pipeline KO !'
        }
    }
}
