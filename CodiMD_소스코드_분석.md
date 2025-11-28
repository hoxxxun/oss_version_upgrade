# CodiMD 소스코드 분석 보고서

## 개요

CodiMD는 HackMD의 오픈소스 버전으로, 실시간 마크다운 협업을 위한 웹 애플리케이션입니다. Node.js 기반으로 구축되었으며, 실시간 협업 기능과 다양한 인증 방식을 지원합니다.

## Node.js 버전 요구사항

- **지원 버전**: `>=14.0.0 <17.0.0`
- **엔진**: Node.js

## 프로젝트 구조

```
codimd-develop/
├── app.js                 # 메인 애플리케이션 파일
├── lib/                   # 핵심 라이브러리
│   ├── auth/             # 인증 모듈 (OAuth, LDAP, SAML 등)
│   ├── config/           # 설정 관리
│   ├── models/           # 데이터베이스 모델 (User, Note, Revision)
│   ├── note/             # 노트 관리 로직
│   ├── ot/               # Operational Transformation (실시간 협업)
│   ├── realtime/         # 실시간 통신 및 협업 기능
│   ├── routes.js         # API 라우팅
│   └── ...
├── public/               # 정적 파일들
├── locales/              # 다국어 지원
├── test/                 # 테스트 코드
└── package.json          # 프로젝트 설정 및 의존성
```

## 주요 의존성 패키지

### 핵심 프레임워크
- **express**: `^4.18.2` - 웹 프레임워크
- **socket.io**: `~2.2.0` - 실시간 통신
- **sequelize**: `5.21.13` - ORM (데이터베이스 관리)

### 인증 관련
- **passport**: `^0.6.0` - 인증 미들웨어
- 다양한 OAuth 제공자 지원 (GitHub, Google, Facebook, Twitter 등)
- **passport-ldapauth**, **passport-saml** 등

### 실시간 협업
- **@hackmd/diff-match-patch**: `~1.1.3` - 텍스트 비교 및 병합
- 자체 OT (Operational Transformation) 구현

### 보안 및 미들웨어
- **helmet**: `~3.20.0` - 보안 헤더
- **csurf**: `~1.11.0` - CSRF 보호
- **express-session**: `~1.16.2` - 세션 관리

### 데이터베이스 지원
- **mysql2**: `^2.0.1`
- **pg**: `~8.8.0` (PostgreSQL)
- **sqlite3**: 개발용

## API 엔드포인트

### 기본 라우트
- `GET /` - 메인 페이지
- `GET /new` - 새 노트 생성
- `GET /403`, `GET /404`, `GET /500` - 에러 페이지

### 노트 관련 API
- `GET /:noteId` - 노트 조회
- `GET /:noteId/:action` - 노트 액션 (다운로드, PDF 등)
- `GET /:noteId/:action/:actionId` - 노트 액션 with ID
- `PUT /api/notes/:noteId` - 노트 내용 업데이트
- `DELETE /api/notes/:noteId` - 노트 삭제
- `GET /api/notes/myNotes` - 내 노트 목록

### 공개 노트 (Published Notes)
- `GET /s/:shortid` - 공개 노트 조회
- `GET /s/:shortid/:action` - 공개 노트 액션
- `GET /p/:shortid` - 발표 슬라이드 조회
- `GET /p/:shortid/:action` - 발표 슬라이드 액션

### 사용자 관련 API
- `GET /me` - 현재 사용자 정보
- `POST /me/export` - 사용자 데이터 내보내기
- `GET /me/delete/:token?` - 사용자 삭제
- `GET /user/:username/avatar.svg` - 사용자 아바타

### 히스토리 관리
- `GET /history` - 히스토리 조회
- `POST /history` - 히스토리 추가
- `POST /history/:noteId` - 특정 노트 히스토리 추가
- `DELETE /history` - 히스토리 삭제
- `DELETE /history/:noteId` - 특정 노트 히스토리 삭제

### 인증 API
다양한 인증 제공자 지원:
- GitHub, GitLab, Bitbucket, Facebook, Twitter, Google, Dropbox, Mattermost
- LDAP, SAML, OAuth2, OpenID, 이메일 인증

### 정적 파일 및 리소스
- `/public/*` - 정적 파일들
- `/docs/*` - 문서 파일들
- `/uploads/*` - 업로드된 파일들
- `/default.md` - 기본 노트 템플릿
- `/metrics/router` - 프로메테우스 메트릭스

