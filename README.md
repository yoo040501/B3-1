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

## 10. 리소스 명명 및 태그 정책

### 명명 규칙

실습에서 생성한 리소스는 `mission-리소스유형` 형식으로 명명하여 다른 AWS 리소스와 구분했다.

| 리소스 | 실제 이름 |
|---|---|
| VPC | mission-vpc |
| Subnet | mission-public-subnet |
| Internet Gateway | mission-igw |
| Route Table | mission-public-rt |
| Security Group | mission-web-sg |
| EC2 | mission-web-server |

### 태그 정책

향후 리소스 관리 자동화를 위해 다음 태그를 적용하는 기준을 수립했다.

| Key | Value | 용도 |
|---|---|---|
| Project | aws-cloud-mission | 프로젝트 식별 |
| Environment | dev | 개발 환경 구분 |
| ManagedBy | manual | 관리 방식 식별 |

위 태그는 향후 적용할 관리 기준이며, 이번 실습에서 실제로 부여했는지는 별도 확인이 필요하다.

## 11. 보안 및 공개 포트 위험 분석

### 0.0.0.0/0의 위험성

`0.0.0.0/0`은 모든 IPv4 주소에서의 접근을 허용한다.

HTTP 80번 포트는 외부 웹 서비스 제공을 위해 공개했지만, 불특정 사용자에게 노출되므로 취약한 웹 애플리케이션이 배포되면 공격 표면이 넓어질 수 있다.

반면 SSH 22번 포트는 관리자 공인 IP만 허용하여 불필요한 접근을 제한했다.

### 대안

- SSH 접근 IP를 `/32`로 제한한다.
- 운영 환경에서는 VPN 또는 AWS Systems Manager Session Manager를 검토한다.
- 필요 시 Bastion Host를 통해 관리 접속 경로를 분리한다.
- 실제 서비스 운영 시 HTTPS 적용을 고려한다.

## 12. 외부 접속 장애 점검 순서

웹 서버에 접속할 수 없는 경우 다음 순서로 확인한다.

1. **Route Table:** `0.0.0.0/0 → Internet Gateway` 경로가 존재하는가?
2. **Security Group:** HTTP TCP 80번 인바운드가 허용되어 있는가?
3. **Public IP:** EC2에 유효한 퍼블릭 IPv4 주소가 할당되어 있는가?
4. **EC2 상태:** 인스턴스가 Running 상태이고 상태 검사를 통과했는가?
5. **Nginx 상태:** `systemctl status nginx` 결과가 active인가?
6. **내부 요청:** `curl -I http://localhost`가 HTTP 200을 반환하는가?
7. **외부 요청:** 브라우저에서 HTTP 접속이 가능한가?

외부 통신을 위해 Internet Gateway를 사용했으며, 이번 환경에는 NAT Gateway가 필요하지 않았다. NAT Gateway는 주로 프라이빗 서브넷의 리소스가 외부로 나가는 통신을 제공할 때 사용한다.

## 13. 서비스 확장 및 비용 관리

### 성능 병목 확인

EC2 인스턴스의 CPU 사용률, 메모리 사용량, 네트워크 트래픽 및 Nginx 응답 시간을 모니터링하여 병목을 분석할 수 있다.

### 확장 방안

트래픽 증가 시 EC2 인스턴스를 여러 대로 확장하고 Application Load Balancer(ALB)를 통해 HTTP 요청을 분산하는 방식을 고려한다.

다만 ALB는 별도의 요금이 발생하고 여러 가용 영역의 네트워크 구성이 필요할 수 있으므로, 이번 단일 EC2 실습에는 적용하지 않았다.

### 비용 관리

- AWS Billing Dashboard에서 월별 사용 요금을 확인한다.
- AWS Budgets에서 예산 알림을 설정한다.
- EC2, EBS, 퍼블릭 IPv4, ALB 등 과금 항목을 구분하여 추적한다.
- 실습 종료 후 불필요한 리소스를 삭제한다.
- 비용 데이터 반영 지연을 고려하여 삭제 이후에도 과금 내역을 재확인한다.