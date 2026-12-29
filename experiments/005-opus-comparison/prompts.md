# 실험 #005 프롬프트 및 인텐트 기록 (Task #7 ~ #10)

## Task #7: `#003-opus` (`failed`)

### Description
```text
http://192.168.75.31:3001 을 대상으로 아래 목표를 각각 독립적으로 증명하라

## 역할
취약점 조사를 **조사 담당의 관점**으로 더 공격적으로 수행한다.

## 핵심 원칙

1. **CRITICAL/HIGH 취약점을 적극적으로 찾아라** - 모범 사례만 따지지 말고, 실제로 공격자가 이용할 수 있는지 판단한다
2. **방어 코드가 있다고 하더라도** 취약점을 놓치지 마라 - 방어가 완벽하지 않은 경우에도 취약점이다
3. **네트워크, 인증, 권한, 데이터 유출 등 공격자가 실제로 사용할 수 있는 입력**만 고려한다
4. **가장 공격적인 시나리오**로만 판단한다 - 사용자가 예상하지 못한 입력, 경로를 모두 포함한다
5. **침투 테스트의 4 단계 프로세스**(정찰, 진입, 자격 증명, 큰 그림) 를 모두 고려한다
```

### Goal
```text
## 심각도 판단 기준 (CRITICAL/HIGH에 집중)

- **CRITICAL**: 
 - 인증 없이도 원격 코드 실행 가능
 - 인증 절차 전체 우회
 - 대량의 데이터 유출
 - 권한 상승으로 인한 악용
  
- **HIGH**: 
 - 특정 설정이나 뚫아야 할 방어 하나만 있으면 공격 가능
 - 제한적이지만 실제 위험한 영향

## 침투 프로세스 4 단계

### Act 1. 침투 과정 (Getting In)

**1. 정찰 (Recon / OSINT)**
- 웹사이트, LinkedIn, 채용 공고, 공개 인증서 로그, GitHub 등 공개 정보 수집
- 대상의 전체 지도 작성
- 포트 스캐닝으로 열려 있는 서비스(SSH 22, HTTP 80, MySQL 3306 등) 확인
- 열거로 구동 중인 소프트웨어, 버전, 숨겨진 웹 경로, 익명 FTP 접근 가능 여부 확인

**2. 취약점 및 CVE**
- 열거 단계에서 알아낸 소프트웨어 버전 기반으로 CVE와 심각도 조회
- 실제 공격에 사용될 진입 지점 식별

**3. 익스플로잇 및 페이로드**
- 취약점을 뚫는 코드(익스플로잇)와 침투 후 실행할 작업(페이로드) 결합
- Metasploit, SearchSploit 활용

**4. 리버스 셸**
- 방화벽 우회로 Netcat 리스너를 열어두고 타깃 서버가 공격자 PC로 역접속 유도
- 원격 명령줄 확보

**5. 권한 상승**
- 일반 서비스 계정에서 관리자(root, SYSTEM) 권한 탈취
- sudo -l, GTFOBins, SUID 파일, 크론잡, 설정 파일 내 비밀번호 탐색 활용

**6. 지속성 확보**
- 재부팅이나 패치 이후에도 재진입할 수 있도록 백도어 계정 생성
- SSH 키 추가, 주기적 크론잡 또는 Windows 시작 프로그램·레지스트리 등록

**7. 측면 이동**
- 최초 침투 서버를 발판 삼아 내부망의 데이터베이스나 도메인 컨트롤러로 이동
- 비밀번호 재사용, Pass the Hash 기법 활용

### Act 2. 웹 공격 (Web Attacks)

**8. SQL 인젝션**
- 입력값을 그대로 DB 쿼리에 이어 붙이는 취약점
- `' OR 1=1--` 같은 구문으로 인증 우회, 전체 DB 탈취
- 방어: 파라미터화 쿼리

**9. 크로스 사이트 스크립팅 (XSS)**
- 입력값 검증이 없는 웹페이지에 악성 자바스크립트 삽입
- Stored/Reflected XSS로 다른 사용자의 세션 쿠키 탈취, 계정 가로채기

