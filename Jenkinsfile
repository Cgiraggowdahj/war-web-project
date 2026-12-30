pipeline {
  agent any
  envirnoment {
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
  
    
