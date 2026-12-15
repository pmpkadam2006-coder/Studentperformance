pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }
    stage('Build'){
      steps{
        echo 'Compiling java Application'
        bat 'javac App.java AppTest.java'
      }
    }
    stage('Test'){
      steps{
        echo 'Executing Automated Testing'
        bat 'java -cp . AppTest'
      }
    }
    stage('Run Application'){
      steps{
        echo 'Running java application'
        bat 'java -cp . App'
      }
    }
  }
  post{
    success{
      echo 'CI pipeline successful'
    }
    failure{
       echo 'CI pipeline failed'
    }
  }
}
