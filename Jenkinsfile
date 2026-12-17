pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    parameters {
        string(name: 'TICKET_ID', defaultValue: '', description: 'Vibecode ticket id')
        string(name: 'GIT_SHA', defaultValue: '', description: 'Commit SHA under test')
        string(name: 'GIT_REF', defaultValue: '', description: 'Branch/ref under test')
        string(name: 'BASE_BRANCH', defaultValue: 'master', description: 'Base branch')
        string(name: 'PR_URL', defaultValue: '', description: 'Pull request URL')
        booleanParam(name: 'CI_SMOKE_FAIL', defaultValue: false, description: 'Force a failure for CI failure-path testing')
    }

    stages {
        stage('Checkout target') {
            steps {
                sh '''
                    set -eu
                    if [ -n "${GIT_REF:-}" ]; then
                        git fetch --no-tags origin "+refs/heads/${GIT_REF}:refs/remotes/origin/${GIT_REF}"
                        git checkout --detach "origin/${GIT_REF}"
                    fi
                    if [ -n "${GIT_SHA:-}" ]; then
                        git fetch --no-tags origin "${GIT_SHA}" || true
                        git checkout --detach "${GIT_SHA}"
                    fi
                    echo "planner-test target HEAD=$(git rev-parse HEAD)"
                '''
            }
        }

        stage('Static checks') {
            steps {
                nodejs('Node') {
                    sh '''
                        set -eu
                        echo "planner-test smoke TICKET_ID=${TICKET_ID:-} GIT_SHA=${GIT_SHA:-} GIT_REF=${GIT_REF:-} BASE_BRANCH=${BASE_BRANCH:-} PR_URL=${PR_URL:-}"
                        test -f index.html
                        test -f script.js
                        test -f style.css
                        node --check script.js
                        if [ "${CI_SMOKE_FAIL:-false}" = "true" ]; then
                            echo "CI_SMOKE_FAIL requested; failing the build"
                            exit 1
                        fi
                        echo "planner-test static checks passed"
                    '''
                }
            }
        }
    }
}
