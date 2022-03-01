<img src=https://user-images.githubusercontent.com/26589722/156223280-7b935a7f-5734-4872-b120-c1af9143502d.png />


## AWS EC2 💻

|Type|vCPU|Memory(GiB)|
|:--:|:--:|:--:|
|t2.micro|1|1|

## EC2 Instance (Ubuntu Server 18.04 LTS) Settings

### 1. Nginx Setting

#### Nginx란?
 - 엔진엑스(Nginx)는 동시접속 처리에 특화된 웹 서버입니다.

#### Nginx 사용한 이유?
 - 정적 파일을 처리하는 HTTP 서버역할
 - 클라이언트와 앱서버 사이를 중계하는 리버스 프록시 역할
 - EC2에 설치된 Jenkins와 테스트서버를 공격으로부터 보호 역할
 - https 이용 목적

#### 기본 설치
```js
sudo apt update
sudo apt install nginx
service nginx status
http://my-ec2-ip 을 통해 nginx 기본 화면 나온다면 성공입니다.
```
#### Nginx 설정
```js
cd /etc/nginx/sites-available
vim default 
```
<details>
<summary>Nginx 설정보기</summary>
<div markdown="1">

<br>

```js

upstream react-dev{
   server localhost:90;
}

## 테스트 서버 http
server { 
   listen 80; 
   server_name www.react-dev.p-e.kr react-dev.p-e.kr;
   charset UTF-8;
   location / {
      proxy_pass http://react-dev;
   }

  error_page 404 403 /;
}

upstream jenkins{
   server localhost:8080;
}
## 젠킨스 http
server { 
   listen 80; 
   server_name www.jenkins.p-e.kr jenkins.p-e.kr;
   return 301 https://$host$request_uri;
}
## 젠킨스 https
server{
   listen 443 ssl; 
   
   server_name www.jenkins.p-e.kr jenkins.p-e.kr;
   charset UTF-8;
   
   location / {
        proxy_pass http://jenkins;
   }
   error_page 404 403 /;

  ssl_certificate /etc/letsencrypt/live/www.mw.r-e.kr/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/www.mw.r-e.kr/privkey.pem;
}

```

</div>
</details>

### 2. Jenkins Setting

#### Jenkins란?
 - 지속적인 통합(Continuous integration,CI)과 지속적 배포(Continuous delivery, CD) 환경을 구축하기 위한 도구입니다. 빌드, 테스트, 배포 프로세스를 자동화 하여 품질과 개발 생산성을 높이 수 있습니다.

#### Jenkins 역할
 - CI를 통해 코드의 품질을 높이기
 - CD를 통해 프론트,백엔드 진행 상황 공유 및 이중 체크를 실제 배포 전 버그를 미리 찾기

#### 기본 설치

```js
apt-get update
sudo apt install openjdk-11-jdk
java -version
sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
echo deb http://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list'
sudo apt-get install jenkins
service jenkins start
service jenkins status
http://my-ec2-ip:8080 을 통해 jenkins 화면이 나온다면 성공입니다.
```
<details>
<summary>Jenkins 설정보기</summary>
<div markdown="1">

<br>

