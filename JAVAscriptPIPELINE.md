# PIPELINE AS CODE-DOCUMENTATION

##### SERVER CREATION AND JENKINS SET UP

----

Here we need multiple servers for each individual tool we call it distributed builds

> Create and setup Test, Build, Repository, Deploy servers by following the below github URLs:
>
> https://github.com/DEICONX/PROJECT-SONAR-JAVA.git  for SonarQube setup
>
> https://github.com/DEICONX/JS-PROJECT-DEPLOY.git  for NodeJS/NPM setup and Nginx setup
>
> https://github.com/DEICONX/PROJECT-NEXUS-JAVA.git  for Nexus setup
>
> https://github.com/DEICONX/PROJECT-SAMPLE-JENKINS.git  for Jenkins installation
>
> Now the servers and setup of each tool are ready. SSH into terminal.

![](Screenshot%202025-11-07%20125336.png)

--------------------------

> Now let's generate SSH keys by logging in as Jenkins user 
>
> `sudo su jenkins` and now generate key using 
>
> `ssh-keygen` — we will now have a private key and public key stored in `.ssh`.

![](Screenshot%202025-11-03%20142323.png)

--------------------------------------

> Now I am connected to the web browser of Jenkins using `<public-ip>:8080`

![](Screenshot%202025-11-03%20142332.png)

---------------------------------

> Change directory to `.ssh` `cd .ssh`  
> `ls` and you can see/read the private and public keys. Copy the public key.

![](Screenshot%202025-11-03%20142401.png)

-----------------------------------

> Go to Sonar server terminal `ls -a`, you will find a `.ssh` folder `cd .ssh`  
> `ls` you will find `authorized_keys` and `sudo nano authorized_keys`.

![](Screenshot%202025-11-03%20142459.png)

-----------------------------------------

> Paste the public key here and save it.

![](Screenshot%202025-11-03%20142527.png)

------------------------------------------------------

> Go to Nexus server terminal `ls -a`, you will find a `.ssh` folder `cd .ssh`  
> `ls` you will find `authorized_keys` and `sudo nano authorized_keys`.

![](Screenshot%202025-11-03%20142601.png)

------------------------------

> Paste the public key here and save it.

![](Screenshot%202025-11-03%20142714.png)

-------------------------

> Go to another server terminal if needed, `ls -a` → `.ssh` → `authorized_keys` → `sudo nano authorized_keys`

![](Screenshot%202025-11-03%20142746.png)

-----------------------------------

> Paste the public key here and save it.

![](Screenshot%202025-11-03%20142813.png)

---------------------------

> Now Jenkins can SSH into other servers using the public key.  
> Confirm by logging in manually using each server public IP.

![](Screenshot%202025-11-03%20142948.png)

-----------------------

> Open Jenkins web browser and install necessary plugins for our pipeline:  
> GitHub, Maven, SonarQube, Artifact, SSH, Pipeline, Tomcat, Nexus.  
> Now let's add credentials.

![](Screenshot%202025-11-03%20143356.png)

--------------------------------------

### ADDING CREDENTIALS

------------

> Go to Settings → Credentials  
> You will see a dashboard. Select **System**.

![](Screenshot%202025-11-03%20143538.png)

---------------------------------------

> Now select **Global Credentials**.

![](Screenshot%202025-11-03%20143548.png)

-------------------

> Add credentials. Add your SonarQube token here:  
> Kind → Secret Text  
> ID → your token

![](Screenshot%202025-11-03%20143639.png)

--------------------------------------

> Now add your Jenkins private key generated using `ssh-keygen`:  
> Kind → SSH Username with private key  
> Private Key → Enter directly (your private key copied from Jenkins `.ssh`) and create

![](Screenshot%202025-11-03%20143713.png)

----------------------------------

> We have created/added our credentials to Jenkins.

![](Screenshot%202025-11-03%20143903.png)

-----------------

### SYSTEM AND TOOLS

-------------------

> Settings → System, scroll down  
> You will find SonarQube installations:  
> Name → your name, Server URL → your SonarQube URL, Server Authentication Token → your Sonar token and save.

![](Screenshot%202025-11-03%20144025.png)

-------------------------------

> Create a folder named `jenkins` in every server using  
> `mkdir jenkins`  
> `pwd` we can find the path `/home/ubuntu/jenkins`.

![](Screenshot%202025-11-03%20144124.png)

----------------------

> We need Java and Maven paths to configure tools in Jenkins browser:  
> Use `readlink -f $(which java)`  
> For Maven, use `readlink -f $(which mvn)`  
> Copy the path up to before `/bin`.

![](Screenshot%202025-11-03%20144332.png)

-------------------

> Settings → Tools → JDK → Add JDK  
> Name → any name, JAVA_HOME → paste the copied path.  
> Add all Java versions installed in servers.  
> Also download Node.js plugin, obtain path using `readlink -f $(which npm)` and add in tools.

![](Screenshot%202025-11-03%20144401.png)

---------------------------

# NODE CREATION

> Settings → Nodes  
> You will now see a built-in node created by Jenkins (default).  
> Click on **New Node** to create a node.

![](Screenshot%202025-11-03%20144749.png)

-----------------------

> Create a node for Nginx server:  
> Node Name → nginx  
> Type → Permanent Agent → Create  
> Hostname → your server IP  
> Credentials → the private key credential saved earlier.

![](Screenshot%202025-11-07%20122134.png)