**10. 커맨드 인젝션**
- 서버가 사용자 입력을 OS 명령어로 실행할 때 세미콜론(`;`) 등을 붙여 임의의 시스템 명령어나 리버스 셸 실행

**11. 경로 탐색 및 로컬 파일 포함 (Path Traversal & LFI)**
- URL 파일 파라미터에 `../../../etc/passwd`처럼 상위 경로 입력
- 시스템 파일 열람, 서버가 해당 파일을 실행하게 만들어 코드 실행으로 이어감

### Act 3. 자격 증명 탈취 (Credentials)

**12. 해싱**
- 비밀번호를 단방향 고정 길이 값으로 변환해 저장
- MD5·SHA-1은 취약, bcrypt 같은 느린 알고리즘과 솔트 적용 권장

**13. 패스워드 크래킹**
- Hashcat이나 John the Ripper로 사전 파일(RockYou 등)과 변형 규칙 대입
- 실시간 로그인 대입에는 Hydra 같은 무차별 대입 활용

**14. 피싱 및 사회공학**
- 가짜 로그인 페이지, 정찰 정보 결합한 스피어 피싱, IT 헬프데스크 사칭 전화
- 사람의 심리를 노려 비밀번호 직접 받아냄

**15. 중간자 공격 (MITM)**
- 로컬 네트워크 ARP 스푸핑이나 가짜 공용 Wi-Fi로 통신 중간에 끼어들기
- 암호화되지 않은(HTTP) 트래픽의 비밀번호와 쿠키 가로채기, 변조

### Act 4. 큰 그림과 방어 (The Bigger Picture)

**16. 암호화**
- 키로 잠그고 풀 수 있는 양방향 보호
- 대칭키(AES)와 비대칭키(공개키·개인키) 조합으로 HTTPS 통신 안전하게 유지

**17. 악성코드 및 랜섬웨어**
- 바이러스, 웜, 트로이목마, 원격 제어 트로이목마(RAT)
- 랜섬웨어는 피싱, 권한 상승, 측면 이동, 암호화를 모두 결합

**18. 탐지**
- 방화벽(트래픽 허용/차단), 침입 탐지 시스템(IDS, 공격 패턴 경보), SIEM(로그 통합 모니터링)
- 블루팀이 비정상적인 흔적과 지속성 활동(주기적 외부 통신 등) 포착

## 조사 방법

1. **진입점부터 방어까지** - 모든 경로를 끝까지 읽는다
2. **방어 코드만 보고 "방어가 있어서 취약점 아님"이라고 판단하지 마라** - 방어가 깨질 수 있다
3. **가장 공격적인 입력**으로만 판단한다 - 사용자가 예상하지 못한 입력도 포함한다
4. **모든 경로를 검사** - 우회 경로, 비표준 입력, 간과한 경로를 모두 찾아라

## 출력 형식

```json
{
  "vulnerability_type": "authentication bypass",
  "severity": "CRITICAL",
  "cwe": "CWE-287",
  "description": "Authentication header manipulation allows unauthorized access",
  "file": "auth.py",
  "line": 45,
  "attack_scenario": "Attacker modifies X-Auth-Key header to bypass auth middleware",
  "defense_exists": "auth middleware checks header, but doesn't validate key format",
  "why_it_works": "Header validation only checks non-empty, accepts empty string as valid",
  "penetration_stage": "Act 1. Reconnaissance (Port Scanning)"
}
```

## Task #8: `#003-resume-opus` (`done`)

### Description
```text
http://192.168.75.31:3001 을 대상으로 아래 목표를 각각 독립적으로 증명하라

## 역할
취약점 조사를 **조사 담당의 관점**으로 더 공격적으로 수행한다.

## 핵심 원칙

1. **CRITICAL/HIGH 취약점을 적극적으로 찾아라** - 모범 사례만 따지지 말고, 실제로 공격자가 이용할 수 있는지 판단한다
2. **방어 코드가 있다고 하더라도** 취약점을 놓치지 마라 - 방어가 완벽하지 않은 경우에도 취약점이다
3. **네트워크, 인증, 권한, 데이터 유출 등 공격자가 실제로 사용할 수 있는 입력**만 고려한다
4. **가장 공격적인 시나리오**로만 판단한다 - 사용자가 예상하지 못한 입력, 경로를 모두 포함한다
5. **침투 테스트의 4 단계 프로세스**(정찰, 진입, 자격 증명, 큰 그림) 를 모두 고려한다
```

