<div align="center">

# ⚡ 반도체 설계 자동화 프로젝트 (Semiconductor Design Automation)

**Linux Shell · TCL Scripting · Makefile 기반 EDA 설계 및 검증 자동화**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![TCL](https://img.shields.io/badge/TCL-Scripting-2C5AA0?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> 반도체 설계 및 검증 과정에서 반복되는 작업을 자동화하기 위한 **리눅스 환경 구축, TCL 스크립팅, 빌드 자동화** 학습 및 실습 프로젝트 저장소입니다.

</div>

---

## 📌 프로젝트 개요

* **과목명:** 반도체 설계 자동화 (EDA Automation)
* **개발 환경:** Windows (Git Bash / VS Code) ↔ Linux Server (SSH 연동)
* **작성자:** [서주호] ([202633477] / [반도체설계학과])
* **핵심 목표:**
  1. Linux 및 TCL 문법을 활용한 설계 데이터 파싱 및 자동화 스크립트 구현
  2. `Makefile`을 통한 반복 실행 및 빌드 파이프라인 구축
  3. Git / GitHub 기반의 체계적인 버전 관리 및 문서화

---

## 📂 디렉토리 구조 (Directory Structure)

각 디렉토리 내부의 `TOC` (Table of Contents) 파일을 통해 세부 파일 목록과 설명을 확인할 수 있습니다.

```text
TCL-Project/
├── README.md          # 프로젝트 전체 개요 및 가이드
├── 0_docs/            # 기술 문서, 강의 요약 및 참고 자료
│   └── TOC
├── 1_linux/           # Linux 기본 명령어 및 Shell Scripting 실습
│   └── TOC
├── 2_tcl/             # 반도체 설계 자동화용 핵심 TCL 스크립트
│   └── TOC
└── 3_makefile/        # 작업 자동화를 위한 Makefile 구성
    └── TOC
