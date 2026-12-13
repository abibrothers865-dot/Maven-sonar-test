node {
    stage('clone-checkout') {
        git branch: 'main',
            url: 'https://github.com/abibrothers865-dot/Maven-sonar-test.git'
    }
    stage('build-maven') {
        bat 'mvn clean package'
    }
}
