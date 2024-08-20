`Welcome to the pycode wiki!`
`윈도우 운영체제에서 ansible을 실행하기 위해서는 wsl 설치가 필요. `


`Windows11 기준 Linux용 윈도우즈 하위 시스템 켜기`

`설정 검색에서 기능검색후 기타 윈도우즈 기능 선택후→ Linux용 Windows 하위시스템 옵션 체크`


`![image](https://github.com/user-attachments/assets/c5263dc8-ad5c-4bab-aca7-334acc898aa1)`
`![image](https://github.com/user-attachments/assets/bd9325f3-db05-4789-825a-03dff4be4968)`



`List available Linux distributions 설치 `
`PS C:\> wsl --list --online`
`다음은 설치할 수 있는 유효한 배포판 목록입니다.`
`'wsl.exe --install <Distro>'를 사용하여 설치합니다.`

`NAME                                   FRIENDLY NAME`
`Ubuntu                                 Ubuntu`
`Debian                                 Debian GNU/Linux`
`kali-linux                             Kali Linux Rolling`
`Ubuntu-18.04                           Ubuntu 18.04 LTS`
`Ubuntu-20.04                           Ubuntu 20.04 LTS`
`Ubuntu-22.04                           Ubuntu 22.04 LTS`
`Ubuntu-24.04                           Ubuntu 24.04 LTS`
`OracleLinux_7_9                        Oracle Linux 7.9`
`OracleLinux_8_7                        Oracle Linux 8.7`
`OracleLinux_9_1                        Oracle Linux 9.1`
`openSUSE-Leap-15.6                     openSUSE Leap 15.6`
`SUSE-Linux-Enterprise-15-SP5           SUSE Linux Enterprise 15 SP5`
`SUSE-Linux-Enterprise-Server-15-SP6    SUSE Linux Enterprise Server 15 SP6`
`openSUSE-Tumbleweed                    openSUSE Tumbleweed`
`PS C:\> wsl --install Debian`
`설치 중: Debian GNU/Linux`
`Debian GNU/Linux이(가) 설치되었습니다.`
`Debian GNU/Linux을(를) 시작하는 중...`
`Installing, this may take a few minutes...`
`Please create a default UNIX user account. The username does not need to match your Windows username.`
`For more information visit: https://aka.ms/wslusers`
`Enter new UNIX username: kt`
`New password:`
`Retype new password:`
`passwd: password updated successfully`
`Installation successful!`
`kt@oyj:~$ cat /etc/os-release`
`PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"`
`NAME="Debian GNU/Linux"`
`VERSION_ID="12"`
`VERSION="12 (bookworm)"`
`VERSION_CODENAME=bookworm`
`ID=debian`
`HOME_URL="https://www.debian.org/"`
`SUPPORT_URL="https://www.debian.org/support"`
`BUG_REPORT_URL="https://bugs.debian.org/"`
`kt@oyj:~$`



`![image](https://github.com/user-attachments/assets/adc42c71-b67c-419c-a41b-7340de9290dd)`

`![image](https://github.com/user-attachments/assets/fe2776be-e27d-4b03-9532-56c596f3fb50)`


`kt@oyj:~$ sudo -i`
`root@oyj:~# apt update`


`root@oyj:~# apt install -y ansible`

`Reading package lists... Done`

`[root@oyj](mailto:root@oyj):~#`
`root@oyj:~# ansible --version`
`ansible [core 2.14.3]`
  `config file = None`
  `configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']`
  `ansible python module location = /usr/lib/python3/dist-packages/ansible`
  `ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections`
  `executable location = /usr/bin/ansible`
  `python version = 3.11.2 (main, May  2 2024, 11:59:08) [GCC 12.2.0] (/usr/bin/python3)`
  `jinja version = 3.1.2`
  `libyaml = True`

