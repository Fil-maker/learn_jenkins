pipeline {
    agent any

    stages {
        stage('Disk usage') {
            steps {
                sh '''
                    echo "=== Disk Partitions Usage ==="
                    df -h
                '''
            }
        }

        stage('Memory top process') {
            steps {
                sh '''
                    echo "=== Top Memory Process ==="
                    ps aux --sort=-%mem | head -2
                '''
            }
        }
    }

    post {
        always {
            sh 'echo "Disk & Memory check completed"'
            cleanWs()
        }
    }
}