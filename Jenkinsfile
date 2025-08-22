pipeline {
    agent any

    environment {
        DOTNET_VERSION = '8.0.x' // adjust to your installed .NET SDK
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
                branch 'feature-ci-pipeline'
            }
            steps {
                sh 'dotnet test Homies.UnitTests/Homies.UnitTests.csproj --no-build --verbosity normal'
            }
        }

        stage('Integration Tests') {
            when {
                branch 'feature-ci-pipeline'
            }
            steps {
                sh 'dotnet test Homes.IntegrationTests/Homes.IntegrationTests.csproj --no-build --verbosity normal'
            }
        }
    }

    post {
        always {
            junit '**/TestResults/*.xml' // collect test results
        }
    }
}

