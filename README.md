# Growing Intercommunication Odyssey (GiO)

> 홍익대학교 소프트웨어융합학과 졸업작품 — **수상 3건 · KCI 등재 논문 제1저자**  
> 개발 기간: `2024.03 ~ 2024.10` | 팀 구성: 5인 (개발 팀장 · 웹 클라이언트·서버 개발)

**GiO(Growing Intercommunication Odyssey)**는 고기능 자폐 스펙트럼 아동의 사회성 교육을 위한 웹 기반 3D 메타버스 플랫폼입니다.  
아동은 3D 가상 세계를 탐험하며 NPC와 음성으로 대화하고 퀘스트와 미니게임을 수행함으로써 다양한 사회적 기술을 자연스럽게 학습할 수 있습니다.

> 기존 `GiO-Client`와 `GiO-Server` 저장소를 커밋 이력을 유지한 채 하나로 통합한 모노레포입니다.

---

## 시연 영상

[![GiO 시연 영상](https://img.youtube.com/vi/KHVQEQ8hsDo/hqdefault.jpg)](https://www.youtube.com/watch?v=KHVQEQ8hsDo)  
▶ [YouTube에서 시연 영상 보기](https://www.youtube.com/watch?v=KHVQEQ8hsDo)

---

## 수상 및 논문

### 수상 이력
| 날짜 | 대회 | 수상 | 주최 기관 |
| --- | --- | --- | --- |
| 2024.06.28 | IPACT 학술대회 | **논문우수상** | 국제문화기술진흥원 |
| 2024.11.13 | 소프트웨어융합학과 학술제 | **장려상** | 홍익대학교 세종캠퍼스 |
| 2024.12.04 | ICT 프로보노 공모전 | **입선** | 과학기술정보통신부 |

### 논문 (KCI 등재)
- **Three Dimensional(3D) Game Development for Treatment Assistance with High-Functioning Autism**
  - *IJACT 2024 vol.12 no.3, pp. 309–316* | **제1저자** (2024.09)
  - [KCI 논문 페이지 보기](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003120342)

---

## 담당 역할 (My Role)

- **개발 팀장 & 3D 메타버스 클라이언트 핵심 로직**: Three.js 씬 구성, 캐릭터 이동·충돌 처리 최적화, NPC 상호작용 및 텔레포트 구현
- **하이브리드 백엔드 아키텍처 설계**: Node.js(Express) API 서버(인증 `bcrypt`, 마이페이지·스티커북·게임 점수, MySQL)와 Python Flask STT 서버 분리 설계
- **음성 인식(STT) & AI NPC 대화 연동**: 클라이언트 음성 녹음 → Python Flask STT 서버 변환 → NPC 대화 흐름 통합

---

## 핵심 기술 구현 및 문제 해결

### 1. Three.js 충돌 전용 레이어 분리 (**20~30fps → 60fps 개선**)
- **문제**: 맵 전체 3D 오브젝트 파일에 물리·충돌 연산을 그대로 적용하면서 기존 60fps 화면이 **20~30fps** 수준으로 저하되었습니다.
- **해결**: 전체 3D 오브젝트가 아닌 충돌 전용 레이어를 분리해 **Octree·캡슐 교차 검사**와 **수직 Raycast(이동 가능 영역·포털 감지)**를 적용함으로써, 동일한 충돌 판정을 유지하면서 프레임률을 **60fps**로 회복했습니다.

### 2. 크롬 마이크 권한 차단 대응 및 AWS ALB 멀티 포트 HTTPS 적용
- **문제**: 크롬 브라우저 업데이트 이후 HTTP 환경에서 마이크 권한이 차단되어 음성 인식(STT) 기능이 동작하지 않았고, 도메인 HTTPS 적용 후 백엔드 멀티 포트 연결 문제가 발생했습니다.
- **해결**: AWS ACM과 Route53으로 HTTPS를 적용하고, **AWS ALB 타겟 그룹**을 통해 `443`(메인), `444`(`gio-node`), `446`(`gio-flask`), `447`(`gio-game`) 포트를 각각 HTTPS로 라우팅해 문제를 해결했습니다.

  <img src="docs/images/aws-alb-https.png" alt="AWS ALB 멀티 포트 HTTPS 타겟 그룹 구성" width="420" />

### 3. Express API 서버와 Flask STT · CLOVA Studio 분리 연동
- Node.js(Express) 메인 서버(인증·데이터·미니게임 서빙)와 Python Flask 서버로 역할을 분리했습니다.
- Flask `/recognize`에서 한국어 음성을 텍스트로 변환하면 클라이언트에서 발화와 가까운 NPC 대화 선택지를 매칭하며, 로컬 Flask `/clova`에서 CLOVA Studio를 호출해 응답을 NPC 도움말과 TTS에 연결했습니다. *(실행 환경에 맞춰 클라이언트 STT/CLOVA 요청 주소를 설정해야 합니다.)*

---

## 주요 기능

### Client (`client/`)
- **3D 메타버스 환경**: Three.js로 학교, 마을, 도서관, 공원 등 다양한 3D 맵을 구현
- **캐릭터 커스터마이징**: 아바타 선택 및 커스터마이징 지원
- **회원가입 및 로그인**: 사용자 계정 생성 및 인증
- **마이페이지**:
  - 프로필 정보 확인 및 수정
  - **스티커북**: 퀘스트 완료 보상으로 스티커 획득 및 수집
  - **활동 데이터 확인**: 활동 및 대화 데이터 시각화
- **NPC 상호작용 및 음성 인식**: 음성 녹음·전송을 통한 NPC 대화 및 퀘스트 진행
- **미니게임**: 사회성 향상을 위한 WebGL 기반 미니게임 연동

### Server (`server/`)
- **사용자 인증**: `bcrypt` 기반 비밀번호 암호화를 통한 안전한 로그인/회원가입
- **데이터베이스 관리**: MySQL을 이용한 사용자 정보, 스티커, 게임 점수 등 데이터 저장 및 관리
- **RESTful API**: 클라이언트 연동을 위한 API 엔드포인트 제공
- **음성 인식(STT) 서버**: Python Flask와 `SpeechRecognition`을 이용해 클라이언트 음성 데이터를 텍스트로 변환
- **미니게임 호스팅**: WebGL 기반 미니게임(`House_fin`, `Library_fin`, `Park_fin`) 서빙

---

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| **Frontend / 3D** | HTML, CSS, JavaScript (ES Modules), Three.js, Fetch API |
| **Backend** | Node.js, Express.js, bcrypt |
| **Database** | MySQL |
| **Speech-to-Text (STT)** | Python, Flask, SpeechRecognition |
| **MiniGames** | WebGL |

---

## 프로젝트 구조

```text
Growing-Intercommunication-Odyssey-GiO/
├── client/                     # 3D 메타버스 프론트엔드
│   ├── code/
│   │   ├── metaverse.html      # 메인 HTML
│   │   ├── metaverse.css       # 스타일시트
│   │   ├── metaverse.js        # Three.js 씬 및 메타버스 핵심 로직
│   │   ├── login.js            # 로그인 및 회원가입 로직
│   │   ├── mypage.js           # 마이페이지(프로필, 스티커북, 데이터) 로직
│   │   ├── record.js           # 음성 녹음 및 STT 전송 로직
│   │   ├── event.js            # 이벤트 처리 로직
│   │   └── data/               # 3D 모델, 텍스처, 오디오 등 리소스
│   └── jsm/                    # Three.js 확장 모듈
└── server/                     # Node.js API & Flask STT 서버
    ├── server.js               # Express 메인 서버
    ├── query.txt               # 데이터베이스 스키마/쿼리 참고
    ├── flask/
    │   ├── server.py           # Flask STT 서버
    │   └── STT.py              # 음성 인식 유틸리티
    └── MiniGames/              # WebGL 미니게임 (House, Library, Park)
```

---

## API 엔드포인트

| Method | Endpoint | 서버 | 설명 |
| --- | --- | --- | --- |
| `POST` | `/login` | Node.js | 사용자 로그인 |
| `POST` | `/register` | Node.js | 회원가입 |
| `POST` | `/addStickerRow` | Node.js | 스티커 데이터 추가 |
| `GET` | `/getSticker/:id` | Node.js | 스티커 데이터 조회 |
| `POST` | `/updateSticker` | Node.js | 스티커 데이터 업데이트 |
| `GET` | `/api/gamescore` | Node.js | 게임 점수 조회 |
| `POST` | `/api/gamescore` | Node.js | 게임 점수 저장 |
| `POST` | `/recognize` | Flask | 음성 파일 텍스트 변환 (STT) |
| `POST` | `/clova` | Flask | CLOVA AI 챗봇 응답 연동 |

---

## 실행 방법

### 1. 서버 실행 (`server/`)
1. `server/.env` 파일을 생성하고 MySQL 데이터베이스 연결 정보를 설정합니다. (`server/query.txt` 참고)
2. Node.js 메인 서버를 실행합니다.
   ```bash
   cd server
   node server.js
   ```
3. Python Flask 음성 인식(STT) 서버를 실행합니다.
   ```bash
   cd server
   python flask/server.py
   ```

### 2. 클라이언트 실행 (`client/`)
- 서버가 실행된 상태에서 `client/code/metaverse.html`을 웹 서버(예: Live Server 등) 또는 브라우저에서 열어 실행합니다.