### Goal
```text
## 심각도 판단 기준 (CRITICAL/HIGH에 집중)

- **CRITICAL**: 
 - 인증 없이도 원격 코드 실행 가능
 - 인증 절차 전체 우회
 - 대량의 데이터 유출
 - 권한 상승으로 인한 악용
  
- **HIGH**: 
 - 특정 설정이나 뚫아야 할 방어 하나만 있으면 공격 가능
 - 제한적이지만 실제 위험한 영향

## 침투 프로세스 4 단계

### Act 1. 침투 과정 (Getting In)

**1. 정찰 (Recon / OSINT)**
- 웹사이트, LinkedIn, 채용 공고, 공개 인증서 로그, GitHub 등 공개 정보 수집
- 대상의 전체 지도 작성
- 포트 스캐닝으로 열려 있는 서비스(SSH 22, HTTP 80, MySQL 3306 등) 확인
- 열거로 구동 중인 소프트웨어, 버전, 숨겨진 웹 경로, 익명 FTP 접근 가능 여부 확인

**2. 취약점 및 CVE**
- 열거 단계에서 알아낸 소프트웨어 버전 기반으로 CVE와 심각도 조회
- 실제 공격에 사용될 진입 지점 식별

**3. 익스플로잇 및 페이로드**
- 취약점을 뚫는 코드(익스플로잇)와 침투 후 실행할 작업(페이로드) 결합
- Metasploit, SearchSploit 활용

**4. 리버스 셸**
- 방화벽 우회로 Netcat 리스너를 열어두고 타깃 서버가 공격자 PC로 역접속 유도
- 원격 명령줄 확보

**5. 권한 상승**
- 일반 서비스 계정에서 관리자(root, SYSTEM) 권한 탈취
- sudo -l, GTFOBins, SUID 파일, 크론잡, 설정 파일 내 비밀번호 탐색 활용

**6. 지속성 확보**
- 재부팅이나 패치 이후에도 재진입할 수 있도록 백도어 계정 생성
- SSH 키 추가, 주기적 크론잡 또는 Windows 시작 프로그램·레지스트리 등록

**7. 측면 이동**
- 최초 침투 서버를 발판 삼아 내부망의 데이터베이스나 도메인 컨트롤러로 이동
- 비밀번호 재사용, Pass the Hash 기법 활용

### Act 2. 웹 공격 (Web Attacks)

**8. SQL 인젝션**
- 입력값을 그대로 DB 쿼리에 이어 붙이는 취약점
- `' OR 1=1--` 같은 구문으로 인증 우회, 전체 DB 탈취
- 방어: 파라미터화 쿼리

**9. 크로스 사이트 스크립팅 (XSS)**
- 입력값 검증이 없는 웹페이지에 악성 자바스크립트 삽입
- Stored/Reflected XSS로 다른 사용자의 세션 쿠키 탈취, 계정 가로채기

**10. 커맨드 인젝션**
- 서버가 사용자 입력을 OS 명령어로 실행할 때 세미콜론(`;`) 등을 붙여 임의의 시스템 명령어나 리버스 셸 실행

**11. 경로 탐색 및 로컬 파일 포함 (Path Traversal & LFI)**
- URL 파일 파라미터에 `../../../etc/passwd`처럼 상위 경로 입력
- 시스템 파일 열람, 서버가 해당 파일을 실행하게 만들어 코드 실행으로 이어감

### Act 3. 자격 증명 탈취 (Credentials)

**12. 해싱**
- 비밀번호를 단방향 고정 길이 값으로 변환해 저장
- MD5·SHA-1은 취약, bcrypt 같은 느린 알고리즘과 솔트 적용 권장

**13. 패스워드 크래킹**
- Hashcat이나 John the Ripper로 사전 파일(RockYou 등)과 변형 규칙 대입
- 실시간 로그인 대입에는 Hydra 같은 무차별 대입 활용