-----------------------------

> Description → about node  
> Number of Executors → 1  
> Path → the folder created in each server (`/home/ubuntu/jenkins`)  
> Labels → important for pipeline usage.  
> Repeat to create 3 nodes. Ensure agent connects successfully.

![](Screenshot%202025-11-07%20122223.png)

------------------------------

# PIPELINE AS CODE – JAVASCRIPT JOB CREATION

> New Item → item name → item type (Pipeline) → OK

![](Screenshot%202025-11-07%20123048.png)

---------------

> Pipeline script for JavaScript deployment:


pipeline {
    agent { label 'sonarnpm' }

    environment {
        SONARQUBE_SERVER = 'sonarnpm'
        NEXUS_URL = 'http://54.242.57.238:8081/repository/JS2'
        NEXUS_ARTIFACT = 'pomodoro-app'
        NGINX_WEB_ROOT = '/var/www/html'
    }
    
    stages {
        stage('Checkout Code') {
            steps {
                echo '📦 Cloning source from GitHub...'
                checkout([$class: 'GitSCM',
                    branches: [[name: '*/main']], 
                    userRemoteConfigs: [[url: 'https://github.com/DEICONX/pomodoro-app-JS.git']]
                ])
            }
        }
    
        stage('Install Dependencies') {
            steps {
                echo '📥 Installing npm dependencies...'
                sh 'npm install'
                sh 'echo ✅ Dependencies installed!'
            }
        }
    
        stage('SonarQube Analysis') {
            steps {
                echo '🔍 Running SonarQube static analysis...'
                sh 'npm install --save-dev sonarqube-scanner'
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    sh '''
                        npx sonar-scanner \
                          -Dsonar.projectKey=pomodoro-app-js \
                          -Dsonar.projectName="Pomodoro App JS" \
                          -Dsonar.projectVersion=0.0.${BUILD_NUMBER} \
                          -Dsonar.sources=src \
                          -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
                          -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }
    
        stage('Run Tests') {
            steps {
                echo '🧪 Running tests...'
                sh 'npm test'
            }
        }
    
        stage('Build Artifact') {
            steps {
                echo '⚙️ Building application...'
                sh 'npm run build'
                sh 'echo ✅ Build Completed!'
                sh 'ls -lh dist/ || true'
            }
        }
    
        stage('Package Artifact') {
            steps {
                echo '📦 Creating tarball...'
                sh '''
                    VERSION="0.0.${BUILD_NUMBER}"
                    TARBALL="${NEXUS_ARTIFACT}-${VERSION}.tar.gz"
                    tar -czf "$TARBALL" -C dist .
                    echo "✅ Package created: $TARBALL"
                    ls -lh *.tar.gz
                '''
            }
        }
    
        stage('Upload Artifact to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'NEXUS_USR', passwordVariable: 'NEXUS_PSW')]) {
                    sh '''#!/bin/bash
                        set -e
                        VERSION="0.0.${BUILD_NUMBER}"
                        TARBALL="${NEXUS_ARTIFACT}-${VERSION}.tar.gz"

                        echo "📤 Uploading $TARBALL to Nexus..."

                        curl -v -u ${NEXUS_USR}:${NEXUS_PSW} --upload-file "$TARBALL" \
                          "${NEXUS_URL}/${TARBALL}"

                        echo "✅ Artifact uploaded successfully to Nexus!"
                    '''
                }
            }
        }
    
        stage('Deploy to Nginx') {
            agent { label 'nginx' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'NEXUS_USR', passwordVariable: 'NEXUS_PSW')]) {
                    sh '''#!/bin/bash
                        set -e
                        cd /tmp; rm -f *.tar.gz

                        VERSION="0.0.${BUILD_NUMBER}"
                        TARBALL="pomodoro-app-${VERSION}.tar.gz"
                        DOWNLOAD_URL="http://54.242.57.238:8081/repository/JS2/${TARBALL}"

                        echo "⬇️ Downloading tarball from: $DOWNLOAD_URL"
                        curl -f -u ${NEXUS_USR}:${NEXUS_PSW} -O "$DOWNLOAD_URL"

                        if [[ ! -f "$TARBALL" ]]; then
                            echo "❌ Download failed!"
                            exit 1
                        fi

                        echo "🚀 Deploying to Nginx..."
                        sudo mkdir -p ${NGINX_WEB_ROOT}
                        sudo rm -rf ${NGINX_WEB_ROOT}/*
                        sudo tar -xzf "$TARBALL" -C ${NGINX_WEB_ROOT}/
                        sudo chown -R www-data:www-data ${NGINX_WEB_ROOT}

                        echo "✅ Deployment successful! Application live on Nginx!"
                    '''
                }
            }
        }
    }
    
    post {
        success { echo '🎉 Pipeline completed successfully — Application live on Nginx!' }
        failure { echo '❌ Pipeline failed — Check Jenkins logs.' }
    }
}
![](Screenshot%202025-11-07%20123123.png)

--------------

> Save and run build now and go to pipeline overview 
>
> Here my pipeline build is successful 

![](Screenshot%202025-11-07%20125034.png)

----------------------

> Output of Sonarqube webpage

![](Screenshot%202025-11-07%20125055.png)

-----------------

> Output of Nexus webpage

![](Screenshot%202025-11-07%20125117.png)

-----------------------

> Output of our Javascript application on nginx webpage

![](Screenshot%202025-11-07%20125239.png)
