Как запустить jenkins и прописать volume для сохранения конфигов на хосте     
`docker run -p 8080:8080 -p 50000:50000 -v "E:\var":/var/jenkins_home jenkins/jenkins:lts`