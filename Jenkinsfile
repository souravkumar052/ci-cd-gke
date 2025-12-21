pipeline {
  agent any

  environment {
    REGION = "us-central1"
    REPO   = "dev-docker-repo"
  }

  stages {

    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/souravkumar052/ci-cd-gke.git'
      }
    }

    stage('Set Variables') {
      steps {
        script {
          env.PROJECT_ID = sh(
            script: "gcloud config get-value project",
            returnStdout: true
          ).trim()

          env.IMAGE = "${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}/nginx-app:${BUILD_NUMBER}"
        }
      }
    }

    stage('Docker Auth') {
      steps {
        sh 'gcloud auth configure-docker us-central1-docker.pkg.dev --quiet'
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

    stage('GKE Auth') {
      steps {
        sh '''
          export GOOGLE_APPLICATION_CREDENTIALS=/var/lib/jenkins/gcp-sa.json
          export USE_GKE_GCLOUD_AUTH_PLUGIN=True

          gcloud auth activate-service-account \
          --key-file=$GOOGLE_APPLICATION_CREDENTIALS

          gcloud config set project souravgke

          gcloud container clusters get-credentials jenkins-gke-cluster \
          --zone us-central1-a
          '''
  }
}

    stage('Deploy to GKE') {
      steps {
        sh '''
          sed -i "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s-apps/deployment.yaml
          kubectl apply -f k8s-apps/ --request-timeout=120s
        '''
      }
    }
  }
}

