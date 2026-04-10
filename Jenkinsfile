pipeline {
    agent any
    stages {
        stage('Compile') {
            steps {
                sh 'mkdir -p bin'
                sh 'javac -d bin src/App.java'
                sh 'javac -d bin -cp bin test/AppTest.java'
            }
        }
        stage('Run') {
            steps {
                sh 'java -cp bin App'
                sh 'java -cp bin AppTest'
            }
        }
    }
}