```js
pipeline {
    agent any
    tools{
        git "git"
    }
    environment { 
        SLACK_CHANNEL = '#프론트배포'
        MESSAGE = "${env.JOB_NAME} [${env.BUILD_NUMBER}] \n URL: ${env.BUILD_URL} \n BRANCH : $REF \n PUSHER : $PUSHER_NAME ($PUSHER_EMAIL) "
        SUCCESS_MESSAGE = "SUCCESSFUL: ${MESSAGE}"
        ERROR_MESSAGE = "FAILED: ${MESSAGE}"
        START_MESSAGE = "STARTED: ${MESSAGE}"
    }
    // stages 하위에는 stage가 있고
    // stage는 stpes로 나뉘어 작업을 한다.
    stages {
        stage("prepare"){
            steps{
                echo 'prepare'
                git branch: "${BRANCH}", credentialsId: "GIT_ACCOUNT", url: 'https://github.com/Book-Pie/FE.git'
                sh  'ls -al'
            }
        }
        // CD 시작
        stage('start') {
            steps {
                echo '=====================start====================='
                slackSend (channel: "${SLACK_CHANNEL}", color: '#FFFF00', message: "${START_MESSAGE}")
            }
        }
        // 리액트 빌드 시작
        stage('build') {
            steps {
                script {
                    try{
                        echo '=====================build====================='
                        sh 'ls -al'
                        sh "git checkout "
                        sh "sudo yarn install"
                        sh "sudo yarn build"
                    }catch(Exception e){
                        slackSend (channel: "${SLACK_CHANNEL}", color: '#FF0000', message: "${ERROR_MESSAGE}")
                    }
                }
            }
        }
        // 리액트 도커에 deploy 
        stage('deploy') {
            steps {
                script {
                    try{
                         echo '=====================deploy====================='
                         sh "ls -al"
                         sh "docker rm -f `docker ps -a -q`"
                         sh "docker rmi `docker images -q`"
                         sh "docker-compose up -d"
                    }catch(Exception e){
                        slackSend (channel: "${SLACK_CHANNEL}", color: '#FF0000', message: "${ERROR_MESSAGE}")
                    }
                }
            }
        }
    }
    post {
        success {
            slackSend (channel: "${SLACK_CHANNEL}", color: '#00FF00', message: "${SUCCESS_MESSAGE}")       
        }
        failure {
            slackSend (channel: "${SLACK_CHANNEL}", color: '#FF0000', message: "${ERROR_MESSAGE}")       
        }
    }
}

```

</div>
</details>

### 3. Docker Setting

#### Docker란?
 -  컨테이너 기반의 오픈소스 가상화 플랫폼입니다.

#### Docker 사용한 이유?
 - 동일한 리액트 배포환경을 구성하기 위해 사용했습니다.

#### 기본 설치
```js
// 오래된 도커 버전은 삭제 후 새 버전으로 다운로드 하기위한 과정
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
docker -v
service docker start
service docker status
```

<details>
<summary>Docker 설정보기</summary>
<div markdown="1">

<br>

```js
FROM nginx:latest

# Workdir 한줄로 이동되고, 없으면 디렉토리 만들고 이동 or RUN mkdir /app
WORKDIR /app
# 도커컨테이너 접속되어있는 상태입니다.
RUN mkdir ./build
ADD ./build ./build

# 도커 nginx 설정 파일 삭제
RUN rm /etc/nginx/conf.d/default.conf
# nginx 설정 파일 복사
COPY nginx.conf /etc/nginx/conf.d

CMD ["nginx", "-g", "daemon off;"]

```

</div>
</details>

## 기술적 챌린지

### 1. EC2 환경에서 Jenkins가 React Build 시 JavaScript heap out of memory 현상 발생

#### 현상
 - 로컬 환경이 아닌 EC2 환경에서 빌드 시 메모리 부족으로 빌드가 안되는 오류 발생

#### 예상
 - EC2 t2. micro의 메모리는 1기가 밖에 안되어서 자원 부족으로 빌드가 중단되는 거로 확인

#### 생각 했던 방법
- EC2 물리적 메모리를 늘리자. 
  - 이 방법은 추가 비용이 발생할 수 있어서 보류하였다.
-  젠킨스와 테스트 서버 환경을 분리하자
    - 처음부터 끝까지 다시 세팅을 해야 해서 최종 선택지로 보류하였다.

#### 해결 방법
- 리눅스의 하드디스크를 가상메모리로 전환해주는 [스왑](aws.amazon.com/ko/premiumsupport/knowledge-center/ec2-memory-swap-file) 기술 사용
- 스왑 기술을 이용하여 1G였던 메모리를 3G까지 늘렸습니다. 
```js
              total        used        free      shared  buff/cache   available
Mem:           974M        737M         66M         72K        169M         94M
Swap:          1.6G        1.0G        607M
```

#### 느낀 점
- 늘 메모리가 넘쳐나는 환경에서 개발을 하다 보니 메모리 부족으로 컴퓨터가 작동을 안 할 거란 생각을 못했던 거 같다. 제한된 자원에서 환경을 구축을 진행해보며 좋은 경험이었고 기초적인 것부터 점검해나가는 시도를 해야겠다.




