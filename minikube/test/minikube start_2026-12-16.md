# 미니큐브 시작

https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download

## 설치

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

god은(는) sudoers 설정 파일에 없습니다.

```bash
[god@localhost ~]$ curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100  136M  100  136M    0     0  7530k      0  0:00:18  0:00:18 --:--:-- 10.6M
[sudo] god의 암호:
god은(는) sudoers 설정 파일에 없습니다.  이 시도를 보고합니다.
```

god 사용자를 wheel 그룹에 추가하는 명령입니다. RHEL, CentOS, Rocky, Fedora 계열에서는 보통 wheel 그룹에 sudo 권한이 있어서, 사실상 관리자 권한을 주는 셈입니다.

```bash
usermod -aG wheel god
```

```bash
[root@localhost ~]# usermod -aG wheel god
```

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

```bash
[god@localhost ~]$ curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100  136M  100  136M    0     0  19.4M      0  0:00:06  0:00:06 --:--:-- 23.7M
[sudo] god의 암호:
```

## 클러스터를 시작하세요

관리자 권한이 있는 터미널(루트 계정으로 로그인하지 않은 상태)에서 다음 명령을 실행하세요.

```bash
minikube start
```

minikube가 클러스터를 띄울 컨테이너 런타임이나 가상화 도구(드라이버)가 하나도 없어서 난 오류입니다. minikube 자체는 정상이니 드라이버 하나만 설치하면 되고, 가장 무난한 Docker를 권합니다.

```
[god@localhost ~]$ minikube start
* Rocky 9.7 의 minikube v1.39.0
* Unable to pick a default driver. Here is what was considered, in preference order:
* 또는 다음 드라이버 중 하나를 설치할 수 있습니다:
  - docker: Not installed: exec: "docker": executable file not found in $PATH
  - kvm2: Not installed: libvirt group membership check failed:
user is not a member of the appropriate libvirt group
  - qemu2: Not installed: exec: "qemu-system-x86_64": executable file not found in $PATH
  - podman: Not installed: exec: "podman": executable file not found in $PATH
  - virtualbox: Not installed: unable to find VBoxManage in $PATH

X Exiting due to DRV_NOT_DETECTED: No possible driver was detected. Try specifying --driver, or see https://minikube.sigs.k8s.io/docs/start/
```

https://docs.docker.com/

빠른 설치

```bash
curl -fsSL https://get.docker.com | sudo sh
```

get.docker.com의 문제라기보다, 중간에서 인증서가 바뀌고 있을 가능성이 큽니다. 회사망이라면 보안 장비(SSL 검사 프록시)가 HTTPS를 복호화한 뒤 사내 CA로 다시 서명하는데, 이 서버가 그 CA를 신뢰하지 않으면 이 에러가 납니다.

```bash
[god@localhost ~]$ curl -fsSL https://get.docker.com | sudo sh
curl: (60) SSL certificate problem: self-signed certificate in certificate chain
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

사내 루트 CA 등록

루트 CA 파일은 IT/보안팀에서 PEM 형식으로 받으세요. 위 명령에 출력된 인증서를 그대로 등록하면 진짜인지 확인할 수 없습니다.

RHEL/CentOS/Rocky 계열:

```bash
sudo cp company-ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

```bash
[god@localhost ~]$ sudo update-ca-trust
```

빠른 설치

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
[god@localhost ~]$ curl -fsSL https://get.docker.com | sudo sh
# Executing docker install script, commit: 8ad27bd3ac871feabe62f1d926c4067800c1732f
+ command_exists dnf5
+ command -v dnf5
+ command_exists dnf
+ command -v dnf
+ sh -c 'dnf -y -q --setopt=install_weak_deps=False install dnf-plugins-core'
GPG키 0x350D275D 가져오는 중:
사용자 ID : "Rocky Enterprise Software Foundation - Release key 2022 <releng@rockylinux.org>"
지문: 21CB 256A E16F C54C 6E65 2949 702D 426D 350D 275D
출처 : /etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9

향상되었습니다:
  dnf-plugins-core-4.3.0-27.el9.noarch                                                       python3-dnf-plugins-core-4.3.0-27.el9.noarch

