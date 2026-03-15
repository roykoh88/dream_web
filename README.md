# AI 로또 분석 시스템

**두 번째 프로젝트** — 웹파트(Web Part)까지 반영해 업데이트한 버전입니다.

Express + MongoDB + EJS 기반 웹 애플리케이션으로, AI 로또 번호 분석, 당첨번호 조회, 감정숫자 분류, 고객센터, 후기 게시판 등 다양한 기능을 제공합니다. SharePoint 등 포털에 웹파트로 삽입해 사용할 수 있도록 구성되어 있습니다.

---

## 주요 기능

| 메뉴 | 경로 | 설명 |
|------|------|------|
| **로또번호분석** | `/lotto` | AI 기반 로또 번호 분석 (Python 스크립트 연동) |
| **이용방법** | `/temp1` | 서비스 이용 가이드 |
| **당첨번호** | `/temp2` | 지난주/회차별 당첨번호 조회 (동행복권 API) |
| **감정숫자분류** | `/mind_num_mat` | 감정별 로또 숫자 분류표 |
| **AI 상담** | `/aiSec` | 챗봇 AI 상담 |
| **후기게시판** | `/product` | 사용자 후기 목록·상세·업로드 |
| **고객센터** | `/customer` | 문의사항·불만/제안 등록 및 댓글 |
| **관리자** | `/admin/login` | 관리자 로그인·로그아웃 |
| **분석 히스토리** | `/lotto/history-page` | 로또 분석 결과 조회 (관리자 전용) |

---

## 기술 스택

- **런타임**: Node.js
- **프레임워크**: Express 4.x
- **템플릿**: EJS
- **DB**: MongoDB
- **세션**: express-session
- **파일 업로드**: Multer
- **HTTP 클라이언트**: Axios
- **기타**: bcrypt, cheerio, dotenv

---

## 사전 요구사항

- **Node.js** (v16 이상 권장)
- **MongoDB** (로컬 또는 원격 인스턴스)
- **Python 3** (로또 AI 분석 사용 시, `best_model/script.py` 필요)

---

## 설치 및 실행

### 1. 저장소 클론 및 의존성 설치

```bash
cd project_3
npm install
```

### 2. 환경 변수 설정

```bash
cp env.example .env
```

`.env` 파일을 열어 다음 값을 실제 환경에 맞게 수정합니다.

| 변수 | 설명 | 예시 |
|------|------|------|
| `SESSION_SECRET` | 세션 암호화 키 (프로덕션에서 반드시 변경) | `your-super-secret-key` |
| `NODE_ENV` | 실행 환경 | `development` / `production` |
| `MONGODB_URI` | MongoDB 연결 문자열 | `mongodb://localhost:27017/lotto` |
| `PORT` | 서버 포트 | `3000` |

### 3. MongoDB 실행

MongoDB가 설치되어 있다면 로컬에서 서비스를 실행합니다.

```bash
# Windows (서비스로 설치한 경우)
net start MongoDB

# 또는 mongod 직접 실행
mongod
```

### 4. 서버 실행

```bash
# 일반 실행
npm start

# 개발 시 (파일 변경 시 자동 재시작)
npm run dev
```

브라우저에서 **http://localhost:3000** (또는 설정한 `PORT`) 로 접속합니다.

---

## 프로젝트 구조

```
project_3/
├── app.js                 # Express 앱 설정, 미들웨어, 라우터 등록
├── server.js              # HTTP 서버 시작
├── db.js                  # MongoDB 연결
├── package.json
├── env.example            # 환경 변수 예시
├── middleware/
│   └── auth.js            # 관리자 권한 체크 (checkAdmin)
├── routes/
│   ├── admin.js           # 관리자 로그인/로그아웃
│   ├── products.js        # 후기 게시판 (목록, 업로드, 상세, 삭제)
│   ├── customer.js        # 고객센터 문의·댓글 API
│   ├── lotto.js           # 로또 분석, 히스토리 (관리자)
│   ├── temp1.js           # 이용방법
│   ├── temp2.js           # 당첨번호 조회
│   ├── mind_num_mat.js    # 감정숫자 분류
│   ├── aiSec.js           # AI 상담 페이지
│   └── top.js             # 메인(/) 페이지
├── public/
│   ├── css/               # reset, style, login, mind_num_mat 등
│   ├── js/                # signin_up, mind_emotion, mind_num_mat
│   └── upload/product/    # 후기 이미지 업로드 경로
├── views/                 # EJS 템플릿
│   ├── index.ejs          # 메인
│   ├── admin/             # 로그인
│   ├── product/           # 후기 목록, 업로드, 상세
│   ├── customer/          # 고객센터
│   ├── lotto/              # 로또 분석·히스토리
│   ├── temp1/, temp2/      # 이용방법, 당첨번호
│   ├── mind_num_mat/      # 감정숫자
│   ├── aiSec/             # AI 상담
│   ├── ins/               # 공통 top, footer
│   └── error/             # 404, 403, 500 등
└── best_model/            # (선택) 로또 AI 분석용 Python 스크립트
    └── script.py
```

---

## 주요 라우트 요약

| Method | 경로 | 설명 |
|--------|------|------|
| GET | `/` | 메인 페이지 |
| GET | `/admin/login` | 관리자 로그인 폼 |
| POST | `/admin/login` | 로그인 처리 |
| GET | `/admin/logout` | 로그아웃 |
| GET | `/product` | 후기 목록 (페이지네이션) |
| GET | `/product/upload` | 후기 작성 폼 |
| POST | `/product/upload` | 후기 등록 (이미지 포함) |
| GET | `/product/:id` | 후기 상세 |
| DELETE | `/product/:id` | 후기 삭제 (관리자) |
| GET | `/customer` | 고객센터 페이지 |
| GET/POST | `/customer/inquiries` | 문의 목록 조회 / 등록 |
| PUT/DELETE | `/customer/inquiries/:id` | 문의 수정 / 삭제 (삭제는 관리자) |
| GET/POST | `/customer/inquiries/:id/comments` | 댓글 조회 / 등록 |
| POST | `/lotto/analysis` | AI 로또 분석 실행 |
| GET | `/lotto/history` | 분석 결과 목록 (관리자) |
| GET | `/lotto/history-page` | 분석 히스토리 페이지 (관리자) |

---

## 보안 및 운영 참고

- 관리자 비밀번호는 **bcrypt** 등으로 해시 저장 후 비교하는 것을 권장합니다. (자세한 내용은 `SECURITY.md` 참고)
- 프로덕션에서는 `SESSION_SECRET`을 강한 랜덤 값으로 설정하고, 가능하면 HTTPS를 사용하세요.
- 환경별 설정은 `.env`를 사용하고, `.env`는 버전 관리에 포함하지 마세요.

---

## 라이선스

ISC
