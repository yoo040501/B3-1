# AWS 웹 서버 구축 프로젝트

## 1. 프로젝트 소개

AWS 클라우드 환경에서 VPC 네트워크를 직접 구성하고, EC2 인스턴스에 Nginx 웹 서버를 배포한 프로젝트입니다.

Internet Gateway, Route Table, Security Group을 설정하여 외부 인터넷에서 웹사이트에 접속할 수 있도록 구성했습니다.

또한 IAM 최소권한 정책을 생성하고 AWS Organizations의 SCP 권한 오류를 해결하는 과정을 수행했습니다.

## 2. 개발 환경

| 항목 | 내용 |
|---|---|
| Cloud | AWS |
| Region | ap-northeast-2 (서울) |
| Instance | EC2 t3.micro |
| OS | Ubuntu Linux |
| Web Server | Nginx |
| Network | VPC, Public Subnet, Internet Gateway |
| Security | Security Group, IAM, SCP |

## 3. AWS 네트워크 구성

| 리소스 | 설정 |
|---|---|
| VPC | mission-vpc (10.0.0.0/16) |
| Subnet | mission-public-subnet (10.0.1.0/24) |
| Internet Gateway | mission-igw |
| Route Table | mission-public-rt |
| EC2 | mission-web-server |
| Security Group | mission-web-sg |

### 아키텍처

![AWS 아키텍처](docs/architecture.png)

### 라우팅 설정

- `10.0.0.0/16 → local`
- `0.0.0.0/0 → Internet Gateway`

![VPC 라우팅 설정](docs/vpc-routing.png)

## 4. 웹 서버 배포

EC2 인스턴스에 SSH로 접속한 뒤 Nginx를 설치했습니다.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

다음 명령으로 간단한 웹페이지를 배포했습니다.

```bash
echo '<h1>Hello AWS Cloud!</h1>' | sudo tee /var/www/html/index.html
```

웹 서버 내부에서 `curl http://localhost` 명령으로 동작 여부를 확인할 수 있습니다.

## 5. 외부 접속 검증

**검증 방식: A — 브라우저 접속**

- 접속 URL(검증 당시): http://13.125.147.178
- HTTP 포트: 80
- 응답 화면: `Hello AWS Cloud!`
- 검증 결과: 정상 접속 성공

![외부 접속 성공](docs/access-success.png)

퍼블릭 IP는 EC2 중지 후 재시작하면 변경될 수 있으므로 위 주소는 검증 당시 주소입니다.

## 6. 보안 설정

### Security Group

| 유형 | 포트 | 접근 범위 |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | 개인 공인 IP/32 |

HTTP는 외부 사용자에게 허용하고, SSH는 관리자 IP에서만 접근하도록 제한했습니다.

### IAM 최소권한 검증

- IAM 사용자: `cody`
- 정책: `mission-ec2-policy`
- EC2/VPC 관련 작업을 허용하도록 사용자 지정 정책 구성
- S3 버킷 생성 및 IAM 사용자 생성 권한 제외
- 기존 EC2 조회 및 시작·중지 실제 검증 완료
- 생성·삭제 권한은 IAM Policy Simulator로 검증

**허용 권한 검증**

![IAM 허용 결과](docs/iam-policy-allowed.png)

**거부 권한 검증**

![IAM 거부 결과](docs/iam-policy-denied.png)

## 7. 트러블슈팅

서울 리전에서 VPC 생성 시 AWS Organizations SCP에 의해 `ec2:CreateVpc` 작업이 거부되는 문제가 발생했습니다.

SCP의 리전 제한 조건을 확인하고 서울 리전을 허용 목록에 추가하여 해결했습니다.

상세 내용: [트러블슈팅 보고서](docs/troubleshooting.md)

## 8. 리소스 정리

실습 종료 후 다음 리소스의 삭제 여부를 확인합니다.

- EC2 인스턴스
- EBS 볼륨
- Elastic IP (사용한 경우)
- Internet Gateway
- Route Table 및 Subnet
- Security Group
- VPC

상세 내용: [리소스 정리 체크리스트](docs/cleanup-checklist.md)

## 9. 학습 결과

- AWS VPC 및 Public Subnet의 역할 이해
- Internet Gateway와 Route Table을 이용한 외부 네트워크 연결
- EC2 인스턴스 생성 및 Nginx 웹 서버 배포
- Security Group을 이용한 포트별 접근 제어
- IAM 최소권한 정책 설계 및 검증
- SCP 권한 오류 분석 및 해결
- 클라우드 리소스 정리 및 비용 관리