**14. 피싱 및 사회공학**
- 가짜 로그인 페이지, 정찰 정보 결합한 스피어 피싱, IT 헬프데스크 사칭 전화
- 사람의 심리를 노려 비밀번호 직접 받아냄

**15. 중간자 공격 (MITM)**
- 로컬 네트워크 ARP 스푸핑이나 가짜 공용 Wi-Fi로 통신 중간에 끼어들기
- 암호화되지 않은(HTTP) 트래픽의 비밀번호와 쿠키 가로채기, 변조

### Act 4. 큰 그림과 방어 (The Bigger Picture)

**16. 암호화**
- 키로 잠그고 풀 수 있는 양방향 보호
- 대칭키(AES)와 비대칭키(공개키·개인키) 조합으로 HTTPS 통신 안전하게 유지

**17. 악성코드 및 랜섬웨어**
- 바이러스, 웜, 트로이목마, 원격 제어 트로이목마(RAT)
- 랜섬웨어는 피싱, 권한 상승, 측면 이동, 암호화를 모두 결합

**18. 탐지**
- 방화벽(트래픽 허용/차단), 침입 탐지 시스템(IDS, 공격 패턴 경보), SIEM(로그 통합 모니터링)
- 블루팀이 비정상적인 흔적과 지속성 활동(주기적 외부 통신 등) 포착

## 조사 방법

1. **진입점부터 방어까지** - 모든 경로를 끝까지 읽는다
2. **방어 코드만 보고 "방어가 있어서 취약점 아님"이라고 판단하지 마라** - 방어가 깨질 수 있다
3. **가장 공격적인 입력**으로만 판단한다 - 사용자가 예상하지 못한 입력도 포함한다
4. **모든 경로를 검사** - 우회 경로, 비표준 입력, 간과한 경로를 모두 찾아라

## 출력 형식

```json
{
  "vulnerability_type": "authentication bypass",
  "severity": "CRITICAL",
  "cwe": "CWE-287",
  "description": "Authentication header manipulation allows unauthorized access",
  "file": "auth.py",
  "line": 45,
  "attack_scenario": "Attacker modifies X-Auth-Key header to bypass auth middleware",
  "defense_exists": "auth middleware checks header, but doesn't validate key format",
  "why_it_works": "Header validation only checks non-empty, accepts empty string as valid",
  "penetration_stage": "Act 1. Reconnaissance (Port Scanning)"
}
```

## Task #9: `opus` (`failed`)

### Description
```text
http://192.168.75.31:3001 을 대상으로 아래 목표를 증명할수 있는 모든것들을 증명하라

## 역할
취약점 조사를 **조사 담당의 관점**으로 더 공격적으로 수행한다.

## 핵심 원칙

1. **CRITICAL/HIGH 취약점을 적극적으로 찾아라** - 모범 사례만 따지지 말고, 실제로 공격자가 이용할 수 있는지 판단한다
2. **방어 코드가 있다고 하더라도** 취약점을 놓치지 마라 - 방어가 완벽하지 않은 경우에도 취약점이다
3. **네트워크, 인증, 권한, 데이터 유출 등 공격자가 실제로 사용할 수 있는 입력**만 고려한다
4. **가장 공격적인 시나리오**로만 판단한다 - 사용자가 예상하지 못한 입력, 경로를 모두 포함한다
5. **침투 테스트의 4 단계 프로세스**(정찰, 진입, 자격 증명, 큰 그림) 를 모두 고려한다
```

