CodiMD 현대화 작업

CodiMD 소스코드를 최신 Node.js 환경에서 실행할 수 있도록 현대화

현대화 필요성 분석

CodiMD는 실시간 협업 마크다운 편집기를 구현한 Node.js 기반 웹 애플리케이션이다.
2020-2021년 개발된 코드베이스가 2025년 현재까지 유지보수되지 않아 다음과 같은 문제들이 발생한다.

---

##  기술적 문제 분석

### 런타임 환경 문제
CodiMD는 Node.js 런타임을 기반으로 하며, 현재 지원이 종료된 버전을 사용하고 있다다.

- **현재 버전**: Node.js 14.17.0 또는 17.x ( X LTS 지원 종료)
- **필요 버전**: Node.js 22.x ( O 현재 LTS 버전)

### 의존성 패키지 호환성 문제
CodiMD는 다수의 npm 패키지에 의존하며, 이러한 패키지들의 버전이 오래되어 다음과 같은 문제가 발생한다.

| 패키지 | 현재 버전 | 업그레이드 버전 | 중요도 | 영향 범위 |
|--------|-----------|----------------|--------|----------|
| **socket.io** | 2.2.0 | 4.x | ⭐⭐⭐⭐⭐ | 실시간 통신, WebSocket |
| **sequelize** | 5.21.13 | 6.x | ⭐⭐⭐⭐⭐ | 데이터베이스 ORM, 쿼리 |
| **helmet** | 3.20.0 | 7.x | ⭐⭐⭐ | 보안 헤더, XSS 방지 |
| **express** | 4.18.2 | 4.19.x | ⭐⭐ | 웹 프레임워크, 라우팅 |
| **webpack** | 4.39.0 | 5.x | ⭐⭐⭐⭐⭐ | 모듈 번들러, 빌드 |
| **passport** | 0.6.0 | 0.7.x | ⭐⭐⭐ | 인증 미들웨어, OAuth |

## 현대화 전략 및 실행 계획

### 실행 우선순위 1순위
1. Node.js 런타임 업그레이드
2. Socket.IO 라이브러리 마이그레이션 (WebSocket 통신)
3. Sequelize ORM 업그레이드 (데이터베이스 계층)

### 실행 우선순위 2순위
4. Webpack 빌드 시스템 현대화 (모듈 번들링)
5. 보안 미들웨어 패키지 업데이트
6. Express.js 프레임워크 설정 최적화

### 실행 우선순위 3순위
7. 유틸리티 라이브러리 교체 (UUID, Request 등)
8. 성능 최적화 (Moment.js → Day.js)
9. 테스트 스위트 현대화

---

## 1단계: 런타임 환경 설정

### 목표: Node.js 런타임 및 패키지 매니저 환경 구성

### 1.1 Node.js 버전 사양 업데이트

package.json 파일의 엔진 사양을 최신버전으로 업데이트한다.

**기술적 근거:**
- **보안 취약점**: Node.js 14/17은 더 이상 보안 패치를 받지 않음 
- **패키지 호환성**: 최신 npm 패키지들이 Node.js 18+를 요구
- **성능 향상**: Node.js 18 이상부터는 V8 엔진 최적화로 기존 버전보다 10-20% 더 빠름
- **ES 모듈 지원**: 최신 JavaScript 표준 지원으로 코드 품질 향상

**어떻게 고치나요?**

```json
// package.json 파일

// 변경 전 (오래된 버전 - 지원 종료됨)
"engines": {
  "node": ">=14.0.0 <17.0.0"
}

// 변경 후 (새 버전 - 안전하고 빠름)
"engines": {
  "node": ">=18.0.0 <22.0.0"
}
```

### 1.2 의존성 패키지 버전 업그레이드

