pipeline {
  agent any

  environment {
    PROJECT_ID = sh(script: "gcloud config get-value project", returnStdout: true).trim()
    REGION = "us-central1"
    REPO = "dev-docker-repo"
    IMAGE = "${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}/nginx-app:${BUILD_NUMBER}"
  }

  stages {
    stage('Checkout') {
      steps {
        git 'https://github.com/souravkumar052/ci-cd-gke.git'
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t $IMAGE .'
      }
    }

    stage('Push Image') {
      steps {
        sh 'docker push $IMAGE'
      }
    }

    stage('Deploy to GKE') {
      steps {
        sh '''
          sed -i "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s-apps/deployment.yaml
          kubectl apply -f k8s-apps/
        '''
      }
    }
  }
}

