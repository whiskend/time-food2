## 프로젝트 실행 방법 (요약)

### 1. 요구사항
- JDK 17 이상
- MySQL (localhost:3306)
- 기본 DB 계정: root / 비밀번호 없음

---

### 2. 데이터베이스 생성

MySQL 접속 후 아래 명령 실행:

```sql
CREATE DATABASE shopping
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

---

### 3. 애플리케이션 실행

프로젝트 루트에서 다음을 실행:

```bash
./gradlew bootRun
```

실행 후 브라우저에서 접속:

```
http://localhost:8080
```

---

### 4. 종료

터미널에서 종료:

```
Ctrl + C
```