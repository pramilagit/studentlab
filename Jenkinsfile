pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source downloaded'
            }
        }

        stage('Verify') {
            steps {
                sh 'ls -la'
            }
        }

         stage('Build Docker Image') {
            steps {
               sh '''
               docker build -t studentlab:${BUILD_NUMBER} .
               docker images
        '''
                 }
            }

        stage('Deploy') {
            steps {
                sh '''
                rsync -av --delete --exclude='.git/' --exclude='Jenkinsfile' ./ root@172.16.36.129:/var/lib/docker/volumes/apachevol/_data/
                '''
            }
        }
       
        stage('Verify Deployment') {
            steps {
                sh '''
                curl -f http://172.16.36.129:8081
                '''
            }
        }

        
    }


    post {
    success {
        emailext(
            subject: "SUCCESS: StudentLab Deployment",
            body: """
Hello,

StudentLab pipeline completed successfully.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Your website has been deployed successfully.
""",
            to: "pramila.kanaujiya@gmail.com"
        )
    }

    failure {
        emailext(
            subject: "FAILURE: StudentLab Deployment",
            body: """
Hello,

StudentLab pipeline failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Please check the Jenkins console output.
""",
            to: "pramila.kanaujiya@gmail.com"
        )
    }
}
}