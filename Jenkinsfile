pipeline {
  agent { label 'love-shubham' }
  environment {
    NS = 'frontend'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Validate') {
      steps { sh 'kubectl apply --dry-run=client -f k8s/' }
    }
    stage('Deploy') {
      steps {
        sh '''
          kubectl apply -f k8s/namespace.yaml
          kubectl -n $NS create configmap frontend-html --from-file=index.html=app/index.html --dry-run=client -o yaml | kubectl apply -f -
          kubectl apply -f k8s/
          kubectl -n $NS rollout restart deployment/frontend
        '''
      }
    }
    stage('Verify') {
      steps {
        sh 'kubectl -n $NS rollout status deployment/frontend --timeout=120s'
        sh 'kubectl -n $NS get pods,svc'
      }
    }
  }
  post {
    success { echo 'Deploy OK' }
    failure { echo 'Deploy FAILED' }
  }
}