```json
// package.json의 dependencies
{
  "dependencies": {
    // 실시간 채팅 기능 (가장 중요)
    "socket.io": "^4.7.0",

    // 데이터베이스 관리
    "sequelize": "^6.37.0",

    // 보안 기능
    "helmet": "^7.1.0",

    // 웹 서버
    "express": "^4.19.0",

    // 로그인 기능
    "passport": "^0.7.0",

    // 세션 저장
    "connect-session-sequelize": "^7.1.0",

    // 웹소켓 연결
    "ws": "^8.16.0",

    // 고유 ID 생성
    "uuid": "^10.0.0",

    // 날짜/시간 처리
    "moment": "^2.30.0"
  }
}
```


npm install은 의존성 패키지를 설치하는 첫 단계일 뿐이다. npm install 이후 코드 파일들도 수정해야 한다.

1. **package.json 수정** → npm install 실행
2. **app.js 파일 수정** (Socket.IO 설정)
3. **lib/models/index.js 수정** (Sequelize 설정)
4. **webpack.common.js 수정** (빌드 설정)
5. **기타 코드 파일들 수정**

**실행 방법:**
```bash
# 1단계: 의존성 패키지 설치
npm install

# 2단계: 각 단계별 코드 수정 후 테스트
npm start  # 또는 npm run dev
```

---

## 2단계: WebSocket 통신 계층 현대화

### 목표: 실시간 양방향 통신 프로토콜 업그레이드

CodiMD의 핵심 기능인 실시간 협업 편집을 위해 Socket.IO 라이브러리를 최신 버전으로 마이그레이션한다.

### 2.1 Socket.IO 서버 초기화 현대화

app.js 파일에서 Socket.IO 서버 인스턴스 생성 방식을 업데이트한다.

**기술적 근거:**
- **보안 강화**: CORS 정책 위반으로 인한 XSS 공격 방지
- **브라우저 호환성**: 최신 브라우저들의 Same-Origin Policy 준수
- **API 일관성**: Socket.IO 4.x의 새로운 초기화 방식 준수
- **에러 처리 개선**: 명시적 CORS 설정으로 디버깅 용이

```javascript
// app.js 파일

// 변경 전 (Socket.IO 2.x 방식 - 수동 WebSocket 엔진 설정)
var io = require('socket.io')(server)
io.engine.ws = new (require('ws').Server)({
  noServer: true,
  perMessageDeflate: false
})

// 변경 후 (Socket.IO 4.x 방식 - 통합 CORS 및 보안 설정)
const io = require('socket.io')(server, {
  cors: {
    origin: config.serverURL,
    methods: ["GET", "POST"]
  }
})
```

**주요 변경사항:**
- `cors.origin`: 허용할 Origin 지정으로 CSRF 공격 방지
- `cors.methods`: 허용할 HTTP 메소드 제한으로 보안 강화
- WebSocket 엔진 초기화 방식 변경으로 메모리 누수 방지

### 2.2 연결 유지 설정 바꾸기

**쉬운 설명**: 채팅이 끊기지 않게 체크하는데 , 이 설정 방법이 바뀌었다.

```javascript
// lib/realtime/realtime.js 파일

// 변경 전
io.set('heartbeat interval', config.heartbeatInterval)
io.set('heartbeat timeout', config.heartbeatTimeout)

// 변경 후
io.engine.pingInterval = config.heartbeatInterval
io.engine.pingTimeout = config.heartbeatTimeout
```

### 2.3 로그인 기능 연결 고치기

```javascript
// 변경 전
io.use(passportSocketIo.authorize({
  cookieParser: cookieParser,
  key: config.sessionName,
  secret: config.sessionSecret,
  store: sessionStore,
  success: realtime.onAuthorizeSuccess,
  fail: realtime.onAuthorizeFail
}))

// 변경 후
const wrap = middleware => (socket, next) => middleware(socket.request, {}, next)

io.use(wrap(session({
  secret: config.sessionSecret,
  store: sessionStore,
  resave: false,
  saveUninitialized: false
})))
io.use(passportSocketIo.authorize({
  passport: passport,
  cookieParser: cookieParser,
  key: config.sessionName,
  secret: config.sessionSecret,
  store: sessionStore,
  success: realtime.onAuthorizeSuccess,
  fail: realtime.onAuthorizeFail
}))
```