+ sh -c 'rm -f /etc/yum.repos.d/docker-ce.repo  /etc/yum.repos.d/docker-ce-staging.repo'
+ sh -c 'dnf config-manager --add-repo https://download.docker.com/linux/rocky/docker-ce.repo'
다음 위치에서 레포 추가 : https://download.docker.com/linux/rocky/docker-ce.repo
+ '[' stable '!=' stable ']'
+ sh -c 'dnf makecache'
Docker CE Stable - x86_64                                                                                                                                       84 kB/s |  17 kB     00:00
Rocky Linux 9 - BaseOS                                                                                                                                         7.2 kB/s | 4.3 kB     00:00
Rocky Linux 9 - AppStream                                                                                                                                      8.4 kB/s | 4.8 kB     00:00
Rocky Linux 9 - Extras                                                                                                                                         5.4 kB/s | 3.1 kB     00:00
메타 자료 캐쉬가 생성되었습니다.
+ sh -c 'dnf -y -q --best install docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-ce-rootless-extras docker-buildx-plugin docker-model-plugin'
GPG키 0x621E9F35 가져오는 중:
사용자 ID : "Docker Release (CE rpm) <docker@docker.com>"
지문: 060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35
출처 : https://download.docker.com/linux/rocky/gpg

향상되었습니다:
  selinux-policy-38.1.86-1.el9.noarch                                                       selinux-policy-targeted-38.1.86-1.el9.noarch
설치되었습니다:
  container-selinux-4:2.250.0-1.el9.noarch      containerd.io-2.4.3-1.el9.x86_64                    docker-buildx-plugin-0.39.1-1.el9.x86_64      docker-ce-3:29.10.2-1.el9.x86_64
  docker-ce-cli-1:29.10.2-1.el9.x86_64          docker-ce-rootless-extras-29.10.2-1.el9.x86_64      docker-compose-plugin-5.8.1-1.el9.x86_64      docker-model-plugin-1.2.10-1.el9.x86_64
  tar-2:1.34-13.el9_8.x86_64

Using systemd to manage Docker service
+ sh -c 'systemctl enable --now docker.service 2>/dev/null'
INFO: Docker daemon enabled and started

+ sh -c 'docker version'
Client: Docker Engine - Community
 Version:           29.10.2
 API version:       1.57
 Go version:        go1.27.5
 Git commit:        57d3ebd
 Built:             Thu Dec 10 20:25:57 2026
 OS/Arch:           linux/amd64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          29.10.2
  API version:      1.57 (minimum version 1.40)
  Go version:       go1.27.5
  Git commit:       d47b472
  Built:            Thu Dec 10 20:26:45 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.4.3
  GitCommit:        4c315d1b6e22360ebab31214e9e4302f503988df
 runc:
  Version:          1.5.3
  GitCommit:        v1.5.3-0-g46365c62
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

================================================================================

To run Docker as a non-privileged user, consider setting up the
Docker daemon in rootless mode for your user:

    dockerd-rootless-setuptool.sh install

Visit https://docs.docker.com/go/rootless/ to learn about rootless mode.


To run the Docker daemon as a fully privileged service, but granting non-root
users access, refer to https://docs.docker.com/go/daemon-access/

WARNING: Access to the remote API on a privileged Docker daemon is equivalent
         to root access on the host. Refer to the 'Docker daemon attack surface'
         documentation for details: https://docs.docker.com/go/attack-surface/

================================================================================
```

Docker Engine 빠른 설치

https://docs.docker.com/get-docker/engine/

설치를 확인하세요

테스트 컨테이너를 실행하세요:

```bash
sudo docker run hello-world
```

설치가 성공적으로 완료되면 컨테이너에 확인 메시지가 출력됩니다.

```bash
[god@localhost ~]$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
d5e71e642bf5: Download complete
Digest: sha256:8c1bdbe92e92a6c632bd8ece95b3547a40c7607df1e44fd91f649a030a4abdd1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

```bash
docker run hello-world
```

현재 사용자(god)에게 Docker 소켓에 접근할 권한이 없어서 나는 오류입니다. 보통 docker 그룹에 추가하면 해결됩니다.

```bash
[god@localhost ~]$ docker run hello-world
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

Docker Engine의 Linux 설치 후 단계

https://docs.docker.com/engine/install/linux-postinstall/

루트 사용자가 아닌 사용자로 Docker를 관리하세요

그룹 에 사용자를 추가하세요 docker.

```bash
sudo usermod -aG docker $USER
```

```bash
docker run hello-world
```

```bash
[god@localhost ~]$ docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

## 클러스터와 상호 작용하세요

```bash
kubectl get po -A
```

```bash
[god@localhost ~]$ kubectl get po -A
-bash: kubectl: 명령어를 찾을 수 없음
```

```bash
minikube kubectl -- get po -A
```

```bash
[god@localhost ~]$ minikube kubectl -- get po -A
    > kubectl.sha256:  64 B / 64 B [-------------------------] 100.00% ? p/s 0s
    > kubectl:  59.02 MiB / 59.02 MiB [------------] 100.00% 27.02 MiB p/s 2.4s
error: no server found for cluster "minikube"
```

```bash
minikube start
```

~/.bashrc

```bash
alias kubectl="minikube kubectl --"
```

```bash
sudo firewall-cmd --permanent --add-port=7080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```
