pipeline {
	agent any

	stages {
		stage('Checkout Code') {
			steps {
				git branch: 'main',
					url: 'git@github.com:MUJTABA8080/devops-java-demo.git'
}
}

stage('Build with Maven') {
steps {
	sh 'mvn clean package'
}
}

stage('Archive Artifact') {
steps {
		archiveArtifacts artifacts: 'target/*.jar', fingerprint:true

}
}
}
}
