# PIPELINE AS CODE-DOCUMENTATION

##### SERVER CREATION AND JENKINS SET UP

----

Here we need multiple servers for each individual tool we call it distributed builds

> Create and setup Test, Build, Repository, Deploy servers by following the below github URL's 
>
> https://github.com/DEICONX/PROJECT-SONAR-JAVA.git  for sonarqube setup
>
> https://github.com/DEICONX/JS-PROJECT-DEPLOY.git  for nodejs/npm setup and nginx setup
>
> https://github.com/DEICONX/PROJECT-NEXUS-JAVA.git   for nexus setup
>
> https://github.com/DEICONX/PROJECT-SAMPLE-JENKINS.git  for Jenkins installation
>
> Now the servers and setup of each tool is ready SSH into terminal 

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 125336.png)

--------------------------

> Now lets generate ssh keys by log in as jenkins user 
>
> `sudo su jenkins` and now generate key using 
>
> `ssh-keygen` we will now have a private key and public key stored in .ssh 

![](C:\Users\jagan\Downloads\JAVAPI\Screenshot 2025-11-03 142323.png)

--------------------------------------

> Now iam connected to web browser of jenkins using `<public ip>:8080`

![](C:\Users\jagan\Downloads\JAVAPI\Screenshot 2025-11-03 142332.png)

---------------------------------

> change directory to .ssh `cd .ssh` 
>
> ls and you can see/read the private and public keys
>
> copy the public key

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142401.png)

-----------------------------------

> go to sonar server terminal`ls -a` you will find a .ssh folder `cd .ssh` 
>
> `ls` you find authorized_keys and `sudo nano authorized keys` 

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142459.png)

-----------------------------------------

> Paste the public key here and save it

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142527.png)

------------------------------------------------------

> go to nexus server terminal `ls -a` you will find a .ssh folder `cd .ssh` 
>
> `ls` you find authorized_keys and `sudo nano authorized keys` 

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142601.png)

------------------------------

> Paste the public key here and save it

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142714.png)

-------------------------

> go to nexus server terminal `ls -a` you will find a .ssh folder `cd .ssh` 
>
> `ls` you find authorized_keys and `sudo nano authorized keys` 

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142746.png)

-----------------------------------

> Paste the public key here and save it

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142813.png)

---------------------------

> Now jenkins can itself ssh into other servers by using ssh public key
>
> we can confirm that by log in manually using each server public ip

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 142948.png)

-----------------------

> Open jenkins web browser and install necessary plugins for our pipeline 
>
> Github,maven,sonarqube,artifact,ssh,pipeline,tomcat,nexus
>
> We are ready with jenkins and now lets add credentials

![](C:\Users\jagan\Downloads\PIPELINE DOC\JENKINSCONF\Screenshot 2025-11-03 143356.png)

--------------------------------------

### ADDING CREDENTIALS

------------

> Go to settings---->credentials
>
> you will see a dashboard select system 

![](C:\Users\jagan\Downloads\PIPELINE DOC\CREDENTIALS\Screenshot 2025-11-03 143538.png)

---------------------------------------

> Now select Global Credentials

![](C:\Users\jagan\Downloads\PIPELINE DOC\CREDENTIALS\Screenshot 2025-11-03 143548.png)

-------------------

> Add credentials and now we will add our sonarqube token here, create
>
> kind--->secret text, ID----->your token

![](C:\Users\jagan\Downloads\PIPELINE DOC\CREDENTIALS\Screenshot 2025-11-03 143639.png)

--------------------------------------

> Now we will add our jenkins private key which we have generated using ssh-keygen
>
> kind---->SSH username with private key
>
> private key--->Enter directly(your private key copied from jenkins .ssh) and create

![](C:\Users\jagan\Downloads\PIPELINE DOC\CREDENTIALS\Screenshot 2025-11-03 143713.png)

----------------------------------

> We have created/added our credentials to Jenkins

![](C:\Users\jagan\Downloads\PIPELINE DOC\CREDENTIALS\Screenshot 2025-11-03 143903.png)

-----------------

### SYSTEM AND TOOLS

-------------------

