<div align="center">

### Cloud SA · SI · DevOps Engineer

# 아키텍처를 설계하고,<br>팀과 함께 결과를 만들어가는 사람

[![Portfolio](https://img.shields.io/badge/Portfolio-yjh--personal.cloud-c8a26e?style=for-the-badge)](https://yjh-personal.cloud)
[![TIMOA](https://img.shields.io/badge/Org-TIMOA--MAIN-24292f?style=for-the-badge&logo=github)](https://github.com/TIMOA-MAIN)

같은 서비스를 EC2 3-Tier → 컨테이너 · EKS → GitOps · 멀티클라우드 DR 3단계로 전환하며 팀장을 맡았고,<br>541.7 RPS 부하 중 WAS · WEB · DB · AZ 장애를 직접 주입해 모두 1분 안에 복구되고 데이터 손실이 없음을 확인했습니다.<br>온프레미스 GPU 서버에서는 Kubernetes 플랫폼을 직접 구축해 2개 개발팀 8명이 스스로 배포하는 환경으로 운영하고 있습니다.

</div>

---

## 핵심 역량

| 영역 | 내용 |
|---|---|
| **전환 · 현대화** | EC2 3-Tier → EKS → GitOps · 멀티클라우드 DR 3단계 설계 · 전환 |
| **IaC** | Terraform 12개 스택 · PR 승인 후에만 apply |
| **Container** | EKS Auto Mode 설계 · 온프레미스 K8s 구축 · 운영 중 (2026.06~) |
| **Observability** | Prometheus · Alertmanager 운영 · Grafana · CloudWatch 구성 |
| **CI/CD** | GitHub Actions · Argo CD GitOps · 자동 배포 269회 |
| **트러블슈팅** | 장애 주입 시 1분 내 복구 검증 · 26시간 중단 원인 규명 (NFS · 커널) |
| **보안** | 정적 자격 증명 0 · OIDC · IRSA · Pod Identity · Secrets Manager |

## 기술

| 영역 | 스택 |
|---|---|
| **AWS Compute · Network** | ![EC2](https://img.shields.io/badge/EC2-FF9900?logo=amazonec2&logoColor=white) ![ASG](https://img.shields.io/badge/ASG-FF9900) ![ALB · NLB](https://img.shields.io/badge/ALB_·_NLB-8C4FFF) ![EKS Auto Mode](https://img.shields.io/badge/EKS_Auto_Mode-FF9900?logo=amazoneks&logoColor=white) ![VPC](https://img.shields.io/badge/VPC-8C4FFF) ![Route 53](https://img.shields.io/badge/Route_53-8C4FFF?logo=amazonroute53&logoColor=white) |
| **AWS Data · Security** | ![RDS Multi-AZ](https://img.shields.io/badge/RDS_Multi--AZ-527FFF?logo=amazonrds&logoColor=white) ![RDS Proxy](https://img.shields.io/badge/RDS_Proxy-527FFF) ![S3](https://img.shields.io/badge/S3-569A31?logo=amazons3&logoColor=white) ![ECR](https://img.shields.io/badge/ECR-FF9900) ![IAM · IRSA](https://img.shields.io/badge/IAM_·_IRSA-DD344C) ![Secrets Manager](https://img.shields.io/badge/Secrets_Manager-DD344C) |
| **AWS Ops · IaC** | ![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?logo=amazoncloudwatch&logoColor=white) ![SSM](https://img.shields.io/badge/SSM-FF4F8B) ![AWS Backup](https://img.shields.io/badge/AWS_Backup-3F8624) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) |
| **Platform** | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white) ![Calico](https://img.shields.io/badge/Calico-FB8C00) ![MetalLB](https://img.shields.io/badge/MetalLB-1E6AA8) ![Gateway API](https://img.shields.io/badge/Gateway_API-Envoy-AC6199?logo=envoyproxy&logoColor=white) |
| **AI** | ![KServe](https://img.shields.io/badge/KServe-4A6FA5) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF) ![llm-d](https://img.shields.io/badge/llm--d-5A4FCF) |
| **Delivery** | ![ArgoCD (GitOps)](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) |
| **Observability** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C) ![GPU Operator](https://img.shields.io/badge/NVIDIA_GPU_Operator-DCGM_Exporter-76B900?logo=nvidia&logoColor=white) ![socket.io](https://img.shields.io/badge/자체_대시보드-socket.io-010101?logo=socketdotio&logoColor=white) |
| **Application** | ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Y.js](https://img.shields.io/badge/Y.js-30BCED) ![MediaSoup](https://img.shields.io/badge/MediaSoup-1A1A1A) ![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![MS SQL](https://img.shields.io/badge/MS_SQL-CC2927) |
| **Cert · Azure** | ![AWS SAA](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-232F3E?logo=amazonwebservices&logoColor=white) ![AZ-900](https://img.shields.io/badge/Azure-AZ--900-0078D4) ![AKS](https://img.shields.io/badge/AKS_·_ACR_·_Key_Vault-DR_구축_중-0078D4) |
| **Method** | `SSOT` `Contract` `HLD/LLD` `TDD/BDD` `ADR` `SLA` `RTO/RPO` |

## 프로젝트

### 1. AWS 3-Tier → EKS GitOps · 멀티클라우드 DR · 2026.10 – 2027.01
> 비트 클라우드 6기 AWS 3팀 · **6인 팀 팀장 (중간 · 최종) · 개인 단계 단독** · 같은 서비스를 3단계로 고도화 · 아키텍처 설계

전환 이유: 인스턴스 교체 7분 → Pod 단위 교체 · 수동 배포 · 리전 장애 → GitOps · DR

**① 중간 · EC2 3-Tier** (팀장 · 6인)
- VM 3-Tier 설계: 2개 AZ · 외부 ALB → WEB → 내부 ALB → WAS → RDS Multi-AZ
- IAM · 장애 전환 설계, k6 부하·장애 시험 직접 수행 (WAS · WEB · DB · AZ 순차 장애 주입)
- DB 장애 조치 뒤 커넥션 풀 고착 → 풀 수명 · liveness 헬스 체크 · ASG ELB 헬스 체크로 개선

**② 개인 · 컨테이너 · EKS 이전** (단독)
- PetClinic을 로컬 → Docker → kubeadm → EKS로 이전, 공통 시나리오 9종 전 단계 통과
- 서브넷 3계층 분리 · Gateway API 단일 진입점 · RDS Proxy로 DB 장애 조치 은닉

**③ 최종 · EKS GitOps · 멀티클라우드 DR** (팀장 · 6인)
- 전체 아키텍처(AWS Primary + Azure Pilot Light DR) 설계 · Route 53 → NLB → Envoy Gateway → WEB · WAS → RDS Multi-AZ · VPC Endpoint 8종
- Redis 세션으로 WAS 무상태화 · 워크로드(AZ a · b) / 모니터링(AZ c) NodePool 분리
- 앱 CI → `aws-3-deploy` → Argo CD GitOps 구축 (Actions는 클러스터 미접근)
- Terraform 12개 스택 · 브랜치 전략 · CODEOWNERS · plan → 승인 → apply 워크플로 수립
- Azure AKS DR (Pilot Light) 구축 완료 · 장애 감지 → 관리자 승인 후 전환 · 모니터링 스택은 팀 공동 구축

**성과**
- **안정성** · 541.7 RPS 부하 중 WAS · WEB · DB · AZ 장애 모두 **1분 안에 자동 복구** · RPO **0** · p95 **256ms**
- **안정성** · 장애 시험 실패율 **54.2% → 1.23%** · EKS 롤링 업데이트 · 노드 drain 중 요청 실패 **0건**
- **보안** · 저장소 내 자격 증명 **0**: CI는 GitHub OIDC · Pod는 Pod Identity · DB 비밀은 관리형 Secret 90일 교체
- **운영 우수성** · CI/CD · GitOps · 모니터링 **구축 완료** · 인프라 변경은 **PR 승인 경로로만** (콘솔 수정 금지)

[`kdt-6-aws-3`](https://github.com/kdt-6-aws-3) (중간 · 개인 단계, 7 저장소) · [`aws-3-final-project`](https://github.com/aws-3-final-project) (최종, 4 저장소)

### 2. GPU 기반 Kubernetes 플랫폼 구축·운영 · 2026.06 – 현재 (운영 중)
> 대학혁신지원사업 **(현행 사업)** · **인프라 총괄 (Admin, 1인)** · 128 thread · 512 GB · L40S ×4 · AI 문서작성 RAG 시스템, API 가상 키 발급 시스템이 운영되는 GPU 클러스터

2개 개발팀이 인프라 담당자 없이 스스로 배포하는 셀프서비스 플랫폼이 목표 · 단일 랙 제약으로 1단계 단일 노드 PoC를 1주 안에 구축, 멀티 노드 HA는 2단계로 설계

- **클러스터 구축** · kubeadm · Calico · MetalLB L2 기반 단일 노드 클러스터, Envoy Gateway 공용 Gateway로 진입점 단일화, KServe + vLLM GPU 서빙
- **CI/CD · GitOps** · DinD(privileged) 빌드를 Jenkins + Kaniko 팀별 빌드로 전환, CI는 이미지 태그만 커밋 · 배포는 ArgoCD 동기화로 일원화
- **권한 · 운영** · 네임스페이스 단위 RBAC를 Terraform으로 코드화 (import 후 plan 차이 0건), 운영 콘솔 k8s-monitoring-web 1인 개발 (React · socket.io)
- **장애 대응** · 자동 업데이트발 전체 중단(26시간) 원인을 NFS 커널 메모리 단편화로 규명 → 자동 업데이트 중지 · 커널 고정 · 멀티 노드 전환 계획
- **AWS 대응** · MetalLB → NLB · Gitea → ECR · RBAC → IAM · IRSA · NFS → EBS · RDS Multi-AZ, 단일 NFS 장애 교훈을 Multi-AZ · 모니터링 NodePool 분리에 반영

**성과**
- 8명 셀프서비스 배포 · 10주간 자동 배포 **269회** · 성공률 **93%** · push → 배포 중앙값 **38초**
- CI 실패율 **13.0% → 2.2%** · GPU 드라이버 재시작 **219회 → 0회**
- 빌드 캐시 디스크 **248 GB → 0** · 빌드 요약 API **55초 → 5초**
- 전체 중단 장애 데이터 손실 **0** · GPU 지표 수집 **0장 → 4장**

[`deploy-infra`](https://github.com/milk024/deploy-infra) · [`k8s-terraform-role`](https://github.com/milk024/k8s-terraform-role) · [`k8s-manager`](https://github.com/milk024/k8s-manager) · [`k8s-monitoring-web`](https://github.com/milk024/k8s-monitoring-web) · [`admin-manager`](https://github.com/milk024/admin-manager) · [`deploy-rag`](https://github.com/milk024/deploy-rag) · [`deploy-vkey`](https://github.com/milk024/deploy-vkey)

### 3. CMYK Grayspot Detection System · 2026.03 – 2026.06
> HP 산학협력 · **R2 Model & Training · SA** · 6인 다국적 팀 (외국인 3 · 한국인 3) · CMYK 인쇄물의 Grayspot 결함을 C/M/Y/K 채널별 Level 0–5로 분류하는 AI 탐지 시스템

- **모델 · 학습** · SimCLR 대조 학습 기반 backbone 사전학습을 PyTorch로 전담 구현 → backbone 고정 후 분류 헤드로 지도 학습 전이 (Swing Architecture), 채널별 라벨 경계를 F1 결과로 재검토하는 피드백 구조 설계
- **설계 체계** · 모든 파라미터 · 경로를 config 단일 원천(SSOT)으로 통합 · Fail-Fast 검증, PRD → SSOT → Contract → BDD → TDD → Code 문서 연쇄 체계 정립

**성과**
- 4채널 평균 테스트 정확도 **80.32%** (M 86.81 · C 83.40 · K 76.60 · Y 74.47)
- 설계 문서 **46건**을 하나의 흐름으로 연결해 설계 – 테스트 추적성 회복
- Contract로 팀 전체 경계 조건 불일치 제거, HLD/LLD로 온보딩 시간 단축

### 4. T.I.M.O.A 실시간 코딩 협업 플랫폼 · 2025.06 – 2025.12
> 우송 비트 고급 과정 · **Team Leader · SA · SI** · 5인 팀 → 고도화 4인 · 직접 담당: Proxy · Document · Code · Voice 서버

VS Live Share · Discord · Notion · Trello 기능을 하나로 묶은 실시간 협업 데스크탑 앱 (Electron · React) · 코드 · 문서 동시 편집, 음성 통화, 채팅, WBS · 칸반 대시보드를 7개 서버로 분리한 MSA 지향 구조

- **아키텍처** · Node.js Reverse Proxy 직접 구현 (헬스체크로 장애 서버 자동 제외 · 복구 시 재편입), 요청 REST · 알림 SSE · 동시 편집 WebSocket(Y.js) · 음성 WebRTC로 통신 분리
- **기술 결정** · OT 대신 CRDT(Y.js), P2P 대신 MediaSoup SFU, 문서 서버 Spring Boot + STOMP → Node.js + Y.js, 코드 에디터 Monaco + 자체 LSP → Eclipse Theia
- **데이터 · 연동** · 채팅 파일 Base64 + MS SQL → S3 (DB에는 객체 URL만), Notion API 제약 확인 후 Notionblock.js 내부 구현으로 전환
- **팀 리딩** · 서버 간 Contract 사전 정의로 병렬 개발, 기술 결정 15건을 ADR로 기록 · As-Is / To-Be 문서로 미완 항목(공유 DB · 컨테이너화) 명시

**성과**
- 동시 편집 **100명** · 음성 통화 동시 접속 **50명** 목표의 실시간 협업 구조 설계
- 통신 스택을 **REST · SSE · WebSocket · WebRTC 4가지**로 정리 (STOMP 제거)
- 13개 저장소 Organization 운영, 5인 → 4인 고도화까지 리딩

[`TIMOA-MAIN`](https://github.com/TIMOA-MAIN) · 13 저장소 · ADR 15건

## 자격

- **2026.03** · Microsoft Azure Fundamentals (AZ-900)
- **2026.09** · AWS Certified Solutions Architect – Associate

## 이력

- **우송대학교** AI·빅데이터학과 · 2021.03 – 2027.08 (졸업 예정)
- **우송비트 고급 과정 41기** · 비트교육센터 · 2025.03 – 2025.08 (수료)
- **비트 클라우드 6기** · 베스핀글로벌 · 2026.07 – 2027.01 (수료)

---

<div align="center">

**자세한 내용은 → [yjh-personal.cloud](https://yjh-personal.cloud)**

</div>