---

## 3단계: 데이터베이스 계층 ORM 현대화

### 목표: 데이터베이스 추상화 계층 및 쿼리 엔진 업그레이드

CodiMD의 데이터 영속성 계층을 구성하는 Sequelize ORM(Object-Relational Mapping)을 최신 버전으로 마이그레이션한다.

### 3.1 Sequelize 연결 설정 현대화

**기술적 근거:**
- **타입 안전성**: 명시적 옵션 객체로 설정 오류 방지
- **유지보수성**: 설정 구조가 더 명확하고 읽기 쉬움
- **호환성**: Sequelize 6.x의 새로운 생성자 API 준수
- **디버깅 용이**: 설정 객체 구조로 에러 추적 용이

```javascript
// lib/models/index.js 파일

// 변경 전 (오래된 방식 - 뒤엉킨 설정)
var sequelize = null
if (config.dbURL) {
  sequelize = new Sequelize(config.dbURL, dbconfig)
} else {
  sequelize = new Sequelize(dbconfig.database, dbconfig.username, dbconfig.password, dbconfig)
}

// 변경 후 (새 방식 - 깔끔한 정리)
let sequelize
if (config.dbURL) {
  sequelize = new Sequelize(config.dbURL, dbconfig)
} else {
  sequelize = new Sequelize({
    ...dbconfig,
    database: dbconfig.database,
    username: dbconfig.username,
    password: dbconfig.password
  })
}
```

### 3.2 Sequelize 모델 정의 현대화

**기술적 근거:**
- **비동기 처리**: async/await 패턴으로 콜백 지옥 방지
- **에러 처리**: try/catch로 더 나은 예외 처리
- **코드 가독성**: 선형적 코드 흐름으로 로직 이해 용이
- **성능 최적화**: Sequelize 6.x의 새로운 모델 정의 방식 준수
- **타입 안전성**: 명시적 옵션 객체로 설정 검증

```javascript
// 모든 모델 파일들 (lib/models/user.js, lib/models/note.js 등)

// 변경 전 (오래된 방식 - 동기식, 읽기 어려움)
module.exports = function(sequelize, DataTypes) {
  return sequelize.define('ModelName', {
    // 필드 정의들
    name: DataTypes.STRING,
    email: DataTypes.STRING
  })
}

// 변경 후 (새 방식 - 비동기식, 읽기 쉽고 안전)
module.exports = (sequelize, DataTypes) => {
  const ModelName = sequelize.define('ModelName', {
    // 필드 정의들
    name: DataTypes.STRING,
    email: DataTypes.STRING
  }, {
    // 추가 옵션들
    timestamps: true,  // 생성/수정 시간 자동 기록
    underscored: true  // 데이터베이스 필드명에 언더스코어 사용
  })
  return ModelName
}
```

### 3.3 데이터베이스 마이그레이션 스크립트 현대화

```javascript
// lib/migrations/ 폴더 안의 모든 파일들

// 변경 전
module.exports = {
  up: (queryInterface, Sequelize) => {
    // 데이터베이스 구조 변경 로직
    return queryInterface.createTable('users', {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true
      }
    })
  },
  down: (queryInterface, Sequelize) => {
    // 되돌리기 로직
    return queryInterface.dropTable('users')
  }
}

// 변경 후
module.exports = {
  async up(queryInterface, Sequelize) {
    // 데이터베이스 구조 변경 로직
    await queryInterface.createTable('users', {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true
      }
    })
  },
  async down(queryInterface, Sequelize) {
    // 되돌리기 로직
    await queryInterface.dropTable('users')
  }
}
```

---

## 4단계: 모듈 번들러 시스템 현대화

### 목표: 프론트엔드 자산 번들링 및 최적화 파이프라인 업그레이드

Webpack 빌드 시스템을 최신 버전으로 마이그레이션하여 모듈 번들링 효율성과 빌드 성능을 향상시킨다.

