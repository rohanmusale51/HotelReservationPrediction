pipeline {
    agent any

    environment {
        VENV_DIR = 'venv'
        GCP_PROJECT = "affable-anagram-455819-g3"
        GCLOUD_PATH = "/var/jenkins_home/google-cloud-sdk/bin"
        REGION = "us-central1"
        REPO_NAME = "mlops-repo"   // <-- create this repo in Artifact Registry
        IMAGE_NAME = "mlops-project"
    }

    stages {
        stage('Cloning Github repo to Jenkins') {
            steps {
                script {
                    echo 'Cloning Github repo to Jenkins............'
                    checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'github-token', url: 'https://github.com/rohanmusale51/HotelReservationPrediction_MLOPS_Project.git']])
                }
            }
        }

        stage('Setting up Virtual Environment and Installing dependencies') {
            steps {
                script {
                    echo 'Setting up Virtual Environment and Installing dependencies............'
                    sh '''
                    python -m venv ${VENV_DIR}
                    . ${VENV_DIR}/bin/activate
                    pip install --upgrade pip
                    pip install -e .
                    '''
                }
            }
        }            
    }
}
