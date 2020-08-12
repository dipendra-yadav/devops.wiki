**Launching Jenkins as Docker container.**
***


>step1
compose docker file// we a have used docker-compse file.(docker-compose must be installed)
install plugins for your Jenkins.

> step2 
> run the container.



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



**Refer Repo - jenkins-devops-microservice-pipeline**