pipeline {
    agent any
    triggers { githubPush() }
    environment {
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        T1 = "test-docker-${env.BUILD_NUMBER}"
        T2 = "test-compose-${env.BUILD_NUMBER}"
    }
    stages {
        stage('Docker Versions') {
            steps { sh 'docker version && docker compose version' }
        }
        stage('Build') {
            steps { sh 'docker build -t portal:$IMAGE_TAG .' }
        }
        stage('Test with Docker') {
            steps {
                sh '''
                    status=0
                    docker run --name $T1 portal:$IMAGE_TAG python -m pytest -p no:cacheprovider --junitxml=/tmp/results.xml || status=$?
                    docker cp $T1:/tmp/results.xml results-docker.xml || true
                    exit $status
                '''
            }
        }
        stage('Test with Compose') {
            steps {
                sh '''
                    status=0
                    docker compose run --build --name $T2 test || status=$?
                    docker cp $T2:/tmp/results.xml results-compose.xml || true
                    exit $status
                '''
            }
        }
        stage('Deploy') {
            steps { sh 'docker compose up -d --no-build portal' }
        }
        stage('Health Check') {
            steps {
                sh 'docker compose up -d --no-build --wait --wait-timeout 60 portal'
                sh '''docker compose exec -T portal python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/').status)"'''
            }

                    stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker tag portal:$IMAGE_TAG "$DH_USER/portal:$GIT_COMMIT"
                        docker push "$DH_USER/portal:$GIT_COMMIT"
                        docker logout
                    '''
                }
            }
        }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'results-*.xml'
            sh 'docker rm -f $T1 $T2 || true'
        }
    }
}