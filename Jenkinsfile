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
           bat '"C:\\Users\\j\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" app.py'
         }
       }
       stage('3. Build and Docker Tag Image'){
         steps{
           bat """ "C:/Users/j/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."""
         }
       }
       stage('4. Push Image to Registry'){
         steps{
           bat """ "C:/Users/j/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}  """
         }
       }
     }
  post{
    success{
      echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is now available locally and in the registry."
      }
  }
}
