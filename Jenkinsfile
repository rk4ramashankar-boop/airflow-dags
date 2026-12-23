pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Deploy DAGs') {
            steps {
                sh '''
                    set -eu
                    dag_target="${AIRFLOW_DAGS_DIR:-/opt/airflow/dags}"
                    test -d "$dag_target"
                    find "$WORKSPACE" -mindepth 1 -maxdepth 1 \
                        ! -name '.git' \
                        ! -name 'Jenkinsfile' \
                        ! -name 'README.md' \
                        ! -name '.gitignore' \
                        -exec cp -a -- {} "$dag_target/" \;
                '''
            }
        }
    }
}
