# AWS VPC 생성 권한 오류 트러블슈팅

## 1. 문제 상황

AWS 서울 리전(`ap-northeast-2`)에서 VPC를 생성하려고 했으나 다음과 같은 오류가 발생했다.

```text
You are not authorized to perform this operation.
ec2:CreateVpc
with an explicit deny in a service control policy
```

## 2. 원인 가설

- IAM 사용자 또는 Role에 VPC 생성 권한이 없는 경우
- AWS Organizations의 SCP(Service Control Policy)에서 서울 리전 사용을 제한하는 경우

## 3. 원인 검증

AWS Organizations의 서비스 제어 정책을 확인했다.

`AdvancedModeRegionRestrictionSecurityControlPolicy` 정책에서 `RegionFloor` 항목을 확인한 결과, 허용 리전 목록에 서울 리전(`ap-northeast-2`)이 포함되지 않은 것을 발견했다.

## 4. 해결 방법

관리 계정에서 해당 SCP의 리전 제한 조건을 검토한 후 허용 목록에 `ap-northeast-2`를 추가했다.

기존 다른 리전 설정은 유지했다.

## 5. 해결 결과

정책 수정 후 Fresh Deploy 계정에서 서울 리전으로 VPC 생성을 다시 시도했다.

그 결과 `mission-vpc` 생성에 성공했으며, 이후 Public Subnet, Internet Gateway, Route Table, EC2 인스턴스까지 구성할 수 있었다.

외부 브라우저에서도 Nginx 웹페이지가 정상적으로 표시되는 것을 확인했다.

## 6. 재발 방지

- 새로운 리전에서 AWS 리소스를 생성하기 전에 SCP 리전 제한을 확인한다.
- IAM 권한과 AWS Organizations SCP를 구분하여 검토한다.
- 권한 오류 발생 시 오류 메시지의 정책 ARN과 작업 이름을 확인한다.
- 조직 전체에 영향을 주는 정책을 수정하기 전에 적용 대상과 변경 범위를 검토한다.

## 7. 학습 내용

IAM 정책에서 작업을 허용하더라도 AWS Organizations의 SCP에서 명시적으로 거부하면 해당 작업은 실행할 수 없다.

따라서 AWS 권한 오류를 해결할 때는 IAM 정책뿐 아니라 조직 수준의 SCP도 함께 확인해야 한다.