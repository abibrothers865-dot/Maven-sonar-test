node {
    stage('clone-checkout') {
        git branch: 'main',
            url: 'https://github.com/abibrothers865-dot/Maven-sonar-test.git'
    }
    stage('build-maven') {
        bat 'mvn clean package'
    }
    stage('sonar') {
        bat 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=mavenwebproject -Dsonar.projectName=mavenwebproject -Dsonar.host.url=http://localhost:9000 -Dsonar.token=sqp_ffee6422ce9dac1b66cd44a803d2c4748ccb1f53'
    }
}
