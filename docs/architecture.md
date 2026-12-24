# 참조 아키텍처 도식

아래 다이어그램은 AWS 기반 웹 서비스의 참조 아키텍처를 나타냅니다.

- Route 53: 사용자 DNS 조회 처리
- CloudFront와 S3: 정적 파일 전송
- ALB: 퍼블릭 서브넷에서 HTTPS 요청 수신 및 웹 서버로 전달
- EC2 웹 서버 A·B: 프라이빗 서브넷에서 애플리케이션 요청 처리
- RDS 주 DB와 대기 DB: 주 DB 읽기·쓰기 및 대기 DB 동기 복제

```mermaid
flowchart LR
    User["사용자"]
    R53["Route 53<br/>DNS 서비스"]
    CF["CloudFront<br/>CDN"]
    S3[("S3 버킷<br/>정적 파일")]

    subgraph VPC["AWS VPC"]
        direction LR

        subgraph Public["퍼블릭 서브넷"]
            ALB["Application Load Balancer<br/>HTTPS"]
        end

        subgraph Private["프라이빗 서브넷"]
            direction TB
            EC2A["EC2 웹 서버 A"]
            EC2B["EC2 웹 서버 B"]
        end

        subgraph DBSubnet["DB 프라이빗 서브넷"]
            direction TB
            Primary[("RDS 주 DB")]
            Standby[("RDS 대기 DB")]
        end
    end

    User -->|"DNS 조회"| R53
    User -->|"정적 콘텐츠 요청"| CF
    CF -->|"정적 파일 조회"| S3
    User -->|"HTTPS 요청"| ALB
    ALB -->|"HTTPS 요청 전달"| EC2A
    ALB -->|"HTTPS 요청 전달"| EC2B
    EC2A -->|"읽기·쓰기"| Primary
    EC2B -->|"읽기·쓰기"| Primary
    Primary -.->|"동기 복제"| Standby
```
