<div align="center">

### SA · SI · DevOps Engineer

# 아키텍처를 설계하고,<br>팀과 함께 결과를 만들어가는 사람

[![Portfolio](https://img.shields.io/badge/Portfolio-yjh--personal.cloud-c8a26e?style=for-the-badge)](https://yjh-personal.cloud)
[![TIMOA](https://img.shields.io/badge/Org-TIMOA--MAIN-24292f?style=for-the-badge&logo=github)](https://github.com/TIMOA-MAIN)

</div>

---

## 기술

| 영역 | 스택 |
|---|---|
| **Platform** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white) ![Calico](https://img.shields.io/badge/Calico-FB8C00) ![MetalLB](https://img.shields.io/badge/MetalLB-1E6AA8) ![Envoy](https://img.shields.io/badge/Envoy_Gateway-AC6199?logo=envoyproxy&logoColor=white) ![KServe](https://img.shields.io/badge/KServe-4A6FA5) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF) ![llm-d](https://img.shields.io/badge/llm--d-5A4FCF) |
| **Delivery** | ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![ArgoCD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white) ![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) |
| **Observability** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C) ![GPU Operator](https://img.shields.io/badge/NVIDIA_GPU_Operator-DCGM_Exporter-76B900?logo=nvidia&logoColor=white) ![socket.io](https://img.shields.io/badge/자체_대시보드-socket.io-010101?logo=socketdotio&logoColor=white) |
| **Application** | ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Y.js](https://img.shields.io/badge/Y.js-30BCED) ![MediaSoup](https://img.shields.io/badge/MediaSoup-1A1A1A) ![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791) ![MS SQL](https://img.shields.io/badge/MS_SQL-CC2927) ![S3](https://img.shields.io/badge/AWS_S3-569A31?logo=amazons3&logoColor=white) |
| **Cloud** | ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4) |
| **Method** | `SSOT` `Contract` `HLD/LLD` `TDD/BDD` `ADR` `SLA` `RTO/RPO` |

## 프로젝트

### GPU 기반 Kubernetes 인프라 구축·운영 · 2026.06 – 운영 중
> 대학혁신지원사업 · AI 문서작성 RAG 시스템과 API 가상 키 발급·관리 시스템이 올라가는 클러스터 · **인프라 총괄 (Admin)**

- 128 thread · 512 GB · L40S ×4, kubeadm 이후 네트워크·배포·관측성·권한·개발자 환경 직접 구축
- 2개 개발팀 8명이 인프라 담당자를 거치지 않고 스스로 배포 · Pod 73 · namespace 16 (파드 실행 중 기준) · ADR 53건
- CI/CD를 GitOps로 재구성 (Jenkins + Kaniko → ArgoCD) — 자동 배포 269회, 성공률 93%, push→배포 중앙값 **38초** (10주간)
- CI 실패율 **13.0% → 2.2%** · 빌드 요약 API 응답 **약 55초 → 약 5초** · GPU 드라이버 재시작 **219회 → 0회**
- 빌드 캐시 디스크 **248 GB → 0** (DinD → Kaniko) · GPU 지표 수집 **0장 → 4장 전체**
- 권한 체계를 Terraform 코드로 전환 (import 후 plan 차이 0건)
- SEV-1 장애(자동 업데이트로 26시간 19분 중단) 원인 추적 → 재발 방지 ADR-043~045

[`deploy-infra`](https://github.com/milk024/deploy-infra) · [`k8s-terraform-role`](https://github.com/milk024/k8s-terraform-role) · [`k8s-manager`](https://github.com/milk024/k8s-manager) · [`k8s-monitoring-web`](https://github.com/milk024/k8s-monitoring-web) · [`admin-manager`](https://github.com/milk024/admin-manager) · [`deploy-rag`](https://github.com/milk024/deploy-rag) · [`deploy-vkey`](https://github.com/milk024/deploy-vkey)

### EC2 3-Tier에서 EKS GitOps · 멀티클라우드까지 · 2026.10 – 진행 중
> 비트 클라우드 6기 AWS 3팀 · 같은 서비스를 EC2 → 컨테이너 → Kubernetes → EKS + Azure DR로 세 단계에 걸쳐 고도화 · **팀장 · GitOps/FinOps**

- **① 중간 (팀)** EC2 + ASG 3-Tier · 피크 **541.7 RPS** 유지 중 WAS·WEB·DB·AZ 장애 순차 주입 시험 직접 수행 — p95 256ms · RPO 0 · 실패율 **54.2% → 1.23%** 개선
- **② 개인** 로컬 → Docker → kubeadm → EKS Auto Mode 4단계 이전, 같은 S1–S9 시나리오로 모두 통과 · ADR 24건 · 트러블슈팅 23건
- **③ 최종 (팀)** 전체 구조 설계 · Route 53 → NLB → Envoy Gateway → WEB · WAS → RDS Proxy (IAM 인증) → RDS Multi-AZ
  - CI/CD · GitOps 구축 완료: web · was CI (테스트 · Trivy · GHCR → ECR · ACR, OIDC) → `aws-3-deploy` image.tag 커밋 → ArgoCD App of Apps · sync-wave
  - Redis (Spring Session) · External Secrets · NodePool 분리 (워크로드 AZ a · b, 모니터링 AZ c)
  - 모니터링 (팀): kube-prometheus-stack (Prometheus · Grafana · Alertmanager → Slack) · Fluent Bit → Loki (S3)
  - Terraform AWS · Azure 6개 스택 state 분리, PR plan → 승인 → Actions apply · 브랜치 전략 · CODEOWNERS 직접 수립
  - Azure AKS DR (Pilot Light) 구축 중, RTO/RPO는 목표로 설계

[`kdt-6-aws-3`](https://github.com/kdt-6-aws-3) · [`aws-3-terraform`](https://github.com/aws-3-final-project/aws-3-terraform) · [`aws-3-deploy`](https://github.com/aws-3-final-project/aws-3-deploy) · [`aws-3-was`](https://github.com/aws-3-final-project/aws-3-was) · [`aws-3-web`](https://github.com/aws-3-final-project/aws-3-web)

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
