pipeline{
  agent any
  tools {maven "mavenV3"}

  stages{
    stage("checkout"){
      steps{
        git branch: "main", url: "https://github.com/arkadiusz-ch/SpringRESTful.git"
      }
    }
    stege("buld"){
      steps{
        sh "mvn compile"
      }
    }
    stege("test"){
      steps{
        sh "mvn test"
      }
    }     
  }
}