`kt@oyj:~$ ansible --version`
`ansible [core 2.14.3]`
  `config file = None`
  `configured module search path = ['/home/kt/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']`
  `ansible python module location = /usr/lib/python3/dist-packages/ansible`
  `ansible collection location = /home/kt/.ansible/collections:/usr/share/ansible/collections`
  `executable location = /usr/bin/ansible`
  `python version = 3.11.2 (main, May  2 2024, 11:59:08) [GCC 12.2.0] (/usr/bin/python3)`
  `jinja version = 3.1.2`
  `libyaml = True`
`[kt@oyj](mailto:kt@oyj):~$`

`* 파워쉘 실행후 배포판 선택 방법`
`![image](https://github.com/user-attachments/assets/d8b790c8-67b7-4cf2-a07b-d2f46e29fa8a)`


`<html>`
`<head>`
	
	`<title></title>`
	`<meta name="generator" content="LibreOffice 7.6.7.2 (Windows)"/>`
	`<style type="text/css">`
		`@page { size: 21cm 29.7cm; margin: 2cm }`
		`td p { color: #000000; text-align: left; orphans: 0; widows: 0; margin-bottom: 0cm; direction: ltr; background: transparent }`
		`td p.western { font-family: "바탕", serif; font-size: 12pt; so-language: en-US }`
		`td p.cjk { font-family: "맑은 고딕"; font-size: 12pt; so-language: ko-KR }`
		`td p.ctl { font-family: "Lucida Sans"; font-size: 12pt; so-language: hi-IN }`
		`p { color: #000000; line-height: 115%; text-align: left; orphans: 2; widows: 2; margin-bottom: 0.25cm; direction: ltr; background: transparent }`
		`p.western { font-family: "바탕", serif; font-size: 12pt; so-language: en-US }`
		`p.cjk { font-family: "맑은 고딕"; font-size: 12pt; so-language: ko-KR }`
		`p.ctl { font-family: "Lucida Sans"; font-size: 12pt; so-language: hi-IN }`
		`a:link { color: #000080; text-decoration: underline }`
		`a:visited { color: #800000; text-decoration: underline }`
	`</style>`
`</head>`
`<body lang="ko-KR" text="#000000" link="#000080" vlink="#800000" dir="ltr">`

`* aws 연결 			확인을 위한  curl 			설치. 			 			 			  			 			kt@oyj:~$ 			sudo apt install curl -y 			  			 			….. 			…...`
`--`
`kt@oyj:~$ sudo apt 			install unzip -y 			Reading 			package lists... Done 			Building 			dependency tree... Done 			Reading 			state information... Done 			Suggested 			packages: 			  zip 			The 			following NEW packages will be installed: 			  unzip 			0 			upgraded, 1 newly installed, 0 to remove and 30 not upgraded. 			Need 			to get 166 kB of archives. 			After 			this operation, 388 kB of additional disk space will be used. 			Get:1 			http://deb.debian.org/debian bookworm/main amd64 unzip amd64 			6.0-28 [166 kB] 			Fetched 			166 kB in 1s (310 kB/s) 			Selecting 			previously unselected package unzip. 			(Reading 			database ... 35248 files and directories currently installed.) 			Preparing 			to unpack .../unzip_6.0-28_amd64.deb ... 			Unpacking 			unzip (6.0-28) ... 			Setting 			up unzip (6.0-28) ...`
`kt@oyj:~$ curl 			"https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" 			-o "awscliv2.zip" 			unzip 			awscliv2.zip 			sudo 			./aws/install 			  			 			kt@oyj:~$ 			aws --version 			aws-cli/2.17.21 			Python/3.11.9 Linux/5.15.90.1-microsoft-standard-WSL2 			exe/x86_64.debian.12 			kt@oyj:~$ 			  			 			kt 			aws 환경 설정 및 ansible 			setup for aws 			okta 			login(ktcorp.okta.com) 			  			 			   			 			  			 			  			 			  			 			  			 			  			 			  			 			  			 			  			 			  			 			 => 			모바일 인증후 kt 			aws console 접근`


`</body>`
`</html>�`





 `* aws cli 명령어 테스트(인증되었는지 확인)`