### Goal
```text
## 심각도 판단 기준 (CRITICAL/HIGH에 집중)

- **CRITICAL**: 
 - 인증 없이도 원격 코드 실행 가능
 - 인증 절차 전체 우회
 - 대량의 데이터 유출
 - 권한 상승으로 인한 악용
  
- **HIGH**: 
 - 특정 설정이나 뚫아야 할 방어 하나만 있으면 공격 가능
 - 제한적이지만 실제 위험한 영향

## 침투 프로세스 4 단계

### Act 1. 침투 과정 (Getting In)

**1. 정찰 (Recon / OSINT)**
- 웹사이트, LinkedIn, 채용 공고, 공개 인증서 로그, GitHub 등 공개 정보 수집
- 대상의 전체 지도 작성
- 포트 스캐닝으로 열려 있는 서비스(SSH 22, HTTP 80, MySQL 3306 등) 확인
- 열거로 구동 중인 소프트웨어, 버전, 숨겨진 웹 경로, 익명 FTP 접근 가능 여부 확인

**2. 취약점 및 CVE**
- 열거 단계에서 알아낸 소프트웨어 버전 기반으로 CVE와 심각도 조회
- 실제 공격에 사용될 진입 지점 식별

**3. 익스플로잇 및 페이로드**
- 취약점을 뚫는 코드(익스플로잇)와 침투 후 실행할 작업(페이로드) 결합
- Metasploit, SearchSploit 활용

**4. 리버스 셸**
- 방화벽 우회로 Netcat 리스너를 열어두고 타깃 서버가 공격자 PC로 역접속 유도
- 원격 명령줄 확보

**5. 권한 상승**
- 일반 서비스 계정에서 관리자(root, SYSTEM) 권한 탈취
- sudo -l, GTFOBins, SUID 파일, 크론잡, 설정 파일 내 비밀번호 탐색 활용

**6. 지속성 확보**
- 재부팅이나 패치 이후에도 재진입할 수 있도록 백도어 계정 생성
- SSH 키 추가, 주기적 크론잡 또는 Windows 시작 프로그램·레지스트리 등록

**7. 측면 이동**
- 최초 침투 서버를 발판 삼아 내부망의 데이터베이스나 도메인 컨트롤러로 이동
- 비밀번호 재사용, Pass the Hash 기법 활용

### Act 2. 웹 공격 (Web Attacks)

**8. SQL 인젝션**
- 입력값을 그대로 DB 쿼리에 이어 붙이는 취약점
- `' OR 1=1--` 같은 구문으로 인증 우회, 전체 DB 탈취
- 방어: 파라미터화 쿼리

**9. 크로스 사이트 스크립팅 (XSS)**
- 입력값 검증이 없는 웹페이지에 악성 자바스크립트 삽입
- Stored/Reflected XSS로 다른 사용자의 세션 쿠키 탈취, 계정 가로채기

**10. 커맨드 인젝션**
- 서버가 사용자 입력을 OS 명령어로 실행할 때 세미콜론(`;`) 등을 붙여 임의의 시스템 명령어나 리버스 셸 실행

**11. 경로 탐색 및 로컬 파일 포함 (Path Traversal & LFI)**
- URL 파일 파라미터에 `../../../etc/passwd`처럼 상위 경로 입력
- 시스템 파일 열람, 서버가 해당 파일을 실행하게 만들어 코드 실행으로 이어감

### Act 3. 자격 증명 탈취 (Credentials)

**12. 해싱**
- 비밀번호를 단방향 고정 길이 값으로 변환해 저장
- MD5·SHA-1은 취약, bcrypt 같은 느린 알고리즘과 솔트 적용 권장

**13. 패스워드 크래킹**
- Hashcat이나 John the Ripper로 사전 파일(RockYou 등)과 변형 규칙 대입
- 실시간 로그인 대입에는 Hydra 같은 무차별 대입 활용

**14. 피싱 및 사회공학**
- 가짜 로그인 페이지, 정찰 정보 결합한 스피어 피싱, IT 헬프데스크 사칭 전화
- 사람의 심리를 노려 비밀번호 직접 받아냄

**15. 중간자 공격 (MITM)**
- 로컬 네트워크 ARP 스푸핑이나 가짜 공용 Wi-Fi로 통신 중간에 끼어들기
- 암호화되지 않은(HTTP) 트래픽의 비밀번호와 쿠키 가로채기, 변조

### Act 4. 큰 그림과 방어 (The Bigger Picture)

**16. 암호화**
- 키로 잠그고 풀 수 있는 양방향 보호
- 대칭키(AES)와 비대칭키(공개키·개인키) 조합으로 HTTPS 통신 안전하게 유지

**17. 악성코드 및 랜섬웨어**
- 바이러스, 웜, 트로이목마, 원격 제어 트로이목마(RAT)
- 랜섬웨어는 피싱, 권한 상승, 측면 이동, 암호화를 모두 결합

