## 참고자료
+ [Nginx와 PHP-FPM 설정으로 고성능 웹 서버 구축](https://www.jaenung.net/tree/786?srsltid=AfmBOordEbBUcvczWz0WL3nv5TiJUpF1lXeoKImwH8J1hc-EmiuR3H-1)
+ [Installing LEMP Stack (Nginx, MariaDB, PHP8.1) on Ubuntu 22.04](https://blog.crowncloud.net/post/installing-lemp-stack-nginx-mariadb-php8-1-on-ubuntu-22-04/)
+ [How to Install Nginx, MariaDB, and PHP (LEMP) on Ubuntu 22.04 LTS](https://linuxiac.com/how-to-install-nginx-mariadb-php-on-ubuntu-22-04-lts/)
+ [How To Install Linux, Nginx, MariaDB, PHP (LEMP stack) on Debian 10](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mariadb-php-lemp-stack-on-debian-10)
***
## 0. 설치 준비/환경
+ 우분투 24.
***
## 1. Nginx 설치 및 기본 설정
Nginx를 설치하고 기본적인 설정을 하는 것부터 시작하겠습니다. 여기서는 Ubuntu 기반 시스템을 예로 사용한다.  
### 1.1 Nginx 설치
먼저 터미널을 열고 다음 명령어를 실행하여 Nginx를 설치
```
sudo apt update
sudo apt install nginx
```
설치가 완료되면 다음 명령어로 Nginx 서비스를 시작하고 부팅 시 자동으로 실행되도록 설정
```
sudo systemctl start nginx
sudo systemctl enable nginx
```
## 1.2 기본 설정 파일 구조 이해하기
Nginx의 주요 설정 파일들은 다음과 같은 위치에 있음
+ /etc/nginx/nginx.conf: 메인 설정 파일
+ /etc/nginx/sites-available/: 사이트 설정 파일들이 위치한 디렉토리
+ /etc/nginx/sites-enabled/: 활성화된 사이트 설정 파일들의 심볼릭 링크가 위치한 디렉토리  

_nginx.conf_ 파일은 전역 설정을 포함하고 있으며, 개별 사이트의 설정은 sites-available 디렉토리에 저장   
 사이트를 활성화하려면 해당 설정 파일의 심볼릭 링크를 sites-enabled 디렉토리에 생성  
```

```