## 핵심 기능 흐름

### 1. 애플리케이션 시작 및 설정

```javascript
// app.js 주요 흐름
1. Express 앱 생성
2. 미들웨어 설정 (보안, 세션, 인증 등)
3. 데이터베이스 연결 및 모델 동기화
4. Socket.IO 실시간 통신 설정
5. 라우트 등록
6. 서버 시작 및 리스닝
```

### 2. 노트 생성 및 조회 흐름

```javascript
// 노트 조회/생성 프로세스
1. GET /:noteId 요청 수신
2. noteId 파싱 및 데이터베이스 조회
3. 노트가 없으면 config.allowFreeURL에 따라 자동 생성
4. 권한 체크 (private/limited/protected/freely)
5. 노트 렌더링 및 클라이언트에 응답
```

### 3. 실시간 협업 흐름

```javascript
// lib/realtime/realtime.js
1. Socket.IO 연결 수립
2. 사용자 인증 및 권한 확인
3. Operational Transformation 적용
4. 변경사항 실시간 브로드캐스트
5. 충돌 해결 및 버전 관리
6. 자동 저장 및 리비전 관리
```

### 4. 인증 흐름

```javascript
// 다중 인증 제공자 지원
1. Passport.js를 통한 인증 전략 설정
2. OAuth/LDAP/SAML 등 다양한 프로토콜 지원
3. 세션 기반 사용자 관리
4. 권한 기반 접근 제어
```

### 5. 데이터베이스 모델 구조

#### User 모델
- 사용자 정보 관리
- 인증 정보 저장
- 프로필 및 설정 관리

#### Note 모델
- 노트 내용 및 메타데이터 저장
- 권한 설정 (private/limited/protected/freely)
- 소유자 및 최종 수정자 정보

#### Revision 모델
- 노트 버전 관리
- 변경 히스토리 추적
- 협업 시 충돌 방지

## 실시간 협업 아키텍처

### Operational Transformation (OT)
- Google Wave의 OT 알고리즘 기반
- 실시간 텍스트 협업을 위한 핵심 기술
- 동시 편집 시 충돌 해결

### Socket.IO 기반 통신
- WebSocket을 통한 양방향 통신
- 이벤트 기반 아키텍처
- 연결 상태 관리 및 재연결 처리

### 큐 기반 처리
- ProcessQueue를 통한 연결/해제 관리
- 백그라운드 작업 처리 (저장, 정리 등)
- 성능 최적화 및 안정성 확보

## 보안 기능

### Content Security Policy (CSP)
- XSS 공격 방지
- 외부 리소스 로딩 제어
- 인라인 스크립트 nonce 기반 허용

### HTTPS 및 HSTS
- SSL/TLS 지원
- HTTP Strict Transport Security
- 보안 쿠키 설정

### CSRF 보호
- CSRF 토큰 기반 검증
- 민감한 작업에 대한 이중 검증

## 확장 기능

### 이미지 업로드 및 관리
- 로컬 파일시스템 저장
- AWS S3, Azure Storage, MinIO 지원
- Imgur, Lutim 외부 서비스 연동

### 내보내기 기능
- Markdown 원본 다운로드
- PDF 생성 (@hackmd/pandoc.js)
- Gist 연동 (GitHub)
- GitLab Snippets

### 다국어 지원
- 24개 언어 지원 (한국어 포함)
- i18n 미들웨어 활용
- 동적 번역 파일 로딩

## 배포 및 운영

### 지원 데이터베이스
- PostgreSQL (권장)
- MySQL/MariaDB
- SQLite (개발용)

### 프로세스 관리
- Sequelize CLI를 통한 DB 마이그레이션
- Graceful shutdown 처리
- 메모리 누수 방지 및 정리 작업

### 모니터링
- Prometheus 메트릭스 지원
- Winston 로깅
- 애플리케이션 상태 확인 API

## 결론

CodiMD는 실시간 마크다운 협업을 위한 완성도 높은 오픈소스 솔루션입니다. Node.js 기반으로 구축되었으며, 강력한 실시간 협업 기능과 다양한 인증 방식, 보안 기능을 제공합니다. 모듈화된 아키텍처로 유지보수가 용이하며, 확장성이 뛰어납니다.
