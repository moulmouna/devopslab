Pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }}
    stage('Build'){
      steps{
        echo 'compiling Java Apllication'
        bat 'javac App.java AppTest.java'
      }
    }
    stage('Test'){
      steps{
        echo 'Excepting automated tests'
        bat 'java-cp.AppTest'
      }
    }
    stage('Run Application'){
      steps{
        echo 'Running java Application'
        bat 'java-cp.App'
      }
    }
  }
  post{
    success{
      echo 'CI pipeline completed successfully'
    }
    failure{
      echo 'CI pipeline failed'
    }
  }
}
