# ex5repojenkins
pipeline{
    agent any
    
    stages{
        stage('Generate Site'){
            steps{
                script{
                    sh 'rm -rf site || true'
                    sh 'mkdir -p site/assets'
                    
                    writeFile file: 'site/index.html', text: ''' 
                    
<html>
<head>
<title> Karunya Page </title>
<style>

body {

background-color: pink;
color: black;
display: flex;
justify-content: center;
text-align: center;
}

.card {

background-color: black;
color: white;
text-align: center;
padding: 2em;
margin: auto;
}

</style>
</head>
<body>

<h1> This is Karunya Page! </h1>
<div class="card">

<p> This is a simple page. For showing docker and ci cd demo </p>
</div>
</body>
</html>


                    
                    '''
                }
            }
        }
        
        stage('Publish HTML'){
            steps{
            publishHTML([
                allowMissing: false,
                keepAll: true,
                alwaysLinkToLastBuild: true,
                reportDir: 'site',
                reportFiles: 'index.html',
                reportName: 'Karunya Page'
                
                ])
            }
        }
    }


post {
    always {
        archiveArtifacts artifacts: 'site/**', fingerprint: true
    }
}
}
docker-compose.yml
version: '3.8'

services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins_home
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  jenkins_home:
    driver: local
docker compose up -d
docker exec jenkins_home cat /var/jenkins_home/secrets/initialAdminPassword