> Settings--->system ,scroll down
>
> you will find sonar qube installations 
>
> Name-->your name, Server URL-->your sonarqube URL, server authentication token-->your Sonar token and save 

![](C:\Users\jagan\Downloads\PIPELINE DOC\TOOLS\Screenshot 2025-11-03 144025.png)

-------------------------------

> Create a folder name jenkins in every server using 
>
> `mkdir jenkins`  pwd we can find the path /home/ubuntu/jenkins

![](C:\Users\jagan\Downloads\PIPELINE DOC\TOOLS\Screenshot 2025-11-03 144124.png)

----------------------

> We need Java,maven paths to configure tools in jenkins browser
>
> Use `readlink -f $(which java) `
>
> for maven use `readlink -f $(which mvn)` 
>
> Note: copy the path upto before /bin

![](C:\Users\jagan\Downloads\PIPELINE DOC\TOOLS\Screenshot 2025-11-03 144332.png)

-------------------

> Settings-->tools-->JDK-->Add JDK
>
> Name-->any name, JAVA_HOME-->paste the copied path
>
> Note: Add all the java versions which you have installed in servers
>
> and also download node js plugin and obtain path using `readlink -f $(which npm)` and add that in tools

![](C:\Users\jagan\Downloads\PIPELINE DOC\TOOLS\Screenshot 2025-11-03 144401.png)

---------------------------

# NODE CREATION

> Settings-->nodes
>
> You will now see a built in node its is created by jenkins (default)
>
> Click on New node to create a node

![](C:\Users\jagan\Downloads\PIPELINE DOC\NODES\Screenshot 2025-11-03 144749.png)

-----------------------

> Lets Create a node for nginx server 
>
> Node name --> nginx
>
> type-->permanent agent-->create
>
> Give the hostname-->your server ip and credentials is which we have saved in our jenkins private key credentials

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 122134.png)

-----------------------------

> Description-->about node
>
> number of executors-->1
>
> here we have to give our path that is the folder which we have created in each server Jenkins
>
> it indicates/tells jenkins where the work should be stored 
>
> labels are very important we should include them in pipeline as code to do job give any label name 
>
> here our node is created 
>
> (NOTE: I HAVE DONE JAVA PIPELINE FIRST SO NPN IS IN SAME SERVER OF SONAR-MVN I HAVE JUST CHANGED NAME OF THE NODE TO sonarnpm )
>
> Follow the same process and  create 3 nodes and they should show agent connected successfully![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 122223.png)



------------------------------

# PIPELINE AS CODE- JAVASCRIPT JOB CREATION

> New item --> itemname -->item type(pipeline)--> ok

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 123048.png)

---------------

