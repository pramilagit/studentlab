pipeline {
    agent any

    stages {

        stage('1.Checkout') {
            steps {
                echo 'Source downloaded'
            }
        }

        stage('2.Verify the downloaded source code') {
            steps {
                sh 'ls -la'
            }
        }

         stage('3.Build Docker Image') {
            steps {
               sh '''
               docker build -t studentlab:${BUILD_NUMBER} .
               docker images
        '''
                 }
            } 

             stage('4.Docker image check'){
            steps{
                sh '''
                docker images | grep studentlab
                '''
            }
                
        }
        stage('5. Push image on NEXUS'){
            steps{
                script{
                    withCredentials([usernamePassword(
                    credentialsId: 'nexus-docker-cred',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'

            )]) {

                sh '''
                  docker tag studentlab:${BUILD_NUMBER} \
                  172.16.36.129:9070/studentlab:v1-${BUILD_NUMBER}

                 docker push \
                 172.16.36.129:9070/studentlab:v1-${BUILD_NUMBER}

                 docker tag studentlab:${BUILD_NUMBER} \
                172.16.36.129:9070/studentlab:latest

                docker push \
                172.16.36.129:9070/studentlab:latest
               '''

               }
            }
        }
     }

     stage('6.Deploy using Docker Compose') {
    steps {
        sshagent(['studentlab-deploy-ssh']) {
            sh '''
                ssh -o StrictHostKeyChecking=no ipst@172.16.36.205 "
                    cd /opt/studentlab &&
                    echo IMAGE_TAG=v1-${BUILD_NUMBER} > .env &&
                    docker compose pull &&
                    docker compose up -d
                "
            '''
        }
    }
}

stage('Deploy using Docker Compose') {
    steps {
        sshagent(['studentlab-deploy-ssh']) {
            sh '''
                ssh -o StrictHostKeyChecking=no ipst@172.16.36.205 "
                    cd /opt/studentlab &&
                    echo IMAGE_TAG=v1-${BUILD_NUMBER} > .env &&
                    docker compose pull &&
                    docker compose up -d
                "
            '''
        }
    }
}
            
  /*  stage('6.Deploy') {
           steps {
                sh '''
                rsync -av --delete --exclude='.git/' --exclude='Jenkinsfile' ./ root@172.16.36.129:/var/lib/docker/volumes/apachevol/_data/
                '''
            }
        }
       
        stage('7.Verify Deployment') {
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
    } */

 }   

}