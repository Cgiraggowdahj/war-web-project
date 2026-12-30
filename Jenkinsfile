pipeline {         // hi
  agent any
  environment {
    PATH = "/opt/maven/bin:$PATH"
  }

  stages {
    stage("building") {
      steps {
        sh "mvn clean package"
      }
    }
  }  
}  
  
    