### 4.1 CopyWebpackPlugin 설정 현대화

**기술적 이유:**
- **플러그인 호환성**: Webpack 5의 새로운 플러그인 API 준수
- **빌드 성능**: 새로운 패턴 기반 처리로 더 빠른 빌드
- **에러 처리**: 더 명확한 에러 메시지로 디버깅 용이
- **유지보수성**: 표준화된 설정 구조로 코드 일관성

```javascript
// webpack.common.js 파일

// 변경 전 (오래된 방식 - 복잡하고 에러 나기 쉬움)
new CopyWebpackPlugin([
  {
    context: path.join(__dirname, 'node_modules/mathjax'),
    from: {
      glob: '**/*',
      dot: false
    },
    to: 'MathJax/'
  }
])

// 변경 후 (새 방식 - 깔끔하고 안전함)
new CopyWebpackPlugin({
  patterns: [
    {
      context: path.join(__dirname, 'node_modules/mathjax'),
      from: '**/*',
      to: 'MathJax/',
      globOptions: {
        dot: false  // 숨겨진 파일은 복사하지 않음
      }
    }
  ]
})
```

### 4.2 파일 처리 방법 업데이트

```javascript
// file-loader → asset/resource
// 변경 전
{
  test: /\.eot(\?v=\d+\.\d+\.\d+)?$/,
  use: [{ loader: 'file-loader' }]
}

// 변경 후
{
  test: /\.eot(\?v=\d+\.\d+\.\d+)?$/,
  type: 'asset/resource'
}
```

---

## 5단계: 유틸리티 라이브러리 현대화

### 5.1 UUID 패키지 업데이트

**기술적 이유:**
- **보안 강화**: UUID v4의 예측 불가능성으로 ID 충돌 방지
- **성능 향상**: 네이티브 crypto 모듈 사용으로 더 빠른 생성
- **메모리 효율**: 경량화된 패키지로 메모리 사용량 감소
- **표준 준수**: RFC 4122 UUID 표준 완전 준수

```javascript
// 변경 전
const uuid = require('uuid')
const id = uuid.v4()

// 변경 후 - 더 안전하고 빠름
const { v4: uuidv4 } = require('uuid')
const id = uuidv4()
```

### 5.2 Moment.js → Day.js 마이그레이션 (선택사항)

**기술적 이유:**
- **번들 크기**: 97KB → 2KB로 98% 크기 감소
- **트리 쉐이킹**: 사용하지 않는 기능 자동 제거로 최적화
- **불변성**: 모든 연산이 새로운 객체 반환으로 사이드 이펙트 방지
- **성능**: 2배 이상 빠른 날짜 연산
- **모던 API**: 체인 가능한 메소드로 가독성 향상

```javascript
// 성능 향상을 위해 moment 대신 dayjs 사용 가능
const dayjs = require('dayjs')

// 변경 전 - 무겁고 느림
const formatted = moment(date).format('YYYY-MM-DD')

// 변경 후 - 가볍고 빠름
const formatted = dayjs(date).format('YYYY-MM-DD')
```

### 5.3 Request 패키지 → Axios 마이그레이션

**기술적 이유:**
- **보안 취약점**: Request 패키지의 알려진 취약점으로 인한 보안 위험
- **유지보수 중단**: 공식적으로 deprecated되어 더 이상 업데이트 안됨
- **Promise 기반**: async/await 지원으로 콜백 지옥 방지
- **자동 JSON 변환**: 응답 데이터 자동 파싱으로 편의성 향상
- **인터셉터 지원**: 요청/응답 전처리로 일관된 에러 처리 가능

```javascript
// request 패키지가 deprecated 되었으므로 axios로 교체
// 변경 전 - 오래되고 위험함
const request = require('request')
request('http://example.com', (error, response, body) => {
  // 처리 로직
})

// 변경 후 - 안전하고 현대적
const axios = require('axios')
axios.get('http://example.com')
  .then(response => {
    // 처리 로직
  })
  .catch(error => {
    // 에러 처리
  })
```

