<div align="center">

### Cloud SA · SI · DevOps Engineer

# 아키텍처를 설계하고,<br>팀과 함께 결과를 만들어가는 사람

[![Portfolio](https://img.shields.io/badge/Portfolio-yjh--personal.cloud-c8a26e?style=for-the-badge)](https://yjh-personal.cloud)
[![TIMOA](https://img.shields.io/badge/Org-TIMOA--MAIN-24292f?style=for-the-badge&logo=github)](https://github.com/TIMOA-MAIN)

AWS 위에서 같은 서비스를 EC2 3-Tier → EKS → GitOps · 멀티클라우드 DR로 고도화하며 장애를 직접 주입해 복구 구조를 검증했고,<br>온프레미스 GPU 서버에서는 Kubernetes 플랫폼을 직접 구축해 2개 개발팀 8명이 스스로 배포하는 환경으로 운영하고 있습니다.

</div>

---

## 기술

| 영역 | 스택 |
|---|---|
| **AWS Compute · Network** | ![EC2](https://img.shields.io/badge/EC2-FF9900?logo=amazonec2&logoColor=white) ![ASG](https://img.shields.io/badge/ASG-FF9900) ![ALB · NLB](https://img.shields.io/badge/ALB_·_NLB-8C4FFF) ![EKS Auto Mode](https://img.shields.io/badge/EKS_Auto_Mode-FF9900?logo=amazoneks&logoColor=white) ![VPC](https://img.shields.io/badge/VPC-8C4FFF) ![Route 53](https://img.shields.io/badge/Route_53-8C4FFF?logo=amazonroute53&logoColor=white) |
| **AWS Data · Security** | ![RDS Multi-AZ](https://img.shields.io/badge/RDS_Multi--AZ-527FFF?logo=amazonrds&logoColor=white) ![RDS Proxy](https://img.shields.io/badge/RDS_Proxy-527FFF) ![S3](https://img.shields.io/badge/S3-569A31?logo=amazons3&logoColor=white) ![ECR](https://img.shields.io/badge/ECR-FF9900) ![IAM · IRSA](https://img.shields.io/badge/IAM_·_IRSA-DD344C) ![Secrets Manager](https://img.shields.io/badge/Secrets_Manager-DD344C) |
| **AWS Ops · IaC** | ![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?logo=amazoncloudwatch&logoColor=white) ![SSM](https://img.shields.io/badge/SSM-FF4F8B) ![AWS Backup](https://img.shields.io/badge/AWS_Backup-3F8624) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) |
| **Platform** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white) ![Calico](https://img.shields.io/badge/Calico-FB8C00) ![MetalLB](https://img.shields.io/badge/MetalLB-1E6AA8) ![Gateway API](https://img.shields.io/badge/Gateway_API-Envoy-AC6199?logo=envoyproxy&logoColor=white) ![KServe](https://img.shields.io/badge/KServe-4A6FA5) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF) ![llm-d](https://img.shields.io/badge/llm--d-5A4FCF) |
| **Delivery** | ![ArgoCD (GitOps)](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) |
| **Observability** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C) ![GPU Operator](https://img.shields.io/badge/NVIDIA_GPU_Operator-DCGM_Exporter-76B900?logo=nvidia&logoColor=white) ![socket.io](https://img.shields.io/badge/자체_대시보드-socket.io-010101?logo=socketdotio&logoColor=white) |
| **Application** | ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Y.js](https://img.shields.io/badge/Y.js-30BCED) ![MediaSoup](https://img.shields.io/badge/MediaSoup-1A1A1A) ![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![MS SQL](https://img.shields.io/badge/MS_SQL-CC2927) |
| **Cert · Azure** | ![AWS SAA](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-232F3E?logo=amazonwebservices&logoColor=white) ![AZ-900](https://img.shields.io/badge/Azure-AZ--900-0078D4) ![AKS](https://img.shields.io/badge/AKS_·_ACR_·_Key_Vault-DR_구축_중-0078D4) |
| **Method** | `SSOT` `Contract` `HLD/LLD` `TDD/BDD` `ADR` `SLA` `RTO/RPO` |

## 프로젝트

### AWS EC2 3-Tier에서 EKS GitOps · 멀티클라우드 DR까지 · 2026.10 – 진행 중
> 비트 클라우드 6기 AWS 3팀 · 같은 서비스를 EC2 → 컨테이너 → Kubernetes → EKS + Azure DR로 세 단계에 걸쳐 고도화 · **팀장 · 아키텍처 · GitOps**

- **① 중간 (팀)** VM 기반 3-Tier 설계 — 2개 AZ · 외부 ALB → WEB → 내부 ALB → WAS → RDS Multi-AZ · 피크 **541.7 RPS** 유지 중 WAS·WEB·DB·AZ 장애 순차 주입 시험 직접 수행 — p95 256ms · RPO 0 · 실패율 **54.2% → 1.23%** 개선
- **② 개인** 아키텍처 · 구축 1인 — 서브넷 public · EKS · RDS 분리, Gateway API 단일 진입점, RDS Proxy로 DB 장애 조치를 앱에서 숨김 · 로컬 → Docker → kubeadm → EKS Auto Mode 4단계 이전, 같은 S1–S9 시나리오로 모두 통과 · ADR 24건 · 트러블슈팅 23건
- **③ 최종 (팀)** 전체 아키텍처 설계 (GitOps 기반 AWS Primary + Azure Pilot Light) · Route 53 → NLB → Envoy Gateway → WEB · WAS → RDS Multi-AZ
  - CI/CD · GitOps 구축 완료: web · was CI (테스트 · Trivy · GHCR → ECR · ACR, OIDC) → `aws-3-deploy` image.tag 커밋 → ArgoCD App of Apps · sync-wave
  - 네트워크: app 서브넷 3 AZ (/20) · DB 서브넷 분리 · Interface Endpoint 8종 (ECR · STS · EKS Auth · Logs · SSM 등)으로 NAT 경유 최소화
  - Redis (Spring Session)로 WAS 무상태화 · External Secrets · NodePool 분리 (워크로드 AZ a · b, 모니터링 AZ c)
  - 모니터링 (팀): kube-prometheus-stack (Prometheus · Grafana · Alertmanager → Slack) · Fluent Bit → Loki (S3)
  - Terraform AWS · Azure 6개 스택 state 분리, PR plan → 승인 → Actions apply · 브랜치 전략 · CODEOWNERS 직접 수립
  - Azure AKS DR (Pilot Light) 구축 중, RTO/RPO는 목표로 설계
- **단계 전환 이유**
  - ① → ②: 인스턴스 교체 후 정상화 약 7분 (AMI 기동 + JVM 워밍업) → 배포 · 교체 단위를 Pod로 축소
  - ② → ③: 수동 `helm upgrade` · `terraform apply`, 리전 장애 대비 없음 → Argo CD · PR 승인 경로 + Azure Pilot Light DR
- **Well-Architected 관점**
  - 안정성: RDS Multi-AZ · ASG ELB 헬스 체크 · AZ당 1대 이상 — 장애별 영향 31–48초 · RPO 0
  - 보안: 저장소 내 자격 증명 0 — CI는 GitHub OIDC, Pod는 EKS Pod Identity, DB 비밀은 RDS 관리형 Secret(90일 자동 교체)을 External Secrets로 주입
  - 운영 우수성: Terraform 12개 스택 PR plan → 승인 → apply, 앱은 Argo CD 동기화, 콘솔 직접 수정 금지

[`kdt-6-aws-3`](https://github.com/kdt-6-aws-3) (중간 · 개인 단계, 7 저장소) · [`aws-3-final-project`](https://github.com/aws-3-final-project) (최종, 4 저장소)

### GPU 기반 Kubernetes 플랫폼 구축·운영 · 2026.06 – 운영 중
> 대학혁신지원사업 · AI 문서작성 RAG 시스템과 API 가상 키 발급·관리 시스템이 올라가는 클러스터 · **인프라 총괄 (Admin)**

- 128 thread · 512 GB · L40S ×4, kubeadm 이후 네트워크·배포·관측성·권한·개발자 환경 직접 구축
- 2개 개발팀 8명이 인프라 담당자를 거치지 않고 스스로 배포 · Pod 73 · namespace 16 (파드 실행 중 기준) · ADR 53건
- CI/CD를 GitOps로 재구성 (Jenkins + Kaniko → ArgoCD) — 자동 배포 269회, 성공률 93%, push→배포 중앙값 **38초** (10주간)
- CI 실패율 **13.0% → 2.2%** · 빌드 요약 API 응답 **약 55초 → 약 5초** · GPU 드라이버 재시작 **219회 → 0회**
- 빌드 캐시 디스크 **248 GB → 0** (DinD → Kaniko) · GPU 지표 수집 **0장 → 4장 전체**
- 권한 체계를 Terraform 코드로 전환 (import 후 plan 차이 0건)
- SEV-1 장애(자동 업데이트로 26시간 19분 중단) 원인 추적 → 재발 방지 ADR-043~045
- AWS 대응: MetalLB → NLB · Gitea → ECR · RBAC → IAM · IRSA · NFS → EBS · RDS Multi-AZ — 단일 NFS 장애 교훈을 AWS 설계의 Multi-AZ · 모니터링 NodePool 분리에 반영

[`deploy-infra`](https://github.com/milk024/deploy-infra) · [`k8s-terraform-role`](https://github.com/milk024/k8s-terraform-role) · [`k8s-manager`](https://github.com/milk024/k8s-manager) · [`k8s-monitoring-web`](https://github.com/milk024/k8s-monitoring-web) · [`admin-manager`](https://github.com/milk024/admin-manager) · [`deploy-rag`](https://github.com/milk024/deploy-rag) · [`deploy-vkey`](https://github.com/milk024/deploy-vkey)

### CMYK Grayspot Detection System · 2026.03 – 2026.06
> HP 산학협력 · 인쇄물 Grayspot 결함을 C/M/Y/K × Level 0–5로 분류하는 AI 탐지 시스템 · **R2 Model & Training · SA**

- SimCLR 대조 학습 사전학습 → 채널별 라벨링 → 지도 분류 전이의 단계별 학습 구조(Swing Architecture) 설계·구현 (PyTorch)
- 4채널 평균 테스트 정확도 **80.32%** (M 86.81 · C 83.40 · K 76.60 · Y 74.47)
- PRD → SSOT → Contract → BDD → TDD → Code로 이어지는 설계 문서 연쇄 체계를 ADR로 공식화 (설계 문서 46건)

### T.I.M.O.A 코딩 협업 플랫폼 · 2025.06 – 2025.12
> VS Live Share, Notion, Slack, Discord를 하나로 묶은 실시간 협업 데스크탑 앱 · **Team Leader · SA · SI**

- 7개 서버로 분리한 MSA 지향 구조, 서버 간 Contract 사전 정의로 병렬 개발
- 동시 편집 **100명** 목표로 CRDT(Y.js), 음성 통화 동시 접속 **50명** 목표로 MediaSoup SFU 설계

[`TIMOA-MAIN`](https://github.com/TIMOA-MAIN) · 13 저장소 · ADR 15건

## 자격

- **2026.03** · Microsoft Azure Fundamentals (AZ-900)
- **2026.09** · AWS Certified Solutions Architect – Associate

## 이력

- **우송대학교** AI·빅데이터학과 · 2021.03 – 2027.08 (졸업 예정)
- **우송비트 고급 과정 41기** · 비트교육센터 · 2025.03 – 2025.08 (수료)
- **비트 클라우드 6기** · 베스핀글로벌 · 2026.07 – 2027.01 (수강 중)

---

<div align="center">

**자세한 내용은 → [yjh-personal.cloud](https://yjh-personal.cloud)**

</div>
