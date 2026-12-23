
pipeline {

    agent any

    stages {

        stage('Clone App Repo') {
            steps {

                git branch: 'main',
                url: 'https://github.com/UV-creations/sample-app.git"

            }
        }

        stage('Clone Evaluator Repo') {
            steps {

                dir('evaluator') {

                    git branch: 'main',
                    url: 'https://github.com/UV-creations/sample-evaluator.git'

                }

            }
        }

        stage('Run Evaluation') {
            steps {

                bat '''
                python evaluator\\evaluate.py
                '''

            }
        }

        stage('Read Result') {

            steps {

                script {

                    def report = readJSON file: 'evaluation_report.json'

                    echo "Score = ${report.score}"

                    if(report.score < 70){

                        error("PR Rejected")

                    }

                }

            }

        }

    }
}