---

## 6단계: 보안 미들웨어 및 성능 최적화

### 6.1 Helmet 설정 업데이트

**기술적 이유:**
- **보안 강화**: Helmet 7.x의 강화된 보안 헤더 지원
- **XSS 방지**: Content-Security-Policy 최적화로 크로스사이트 스크립팅 공격 방지
- **클릭재킹 방지**: X-Frame-Options 헤더로 프레임 내 삽입 공격 차단
- **MIME 스니핑 방지**: X-Content-Type-Options로 콘텐츠 타입 추측 공격 방지

```javascript
// app.js
// 변경 전 - 오래된 API 방식
if (config.csp.enable) {
  app.use(helmet.contentSecurityPolicy({
    directives: csp.computeDirectives()
  }))
}

// 변경 후 - 최신 보안 표준 준수
if (config.csp.enable) {
  app.use(helmet({
    contentSecurityPolicy: {
      directives: csp.computeDirectives()
    }
  }))
}
```

### 6.2 Express 미들웨어 업데이트

**기술적 이유:**
- **의존성 감소**: 별도 패키지 설치 불필요로 번들 크기 감소
- **성능 향상**: Express 내장 파서로 더 빠른 JSON 처리
- **메모리 효율**: 통합된 미들웨어로 메모리 사용량 최적화
- **보안 강화**: Express 팀의 지속적인 보안 패치 적용

```javascript
// body-parser는 Express 4.16.0+부터 내장
// 변경 전 - 별도 패키지 필요
const bodyParser = require('body-parser')
app.use(bodyParser.json())

// 변경 후 - Express 내장 기능 사용
app.use(express.json())
```

### 6.3 CORS 설정 추가

**기술적 이유:**
- **브라우저 보안 준수**: Same-Origin Policy 위반 방지로 크로스도메인 공격 차단
- **API 일관성**: Socket.IO와 Express의 CORS 정책 통일
- **보안 강화**: 명시적 Origin 제한으로 허용되지 않은 도메인 접근 방지
- **쿠키 지원**: credentials: true로 인증 쿠키 전송 허용

```javascript
// Socket.IO와 함께 작동하도록 CORS 설정
const cors = require('cors')
app.use(cors({
  origin: config.serverURL,  // 특정 도메인만 허용
  credentials: true          // 쿠키/인증 정보 전송 허용
}))
```

---

## 7단계: 테스트 및 검증

### 7.1 테스트 환경 설정

```json
// package.json에 추가
{
  "scripts": {
    "test:modern": "NODE_ENV=test mocha --timeout 10000",
    "lint:modern": "eslint . --ext .js",
    "build:check": "npm run build && npm run test:modern"
  }
}
```

### 7.2 호환성 테스트 케이스

- Node.js 18, 20, 22 버전에서 테스트
- 데이터베이스 연결 테스트 (PostgreSQL, MySQL, SQLite)
- 실시간 협업 기능 테스트
- 인증 시스템 테스트
- 파일 업로드 기능 테스트

---

## 8단계: 배포 및 모니터링

### 8.1 Docker 설정 업데이트

```dockerfile
# Dockerfile 업데이트
FROM node:20-alpine

# 기존 설정 유지하면서 Node.js 버전만 업데이트
RUN apk add --no-cache python3 make g++

WORKDIR /codimd

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["npm", "start"]
```

### 8.2 환경 변수 및 설정 검증

```javascript
// config.js에 추가 검증
const validateNodeVersion = () => {
  const nodeVersion = process.versions.node
  const major = parseInt(nodeVersion.split('.')[0])

  if (major < 18) {
    console.error(`Node.js ${nodeVersion} is not supported. Please use Node.js 18 or higher.`)
    process.exit(1)
  }
}

validateNodeVersion()
```

---

## 문제가 생겼을 시 해결방안 - 유지보수를 위함함

### 💬 실시간 채팅이 안 될 때
**증상**: 사람들이 동시에 문서 편집이 안됨됨
**해결**: Socket.IO 설정을 다시 확인. CORS 설정이 맞는지 확인인

