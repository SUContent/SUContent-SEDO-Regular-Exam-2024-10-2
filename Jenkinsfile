pipeline {
    agent any

    environment {
        DOTNET_VERSION = '8.0.x' 
    }

    stages {
        stage('Restore') {
            steps {
                sh 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build --configuration Release --no-restore'
            }
        }

        stage('Unit Tests') {
            when {
                branch 'develop'
            }
            steps {
                sh 'dotnet test Homies.UnitTests/Homies.UnitTests.csproj --no-build --verbosity normal --logger "trx;LogFileName=unit_results.trx"'
            }
        }

        stage('Integration Tests') {
            when {
                branch 'staging'
            }
            steps {
                sh 'dotnet test Homies.IntegrationTests/Homies.IntegrationTests.csproj --no-build --verbosity normal --logger "trx;LogFileName=int_results.trx"'
            }
        }
    }

    post {
        always {

            junit '**/TestResults/*.trx'
        }
    }
}