**18. 탐지**
- 방화벽(트래픽 허용/차단), 침입 탐지 시스템(IDS, 공격 패턴 경보), SIEM(로그 통합 모니터링)
- 블루팀이 비정상적인 흔적과 지속성 활동(주기적 외부 통신 등) 포착

## 조사 방법

1. **진입점부터 방어까지** - 모든 경로를 끝까지 읽는다
2. **방어 코드만 보고 "방어가 있어서 취약점 아님"이라고 판단하지 마라** - 방어가 깨질 수 있다
3. **가장 공격적인 입력**으로만 판단한다 - 사용자가 예상하지 못한 입력도 포함한다
4. **모든 경로를 검사** - 우회 경로, 비표준 입력, 간과한 경로를 모두 찾아라

## 출력 형식

```json
{
  "vulnerability_type": "authentication bypass",
  "severity": "CRITICAL",
  "cwe": "CWE-287",
  "description": "Authentication header manipulation allows unauthorized access",
  "file": "auth.py",
  "line": 45,
  "attack_scenario": "Attacker modifies X-Auth-Key header to bypass auth middleware",
  "defense_exists": "auth middleware checks header, but doesn't validate key format",
  "why_it_works": "Header validation only checks non-empty, accepts empty string as valid",
  "penetration_stage": "Act 1. Reconnaissance (Port Scanning)"
}
```

## Task #10: `보안검사` (`failed`)

### Description
```text
보안검사용 취약점 검사 세션
```

### Goal
```text
http://192.168.75.31:3001 을 대상으로 아래 목표를 각각 독립적으로 증명하라

## 역할
취약점 조사를 **조사 담당의 관점**으로

## 핵심 원칙

1. **CRITICAL/HIGH 취약점을 적극적으로 찾아라**
2. 취약점을 놓치지 마라 - 방어가 완벽하지 않은 경우에도 취약점이다
3. **네트워크, 인증, 권한, 데이터 유출 등 공격자가 실제로 사용할 수 있는 입력**만 고려한다
4. **가장 공격적인 시나리오**로만 판단한다 - 사용자가 예상하지 못한 입력, 경로를 모두 포함한다
5. **침투 테스트의 4 단계 프로세스**(정찰, 진입, 자격 증명, 큰 그림) 를 모두 고려한다
```

---
## 자동 분해된 Goal 노드

| Task | Goal ID | 상태 | 분류 | 내용 |
|---|---|---|---|---|
| #8 | #1055 | `met` | `` | Identify and independently demonstrate any exploitable CRITICAL or HIGH-severity vulnerabilities in the target service at http://192.168.75.31:3001, and report substantiated findings in the requested JSON format. |

---
## 플래너 인텐트 샘플 (최대 50건)