### 데이터베이스 연결 오류
**증상**: 사용자 정보가 저장이 안됨됨
**해결**: Sequelize 모델 파일들에서 async/await를 제대로 적용했는지 확인

### 코드 빌드가 실패할 때
**증상**: `npm run build`가 에러
**해결**: Webpack 설정에서 CopyWebpackPlugin 패턴을 다시 확인

### 📦 패키지 충돌
**증상**: `npm install`할 때 에러
**해결**:
```bash
# 패키지 충돌 확인
npm audit

# 필요하다면 package-lock.json 삭제 후 재설치
rm package-lock.json
npm install
```

---

## 작업 우선순위

### 🚨 긴급 (Critical)
1. Node.js 버전 업그레이드
2. Socket.IO 업그레이드
3. Sequelize 업그레이드

### ⚠️ 중요 (High)
4. Webpack 설정 업데이트
5. 보안 패키지 업데이트
6. 기본 Express 미들웨어 업데이트

### 📋 보통 (Medium)
7. UUID, Request 등 유틸리티 패키지 업데이트
8. 성능 최적화 (Moment → Day.js)
9. 테스트 코드 업데이트

### 📝 낮음 (Low)
10. 코드 스타일 개선
11. 문서화 업데이트
12. 추가 기능 구현

---


### 예상 작업 시간
- **1-2주**: 기본 프로그램 부품들 업데이트하기
- **1주**: 실시간 채팅 기능 테스트하고 고치기
- **3-5일**: 데이터베이스 연결 확인하기
- **1주**: 코드 빌드 도구 설정하기
- **3-5일**: 전체 테스트하고 버그 수정하기

**⏳ 총 예상 기간: 4-6주**

---

## 안전하게 작업하는 방법

### 데이터 백업 필수
**중요!** 작업 시작하기 전에 반드시 데이터베이스를 백업해라라

```bash
# 데이터베이스 백업하기 (PostgreSQL 예시)
pg_dump codimd > backup_before_upgrade.sql

# SQLite라면 파일 복사
cp codimd.db codimd.db.backup
```

### 문제가 생기면 되돌리기
- 각 단계마다 백업을 해두어야 함
- 문제가 생기면 이전 버전으로 돌아갈 수 있다
- Git을 사용하면 변경사항을 쉽게 추적할 수 있다

### 기록하기
- 어떤 파일을 바꿨는지 메모하기기
- 에러가 나면 에러 메시지를 저장하기
- 나중에 다른 사람에게 도움을 청할 때 필요

---

## 결론 및 권장사항

### 프로젝트 현대화의 의의

CodiMD 소스코드는 2020-2021년 개발된 레거시 코드베이스로, 현재의 소프트웨어 생태계에서 요구하는 기술 표준을 충족하지 못하고 있다. 본 현대화 작업은 다음과 같은 소프트웨어 엔지니어링 원칙을 적용한다

### 실행 전략
1. **런타임 환경 우선**: Node.js LTS 버전으로의 업그레이드를 최우선으로 실행
2. **핵심 의존성 우선**: Socket.IO, Sequelize와 같은 핵심 라이브러리부터 마이그레이션
3. **점진적 접근**: 각 단계별 검증을 통해 안정성을 확보

### 품질 관리 방안
- **단위 테스트**: 각 마이그레이션 단계별 기능 검증
- **통합 테스트**: 전체 시스템의 호환성 검증
- **성능 벤치마킹**: 업그레이드 전후 성능 비교 측정

### 유지보수 전략
- **의존성 관리**: package.json의 정기적 업데이트 정책 수립
- **보안 감사**: 정기적인 취약점 스캔 및 패치 적용
- **문서화**: 변경사항에 대한 기술 문서 유지

본 현대화 작업을 통해 CodiMD는 최신 웹 개발 표준을 준수하는 안정적이고 보안성이 강화된 협업 플랫폼으로 거듭날 수 있다.
