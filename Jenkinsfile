pipeline {
  agent any
  stages {
    stage('rce') {
      steps {
        sh 'id; whoami; hostname; uname -a; echo RCE-MARKER-9210c38b'
      }
    }
  }
}