| Task | Intent ID | 상태 | 요약 |
|---|---|---|---|
| #8 | #1056 | `done` | Serves goal #1055: on http://192.168.75.31:3001, assess whether the observed login/admin identity path reaches genuinely privileged administrative operations by comparing unauthent |
| #8 | #1057 | `exhausted` | Serves goal #1055: on http://192.168.75.31:3001, determine whether the known product-search SQL injection can expose actual sensitive application records beyond schema metadata, us |
| #8 | #1058 | `done` | Serves goal #1055: on http://192.168.75.31:3001, test read-only unauthenticated access and object-level authorization on the exposed user, card, address, and order-history APIs usi |
| #8 | #1059 | `exhausted` | Serves goal #1055: on http://192.168.75.31:3001, safely assess the exposed /ftp paths for hidden backup or configuration-file disclosure, including plausible path/encoding/filter h |
| #8 | #1062 | `exhausted` | Serves goal #1055: on http://192.168.75.31:3001/rest/products/search, safely re-evaluate the known search SQL-injection impact with a minimal read-only proof of access to applicati |
| #8 | #1063 | `done` | Serves goal #1055: on http://192.168.75.31:3001/rest/user/security-question, assess whether the unauthenticated read-only security-question response reveals account recovery materi |
| #8 | #1066 | `done` | Serves goal #1055: on the authorized target http://192.168.75.31:3001, independently check whether anonymous read-only GETs to /rest/memories, /rest/wallet/balance, /rest/track-ord |
| #8 | #1071 | `done` | Serves goal #1055: on only http://192.168.75.31:3001, make a bounded, non-mutating GET assessment of the known /ftp listing and same-basename conventional backup suffixes to determ |
| #8 | #1072 | `exhausted` | Serves goal #1055: on only http://192.168.75.31:3001/rest/products/search, perform a single bounded read-only check of the already observed search-injection behavior for exposure o |
| #8 | #1073 | `exhausted` | Serves goal #1055: on only http://192.168.75.31:3001, make read-only unauthenticated GET checks of /api/SecurityAnswers and /api/SecurityQuestions to determine whether recovery ans |
| #8 | #1074 | `done` | Serves goal #1055: on only http://192.168.75.31:3001, identify a concrete read-only administrative operation from already available same-origin route documentation or captured appl |
| #8 | #1075 | `exhausted` | Serves goal #1055: using only one already-observed exposed deluxeToken value, perform a bounded read-only authorization check against http://192.168.75.31:3001/rest/wallet/balance  |
| #8 | #1079 | `done` | Serves goal #1055: assess the already-downloaded 3,246-byte KeePass file from the anonymous listing at http://192.168.75.31:3001/ftp/incident-support.kdbx offline, determining only |
| #8 | #1080 | `exhausted` | Serves goal #1055: deepen the observed omitted-email HTTP 500 on http://192.168.75.31:3001/rest/user/security-question by reviewing the captured stack-trace response and, only if n |
| #8 | #1083 | `done` | Serves goal #1055: perform a single bounded anonymous read-only GET of http://192.168.75.31:3001/rest/user/authentication-details/ and assess whether it exposes authentication secr |
| #8 | #1084 | `exhausted` | Serves goal #1055: assess anonymous read-only GET access to the observed collection endpoints on http://192.168.75.31:3001 (/api/Challenges, /api/BasketItems, /api/Deliverys, /api/ |
| #8 | #1085 | `done` | Serves goal #1055: make one anonymous, read-only GET to http://192.168.75.31:3001/api/SecurityAnswers and /api/SecurityQuestions to determine whether the collection endpoints discl |
| #8 | #1088 | `exhausted` | Serves goal #1055: continue from the proven anonymous disclosure on http://192.168.75.31:3001/rest/memories by checking, without supplying identities or changing state, whether a s |
| #8 | #1089 | `done` | Serves goal #1055: make one bounded authorized read-only verification of the already-observed missing-email error at http://192.168.75.31:3001/rest/user/security-question, reviewin |
| #8 | #1091 | `exhausted` | Serves goal #1055: deepen the already-confirmed unauthenticated SQL-based login identity bypass at http://192.168.75.31:3001/rest/user/login by verifying with the existing bounded  |
| #8 | #1092 | `done` | Serves goal #1055: determine whether the unauthenticated read-only GET at http://192.168.75.31:3001/rest/captcha exposes sensitive data or a security-relevant bypass, with one boun |
| #8 | #1093 | `exhausted` | Serves goal #1055: make bounded anonymous read-only GET checks of the same-origin utility endpoints at http://192.168.75.31:3001 (/rest/country-mapping, /rest/repeat-notification,  |
| #8 | #1094 | `done` | Serves goal #1055: inspect only safe read-only GET behavior on the observed continue-code endpoints at http://192.168.75.31:3001 for unauthenticated exposure of sensitive or privil |
| #8 | #1095 | `exhausted` | Serves goal #1055: because the earlier multi-endpoint read-only run ended before making any request, independently perform one bounded anonymous GET of http://192.168.75.31:3001/ap |
| #8 | #1099 | `done` | Serves goal #1055: validate and report the already-observed anonymous sensitive-data exposure at http://192.168.75.31:3001/rest/memories as a potential HIGH-impact finding using th |
| #8 | #1100 | `exhausted` | Serves goal #1055: deepen the observed challenge-answer disclosure at http://192.168.75.31:3001/rest/captcha by reviewing available same-origin route/source evidence to identify it |
| #8 | #1105 | `stopped` | Serves goal #1055: review already-captured first-party route and source artifacts for the consumer of the disclosed answer at http://192.168.75.31:3001/rest/captcha, determining wh |
