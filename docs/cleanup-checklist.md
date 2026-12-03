# AWS 리소스 정리 체크리스트

## 1. 정리 목적

AWS 웹 서버 구축 실습을 완료한 후 불필요한 리소스를 삭제하여 추가 과금을 방지한다.

- AWS 계정: Fresh Deploy
- 리전: ap-northeast-2 (서울)
- 정리 대상: AWS 웹 서버 구축 실습 리소스

## 2. 리소스 정리 목록

> 아래 항목은 실제 삭제를 확인한 후에만 체크한다.

- [x] EC2 인스턴스 `mission-web-server` 종료(Terminate) 확인
- [x] EBS 볼륨 삭제 확인
- [x] Elastic IP 할당 여부 확인 및 해제
- [x] Security Group `mission-web-sg` 삭제
- [x] Route Table `mission-public-rt` 연결 해제 및 삭제
- [x] Internet Gateway `mission-igw` 분리 및 삭제
- [x] Public Subnet `mission-public-subnet` 삭제
- [x] VPC `mission-vpc` 삭제
- [x] NAT Gateway 생성 여부 확인 (생성했다면 삭제)
- [x] Load Balancer 생성 여부 확인 (생성했다면 삭제)
- [x] RDS 생성 여부 확인 (생성했다면 삭제)
- [x] 미사용 EBS 스냅샷 및 추가 볼륨 확인
- [x] AWS Billing Dashboard에서 비용 확인

## 3. 리소스 삭제 순서

1. EC2 인스턴스를 종료(Terminate)한다.
2. EC2가 종료된 후 EBS 볼륨과 Elastic IP를 확인한다.
3. Route Table의 명시적 Subnet 연결을 해제한다.
4. 사용자 생성 Security Group을 삭제한다.
5. 사용자 생성 Route Table을 삭제한다.
6. Public Subnet을 삭제한다.
7. Internet Gateway를 VPC에서 분리(Detach)하고 삭제한다.
8. VPC를 삭제한다.
9. 추가로 생성한 과금 대상 리소스가 없는지 확인한다.

## 4. 정리 결과

- 정리 완료 날짜: 2026-12-02
- EC2: Terminated
- VPC, Subnet, IGW, Route Table, Security Group: 삭제 확인
- IAM 사용자 cody: 삭제 완료
- Billing: 이번 달 누적 비용 US$0.01 (확인 당시)

## 5. 과금 방지 관련 학습 내용

EC2 인스턴스를 중지하더라도 EBS 스토리지 비용은 발생할 수 있다.

퍼블릭 IPv4 주소도 사용 시간에 따라 요금이 발생할 수 있으므로, 실습 완료 후 인스턴스와 관련 네트워크 리소스를 함께 정리해야 한다.

리소스 삭제 후에는 해당 리전에서 실습 리소스가 남아 있지 않은지 확인하고 Billing Dashboard를 점검한다.