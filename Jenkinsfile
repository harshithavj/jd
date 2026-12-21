pipeline{
  agent any
     environment{
       REGISTRY="localhost:5000"
       IMAGE_NAME="abh-app"
     }

     stages{
       stage('1. Checkout Source Code'){
         steps{
           checkout scm
         }
       }
       stage('2. Application Build and Test'){
         steps{
           bat 'python app.py'
         }
       }
       stage('3. Build and Docker Tag Image'){
         steps{
           bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
         }
       }
       stage('4. Push Image to Registry'){
         steps{
           bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
         }
       }
     }
  post{
    success{
      echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is now available locally and in the registry."
      }
  }
}
