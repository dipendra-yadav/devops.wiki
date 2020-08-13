**Launching Jenkins as Docker container.**
***


>step1
compose docker file// we a have used docker-compse file.(docker-compose must be installed)
install plugins for your Jenkins.

> step2 
> run the docker container-->Jenkins would be up & Running.



> step3
> create script//PipeLine

**/Jenkinsfile**

```java
//SCRIPTED
/*node {
	stage('Build') {
		echo "Build"
	}
	stage('Test') {
		echo "Test"
	}
	stage('IntegrationTest') {
		echo "IntegrationTest"
	}
} */



//DECLARATIVE
pipeline {
	agent any
	stages {
		stage('Build') {
			steps {
				echo  "build"
			}
		}

        stage('Test') {
			steps {
				echo  "Test"
			}
		}

		stage('Integration Test') {
			steps {
				echo  "Integration Test"
			}
		}
	
	}
	post {

        always {
			echo 'Im awesome.I run always'
		}
		success {
			echo 'I run when you are successful'
		}
		failure {
			echo 'I run when you fail'
		}


	}

````
}

scripted PipeLine vs  Declarative PipeLine
***


**/Jenkinsfile**
```java
/DECLARATIVE 
pipeline {
	//Docker Image as PipeLine Agent
	agent { 
		docker { 
			image 'maven:3.3.3' 
		}
	 }
	stages {
		stage('Build') {
			steps {
				sh  'mvn --version'
			}
		}

        stage('Test') {
			steps {
				echo  "Test"
			}
		}

		stage('Integration Test') {
			steps {
				echo  "Integration Test"
			}
		}
	
	}
	post {

        always {
			echo 'Im awesome.I run always'
		}
		success {
			echo 'I run when you are successful'
		}
		failure {
			echo 'I run when you fail'
		}


	}

	
}
````
> step4#  docker Image Push
````java
//DECLARATIVE
pipeline {
	agent any
	// agent { docker { image 'maven:3.6.3'} }
	// agent { docker { image 'node:13.8'} }
	environment {
		dockerHome = tool 'myDocker'
		mavenHome = tool 'myMaven'
		PATH = "$dockerHome/bin:$mavenHome/bin:$PATH"
	}

	stages {
		stage('Checkout') {
			steps {
				sh 'mvn --version'
				sh 'docker version'
				echo "Build"
				echo "PATH - $PATH"
				echo "BUILD_NUMBER - $env.BUILD_NUMBER"
				echo "BUILD_ID - $env.BUILD_ID"
				echo "JOB_NAME - $env.JOB_NAME"
				echo "BUILD_TAG - $env.BUILD_TAG"
				echo "BUILD_URL - $env.BUILD_URL"
			}
		}
		stage('Compile') {
			steps {
				sh "mvn clean compile"
			}
		}

		stage('Test') {
			steps {
				sh "mvn test"
			}
		}

		stage('Integration Test') {
			steps {
				sh "mvn failsafe:integration-test failsafe:verify"
			}
		}

		stage('Package') {
			steps {
				sh "mvn package -DskipTests"
			}
		}

		stage('Build Docker Image') {
			steps {
				//"docker build -t yadavdipendra/currency-exchange-devops:$env.BUILD_TAG"
				script {
					dockerImage = docker.build("yadavdipendra/currency-exchange-devops:${env.BUILD_TAG}")
				}

			}
		}

		stage('Push Docker Image') {
			steps {
				script {
					docker.withRegistry('', 'dockerhub') {
						dockerImage.push();
						dockerImage.push('latest');
					}
				}
			}
		}
	} 
	
	post {
		always {
			echo 'I run always'
		}
		success {
			echo 'I run when you are successfull'
		}
		failure {
			echo 'I run when you fail'
		}
	}
}
````



**Refer Repo - jenkins-devops-microservice-pipeline**