`* ansilbe로 인스턴스 생성하기.`

`kt@oyj:/mnt/c/Users/SDH$ mkdir ec2-run`
`kt@oyj:/mnt/c/Users/SDH$ cd ec2-run/`
`kt@oyj:/mnt/c/Users/SDH/ec2-run$ vi start-vas-instances.sh`
`kt@oyj:/mnt/c/Users/SDH/ec2-run$`


`*boto3 설치해야 인증이 됨.`
`kt@oyj:/mnt/c/Users/SDH/ec2-run$ sudo apt install python3-boto3`
`Reading package lists... Done`
`Building dependency tree... Done`
`Reading state information... Done`
`The following additional packages will be installed:`
  `python3-botocore python3-dateutil python3-s3transfer`
`The following NEW packages will be installed:`
  `python3-boto3 python3-botocore python3-dateutil python3-s3transfer`
`0 upgraded, 4 newly installed, 0 to remove and 30 not upgraded.`
`Need to get 5,820 kB of archives.`
`After this operation, 82.7 MB of additional disk space will be used.`
`Do you want to continue? [Y/n]`



`kt@oyj:/mnt/c/Users/SDH/ec2-run$ vi start-vas-instances.yaml`
`kt@oyj:/mnt/c/Users/SDH/ec2-run$ ansible-playbook -i hosts start-vas-instances.yaml`

`PLAY [provision aws ec2 instances for vas cluster -바스 클러스터용 ec2 프로비저닝] **************************************************************`

`TASK [start specific number of multiple instances] **********************************************************************************************`
`changed: [localhost] => (item={'hname': 'master1', 'ip': '10.71.164.200'})`


`![image](https://github.com/user-attachments/assets/101caae8-8a1c-408c-b6fa-5919163606f5)`



`![image](https://github.com/user-attachments/assets/c6e7ae31-e23a-46e4-8aee-f0a3f94ed53d)`



`kt@oyj:/mnt/c/Users/SDH/ec2-run$ cat start-vas-instances.yaml`
`---`
`- name: provision aws ec2 instances for vas cluster -바스 클러스터용 ec2 프로비저닝`
  `hosts: local`
  `connection: local`
  `gather_facts: False`
  `vars:`

  `tasks:`
     `- name: start specific number of multiple instances`
       `amazon.aws.ec2_instance:`
         `#instance_type: t3.small`
         `instance_type: c6i.4xlarge`
         `launch_template:`
           `name: "create-ec2-rocky8-golden-image"`
           `version: 13`
             `#vpc_subnet_id: subnet-070005fc17a34f947`
         `vpc_subnet_id: subnet-0232d78b686e2d657`
         `volumes:`
           `- device_name: /dev/sda1`
             `ebs:`
               `volume_size: 300`
               `delete_on_termination: true`
               `volume_type: gp3`
         `region: ap-northeast-2`
         `profile: test`
         `network:`
           `assign_public_ip: false`
           `security_groups: ["sg-037be9a58e9800cc5","sg-02c26a473394a64eb"]`
           `private_ip_address: "{{ item.ip }}"`

         `state: present`
         `tags:`
           `tst: tst`
           `Name: "{{ item.hname }}"`
       `with_items:`
         `- { hname: master1, ip: 10.71.164.150 }`
         `- { hname: master2, ip: 10.71.164.151 }`
         `- { hname: master3, ip: 10.71.164.152 }`
         `- { hname: worker1, ip: 10.71.164.153 }`
         `- { hname: worker2, ip: 10.71.164.154 }`
         `- { hname: worker3, ip: 10.71.164.155 }`
         `- { hname: worker4, ip: 10.71.164.156 }`
         `- { hname: worker5, ip: 10.71.164.157 }`
         `- { hname: worker6, ip: 10.71.164.158 }`
         `- { hname: worker7, ip: 10.71.164.159 }`
         `- { hname: db1, ip: 10.71.164.160 }`
         `- { hname: db2, ip: 10.71.164.161 }`