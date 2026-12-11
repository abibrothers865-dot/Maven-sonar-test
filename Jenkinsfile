node {
   
    stage('checkout') { 
        git 'https://github.com/praveenkumar1290/Maven-Web-Project.git'
    }
    stage('Build') {
       bat 'mvn package'
    }
    stage('test') {
        bat 'mvn test'
     }
     stage('sonar-scanner') {
        bat 'mvn sonar:sonar -Dsonar.projectKey=test -Dsonar.host.url=http://localhost:9000'
     }
}

