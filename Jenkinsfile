pipeline {
    agent any
    tools {
	jdk 'jdk21'
	maven 'maven387'
    }
    environment {
		SONAR_SCANNER_HOME = tool 'sonar7'
		IMAGE_NAME = "java-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
		GCP_PROJECT_ID = "concise-epsilon-300314"
		ARTIFACT_REPO   = 'java-app-repo' 
		FULL_IMAGE_NAME = "asia-south2-docker.pkg.dev/${GCP_PROJECT_ID}/${ARTIFACT_REPO}/${IMAGE_NAME}:${IMAGE_TAG}"
		SERVICE_NAME = "java-app-service"
		REGION = "asia-south2"
    }
    stages {
        stage('Initialize Pipeline'){
            steps {
                echo 'Initializing Pipeline ...try'
        		sh 'echo "JAVA_HOME=$JAVA_HOME"'
        		sh 'echo "PATH=$PATH"'
        		sh 'ls -l $JAVA_HOME/bin/java || echo "java NOT FOUND at JAVA_HOME"'
        		sh 'java -version'
        		sh 'mvn -version'
            }
        }
        stage('Checkout GitHub Codes'){
            steps {
                echo 'Checking out GitHub Codes ...'
		        checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'jenkins-gcp-cloudrun', url: 'https://github.com/Saurabh07112001/Jenkins_GCP_CloudRun.git']])
            }
        }
        stage('Maven Build'){
            steps {
                echo 'Building Java App with Maven'
				sh 'mvn clean package'
            }
        }
        stage('JUnit Test of Java App'){
            steps {
                echo 'JUnit Testing'
				sh 'mvn test'
            }
        }
        stage('SonarQube Analysis'){
            steps {
                echo 'Running Static Code Analysis with SonarQube'
				withCredentials([string(credentialsId: 'sonartoken76', variable: 'sonarToken')]) {
					withSonarQubeEnv('sonar') {
						sh''' 
								${SONAR_SCANNER_HOME}/bin/sonar-scanner \
  								-Dsonar.projectKey=jenkinsgcp \
  								-Dsonar.sources=. \
  								-Dsonar.host.url=http://sonarqube-dind:9000 \
								-Dsonar.java.binaries=target/classes \
								-Dsonar.exclusions=**/*.html,**/*.js,**/*.css,**/*.ts,**/target/**,**/node_modules/** \
  								-Dsonar.token=$sonarToken
						'''
						
}
    
}
            }
        }
        stage('Trivy FS Scan'){
            steps {
                echo 'Scanning File System with Trivy FS ...'
				sh 'trivy fs --format table -o FSScanReport.html'
            }
        }
        stage('Build & Tag Docker Image'){
            steps {
                echo 'Building the Java App Docker Image'
				script{
					sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
		}
	stage('Authenticate with GCP, Tag & Push to Artifact Registry') {
            steps {
				echo 'Authenticate with GCP, tag and Push Image to Artifact Registry'
				withCredentials([file(credentialsId: 'saurabhs', variable: 'gcpCred')]) {
					withEnv(["GOOGLE_APPLICATION_CREDENTIALS=$gcpCred"]) {
						  sh '''
                # 1. Authenticate gcloud CLI with the Service Account JSON key
                gcloud auth activate-service-account --key-file=$GOOGLE_APPLICATION_CREDENTIALS
                
                # 2. Set the active GCP Project
                gcloud config set project $GCP_PROJECT_ID
                
                # 3. Authenticate Docker for Artifact Registry
                gcloud auth configure-docker asia-south2-docker.pkg.dev --quiet
                
                # 4. Tag the locally built Docker image
                docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${FULL_IMAGE_NAME}
                
                # 5. Push the image to your existing Artifact Registry repo
                docker push ${FULL_IMAGE_NAME}
                
                echo "Image successfully pushed to ${FULL_IMAGE_NAME}"
            '''
		}
		}
            }
        }
	stage('Deploy to Cloud Run') {
		steps {
			echo 'Deploying Image to Google Cloud Run'
			withCredentials([file(credentialsId: 'saurabhs', variable: 'gcpCred')]) {
					withEnv(["GOOGLE_APPLICATION_CREDENTIALS=$gcpCred"]) {
						sh '''
							gcloud run deploy $SERVICE_NAME \
							--image=$FULL_IMAGE_NAME \
							--region=$REGION \
							--platform=managed \
							--allow-unauthenticated \
							--port=8090 \
							--memory=512Mi \
							--quiet
						'''
				}
			}
		}
	}
	stage('Get Cloud Run Service URL') {
            steps {
			echo 'Getting Cloud Run Service URL'
            		}
       	 	}
	}
}
