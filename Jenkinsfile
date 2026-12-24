pipeline {
    agent any

    environment {
        VERCEL_TOKEN = credentials('vercel_token')
    }

    stages {
        stage('Install') {
            steps {
                bat 'npm install'
            }
        }
        stage('Test') {
            steps {
                echo 'Skipping tests - no test script found'
            }
        }
        stage('Build') {
            steps {
                bat 'npm run build'
            }
        }

stage('Deploy') {
    steps {
        bat '''
            npx vercel link --project ci-cd-pipelines-using-jenkins-github-webhook-vercel --yes --token=%VERCEL_TOKEN%

            npx vercel --prod --yes --token=%VERCEL_TOKEN%
        '''
    }
}

    }
}