> Here you can write pipeline script for javascript deployment 
>
> it should include all the commands to be executed 
>
> my pipeline script:
>
> pipeline {
>     agent { label 'sonarnpm' }
>
>     environment {
>         SONARQUBE_SERVER = 'sonarnpm'
>         NEXUS_URL = 'http://54.242.57.238:8081/repository/JS2'
>         NEXUS_ARTIFACT = 'pomodoro-app'
>         NGINX_WEB_ROOT = '/var/www/html'
>     }
>     
>     stages {
>         stage('Checkout Code') {
>             steps {
>                 echo '📦 Cloning source from GitHub...'
>                 checkout([$class: 'GitSCM',
>                     branches: [[name: '*/main']], 
>                     userRemoteConfigs: [[url: 'https://github.com/DEICONX/pomodoro-app-JS.git']]
>                 ])
>             }
>         }
>     
>         stage('Install Dependencies') {
>             steps {
>                 echo '📥 Installing npm dependencies...'
>                 sh 'npm install'
>                 sh 'echo ✅ Dependencies installed!'
>             }
>         }
>     
>         stage('SonarQube Analysis') {
>             steps {
>                 echo '🔍 Running SonarQube static analysis...'
>                 sh 'npm install --save-dev sonarqube-scanner'
>                 withSonarQubeEnv("${SONARQUBE_SERVER}") {
>                     sh '''
>                         npx sonar-scanner \
>                           -Dsonar.projectKey=pomodoro-app-js \
>                           -Dsonar.projectName="Pomodoro App JS" \
>                           -Dsonar.projectVersion=0.0.${BUILD_NUMBER} \
>                           -Dsonar.sources=src \
>                           -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
>                           -Dsonar.sourceEncoding=UTF-8
>                     '''
>                 }
>             }
>         }
>     
>         stage('Run Tests') {
>             steps {
>                 echo '🧪 Running tests...'
>                 sh 'npm test'
>             }
>         }
>     
>         stage('Build Artifact') {
>             steps {
>                 echo '⚙️ Building application...'
>                 sh 'npm run build'
>                 sh 'echo ✅ Build Completed!'
>                 sh 'ls -lh dist/ || true'
>             }
>         }
>     
>         stage('Package Artifact') {
>             steps {
>                 echo '📦 Creating tarball...'
>                 sh '''
>                     VERSION="0.0.${BUILD_NUMBER}"
>                     TARBALL="${NEXUS_ARTIFACT}-${VERSION}.tar.gz"
>                     tar -czf "$TARBALL" -C dist .
>                     echo "✅ Package created: $TARBALL"
>                     ls -lh *.tar.gz
>                 '''
>             }
>         }
>     
>         stage('Upload Artifact to Nexus') {
>             steps {
>                 withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'NEXUS_USR', passwordVariable: 'NEXUS_PSW')]) {
>                     sh '''#!/bin/bash
>                         set -e
>                         VERSION="0.0.${BUILD_NUMBER}"
>                         TARBALL="${NEXUS_ARTIFACT}-${VERSION}.tar.gz"
>     
>                         echo "📤 Uploading $TARBALL to Nexus..."
>     
>                         curl -v -u ${NEXUS_USR}:${NEXUS_PSW} --upload-file "$TARBALL" \
>                           "${NEXUS_URL}/${TARBALL}"
>     
>                         echo "✅ Artifact uploaded successfully to Nexus!"
>                     '''
>                 }
>             }
>         }
>     
>         stage('Deploy to Nginx') {
>             agent { label 'nginx' }
>             steps {
>                 withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'NEXUS_USR', passwordVariable: 'NEXUS_PSW')]) {
>                     sh '''#!/bin/bash
>                         set -e
>                         cd /tmp; rm -f *.tar.gz
>     
>                         VERSION="0.0.${BUILD_NUMBER}"
>                         TARBALL="pomodoro-app-${VERSION}.tar.gz"
>                         DOWNLOAD_URL="http://54.242.57.238:8081/repository/JS2/${TARBALL}"
>     
>                         echo "⬇️ Downloading tarball from: $DOWNLOAD_URL"
>                         curl -f -u ${NEXUS_USR}:${NEXUS_PSW} -O "$DOWNLOAD_URL"
>     
>                         if [[ ! -f "$TARBALL" ]]; then
>                             echo "❌ Download failed!"
>                             exit 1
>                         fi
>     
>                         echo "🚀 Deploying to Nginx..."
>                         sudo mkdir -p ${NGINX_WEB_ROOT}
>                         sudo rm -rf ${NGINX_WEB_ROOT}/*
>                         sudo tar -xzf "$TARBALL" -C ${NGINX_WEB_ROOT}/
>                         sudo chown -R www-data:www-data ${NGINX_WEB_ROOT}
>     
>                         echo "✅ Deployment successful! Application live on Nginx!"
>                     '''
>                 }
>             }
>         }
>     }
>     
>     post {
>         success { echo '🎉 Pipeline completed successfully — Application live on Nginx!' }
>         failure { echo '❌ Pipeline failed — Check Jenkins logs.' }
>     }
> }

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 123123.png)

--------------

> Save and run build now and go to pipeline overview 
>
> Here my pipeline build is successful 

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 125034.png)

----------------------

> Output of Sonarqube webpage

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 125055.png)

-----------------

> Output of Nexus webpage

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 125117.png)

-----------------------

> Output of our Javascript application on nginx webpage

![](C:\Users\jagan\Downloads\JSPI\Screenshot 2025-11-07 125239.png)
