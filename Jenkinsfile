pipeline {
    agent any

    stages {
        stage('Check release version') {
            steps {
                script {
                    def version = readFile('VERSION').trim()

                    if (version == '') {
                        error 'The VERSION file is empty.'
                    }

                    echo "Release version is ${version}"
                }
            }
        }
    }
}
