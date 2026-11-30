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

                    # Déploiement Movie avec Helm
                    helm upgrade --install movie-service charts --namespace dev --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Déploiement Cast avec Helm
                    helm upgrade --install cast-service charts --namespace dev --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Création de la ConfigMap Nginx
                    kubectl create configmap nginx-config --from-file=default.conf=nginx_config.conf -n dev --dry-run=client -o yaml | kubectl apply -f -

                    # Création du Deployment Nginx
                    kubectl create deployment nginx --image=nginx:latest -n dev --dry-run=client -o yaml | kubectl apply -f -

                    # Montage de la configuration Nginx
                    kubectl patch deployment nginx -n dev --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","volumeMounts":[{"name":"nginx-config","mountPath":"/etc/nginx/conf.d/default.conf","subPath":"default.conf"}]}],"volumes":[{"name":"nginx-config","configMap":{"name":"nginx-config"}}]}}}}'

                    # Exposition de Nginx
                    kubectl expose deployment nginx --name=nginx --port=8080 --target-port=8080 --type=NodePort -n dev --dry-run=client -o yaml | kubectl apply -f -
                    kubectl patch service nginx -n dev -p '{"spec":{"ports":[{"port":8080,"targetPort":8080,"nodePort":30000}]}}'

                    # Vérification des déploiements
                    kubectl rollout status deployment/nginx -n dev --timeout=120s
                    kubectl get pods,svc -n dev
                '''
            }
        }

        stage('Test DEV') {
            steps {
                sh '''
                    echo "Test Movie API"
                    curl --fail http://$IP_NODE:30000/api/v1/movies/docs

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

                    # Déploiement Movie avec Helm
                    helm upgrade --install movie-service charts --namespace qa --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Déploiement Cast avec Helm
                    helm upgrade --install cast-service charts --namespace qa --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Création de la ConfigMap Nginx
                    kubectl create configmap nginx-config --from-file=default.conf=nginx_config.conf -n qa --dry-run=client -o yaml | kubectl apply -f -

                    # Création du Deployment Nginx
                    kubectl create deployment nginx --image=nginx:latest -n qa --dry-run=client -o yaml | kubectl apply -f -

                    # Montage de la configuration Nginx
                    kubectl patch deployment nginx -n qa --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","volumeMounts":[{"name":"nginx-config","mountPath":"/etc/nginx/conf.d/default.conf","subPath":"default.conf"}]}],"volumes":[{"name":"nginx-config","configMap":{"name":"nginx-config"}}]}}}}'

                    # Exposition de Nginx
                    kubectl expose deployment nginx --name=nginx --port=8080 --target-port=8080 --type=NodePort -n qa --dry-run=client -o yaml | kubectl apply -f -
                    kubectl patch service nginx -n qa -p '{"spec":{"ports":[{"port":8080,"targetPort":8080,"nodePort":30001}]}}'

                    # Vérification des déploiements
                    kubectl rollout status deployment/nginx -n qa --timeout=120s
                    kubectl get pods,svc -n qa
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

                    # Déploiement Movie avec Helm
                    helm upgrade --install movie-service charts --namespace staging --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Déploiement Cast avec Helm
                    helm upgrade --install cast-service charts --namespace staging --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Création de la ConfigMap Nginx
                    kubectl create configmap nginx-config --from-file=default.conf=nginx_config.conf -n staging --dry-run=client -o yaml | kubectl apply -f -

                    # Création du Deployment Nginx
                    kubectl create deployment nginx --image=nginx:latest -n staging --dry-run=client -o yaml | kubectl apply -f -

                    # Montage de la configuration Nginx
                    kubectl patch deployment nginx -n staging --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","volumeMounts":[{"name":"nginx-config","mountPath":"/etc/nginx/conf.d/default.conf","subPath":"default.conf"}]}],"volumes":[{"name":"nginx-config","configMap":{"name":"nginx-config"}}]}}}}'

                    # Exposition de Nginx
                    kubectl expose deployment nginx --name=nginx --port=8080 --target-port=8080 --type=NodePort -n staging --dry-run=client -o yaml | kubectl apply -f -
                    kubectl patch service nginx -n staging -p '{"spec":{"ports":[{"port":8080,"targetPort":8080,"nodePort":30002}]}}'

                    # Vérification des déploiements
                    kubectl rollout status deployment/nginx -n staging --timeout=120s
                    kubectl get pods,svc -n staging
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
                    rm -rf ~/.kube
                    mkdir -p ~/.kube/
                    cp "$KUBECONFIG" ~/.kube/config

                   # Déploiement Movie avec Helm
                    helm upgrade --install movie-service charts --namespace prod --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Déploiement Cast avec Helm
                    helm upgrade --install cast-service charts --namespace prod --create-namespace --set-string image.repository=${DOCKER_ID}/cast-service --set-string image.tag=${DOCKER_TAG} --set service.type=ClusterIP --set service.nodePort=null

                    # Création de la ConfigMap Nginx
                    kubectl create configmap nginx-config --from-file=default.conf=nginx_config.conf -n prod --dry-run=client -o yaml | kubectl apply -f -

                    # Création du Deployment Nginx
                    kubectl create deployment nginx --image=nginx:latest -n prod --dry-run=client -o yaml | kubectl apply -f -

                    # Montage de la configuration Nginx
                    kubectl patch deployment nginx -n dev --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","volumeMounts":[{"name":"nginx-config","mountPath":"/etc/nginx/conf.d/default.conf","subPath":"default.conf"}]}],"volumes":[{"name":"nginx-config","configMap":{"name":"nginx-config"}}]}}}}'

                    # Exposition de Nginx
                    kubectl expose deployment nginx --name=nginx --port=8080 --target-port=8080 --type=NodePort -n prod --dry-run=client -o yaml | kubectl apply -f -
                    kubectl patch service nginx -n prod -p '{"spec":{"ports":[{"port":8080,"targetPort":8080,"nodePort":30003}]}}'

                    # Vérification des déploiements
                    kubectl rollout status deployment/nginx -n prod --timeout=120s
                    kubectl get pods,svc -n prod
                '''
            }
        }

        stage('Test PROD') {
            when {
                branch 'master'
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
