# 학습지원.apk 설치 가이드 (v1.5.7)

최종 갱신: 2026-12-31

학습지원 앱(`학습지원.apk`) 설치 및 네트워크 허용 설정 안내입니다. 바쁘신 중에도 확인해 주셔서 감사합니다.

설치는 **방법 1(기본)** 을 먼저 시도해 주시고, 폰에서 설치가 막히면 **방법 2(PC에서 adb 설치)** 를 따라 해 주세요. 아래 허용(ALLOW) 목록은 기기(공신폰) 네트워크에 등록해 주시면 됩니다.

---

## 1. 앱 정보

| 항목 | 내용 |
|---|---|
| 파일 이름 | `학습지원.apk` (다운로드 링크에서 받으면 `studysupport-v1.5.7.apk` 로 저장됨 — 같은 파일) |
| 앱 버전 | **v1.5.7** (`versionCode 20`) |
| 패키지 이름 | `com.junhojay0102.studysupport` |
| 파일 크기 | 2,482,671 bytes (약 2.37 MB) |
| SHA256 | `4529738c36a4561a0d61d370a694c75d2eeb7951e66f51775ec304a8ecfce017` |
| 요구 사항 | Android 8.0(API 26) 이상 |
| 서명 | 앱 서명 키로 서명된 파일 |

**다운로드:** [studysupport-v1.5.7.apk (학습지원 v1.5.7)](https://github.com/junhojay0102/install/releases/download/studysupport-v1.5.7/studysupport-v1.5.7.apk) — 받은 뒤 원하시면 이름을 `학습지원.apk` 로 바꾸셔도 됩니다.

릴리스 페이지: https://github.com/junhojay0102/install/releases/tag/studysupport-v1.5.7

**v1.5.7 변경 내용:** 푸시 알림(FCM) 통합 — 알림 채널 `ningning_alerts` 추가, 앱이 FCM 토큰을 서버(`/study/api/fcm-token`)에 자동 등록합니다.

**다운로드한 파일이 같은지 확인하려면** (선택):

- Windows PowerShell: `Get-FileHash .\studysupport-v1.5.7.apk -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 studysupport-v1.5.7.apk`

결과가 위 SHA256 값과 같으면 정상 파일입니다.

---

## 2. 설치 방법 1 — 기본 (브라우저에서 다운로드 후 설치)

1. 폰 브라우저에서 위 **다운로드** 링크를 열어 주세요. (또는 PC에서 받아 폰으로 옮기셔도 됩니다.)
2. 내려받은 `studysupport-v1.5.7.apk` (= `학습지원.apk`)를 알림창이나 파일 앱에서 눌러 설치를 시작해 주세요.
3. "출처를 알 수 없는 앱 설치" 안내가 나오면, 파일을 연 앱(브라우저 또는 파일 관리자)에 대해 **이 출처 허용**을 켜고 돌아와 주세요.
4. Play Protect(구글의 보안 검사) 안내가 나오면 설치를 계속해 주세요.
5. **설치** 를 눌러 주세요.
6. 설치가 끝나면 **열기** 로 앱 첫 화면이 정상적으로 뜨는지 확인해 주세요. (Android 13 이상은 알림 권한도 허용해 주세요.)

> 폰 정책(공신폰 관리 앱 등)으로 설치가 막혀 진행되지 않으면 아래 **방법 2** 를 이용해 주세요.

---

## 3. 설치 방법 2 — 폰에서 설치가 막힐 때 (PC에서 adb 설치)

담당자님(또는 부모님) PC와 폰을 USB 케이블로 연결해 PC에서 설치하는 방법입니다.

### 준비물
- Windows / macOS PC, USB 데이터 케이블, 폰
- PC에 **Android SDK Platform Tools(adb)** 설치: https://developer.android.com/tools/releases/platform-tools
  (adb는 PC에서 휴대전화에 앱을 설치할 때 쓰는 도구입니다. 압축을 풀고, 그 폴더에서 아래 명령을 실행하시거나 `adb` 가 PATH(명령 검색 경로)에 잡히게 해 주세요.)
- PC에 내려받은 `studysupport-v1.5.7.apk` (= `학습지원.apk`)가 있는 폴더

### 절차
1. **폰에서 USB 디버깅 켜기**
   - 설정 → 휴대전화 정보 → 소프트웨어 정보 → **빌드번호** 를 7번 연속 누르면 개발자 옵션이 켜집니다.
   - 설정 → 개발자 옵션 → **USB 디버깅** 을 켜 주세요.
2. USB 케이블로 폰을 PC에 연결해 주세요. (케이블 연결 후 폰 상단 알림에서 USB 사용 용도를 "파일 전송"으로 바꾸셔도 됩니다.)
3. 폰 화면에 **"USB 디버깅을 허용하시겠습니까?"** 창이 뜨면 **허용** 을 눌러 주세요. (창이 뜨지 않으면 케이블을 다시 꽂거나 USB 디버깅을 껐다 켜 주세요.)
4. PC 터미널(PowerShell / 명령 프롬프트 / 터미널)에서 APK 파일이 있는 폴더로 이동한 뒤 아래 명령을 실행해 주세요. (파일 이름을 `학습지원.apk` 로 바꾸셨다면 아래 명령의 파일 이름도 `학습지원.apk` 로 적어 주세요.)

   ```bash
   adb devices
   adb install studysupport-v1.5.7.apk
   ```

   - `adb devices` 목록에 폰이 보여야 합니다(예: `R3CT…	device`). `unauthorized` 로 보이면 3번의 허용 창을 확인해 주세요.
   - 폰 화면에 설치 확인 창이 뜨면 **설치** 를 눌러 주세요.
   - 끝에 **`Success`** 가 나오면 설치가 끝난 것입니다.
5. 케이블을 빼고 폰에서 **학습지원** 앱을 열어 확인해 주세요.

### 문제가 생길 때
- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`** — 폰에 다른 서명의 학습지원 앱이 이미 설치돼 있을 때 나오는 오류입니다. 앱을 임의로 삭제하면 저장된 내용이 지워질 수 있으니, 삭제하지 마시고 먼저 이 문구를 알려 주세요.
- **`INSTALL_FAILED_USER_RESTRICTED` / `INSTALL_CANCELED_BY_USER`** — 폰의 설치 제한(관리 앱·MIUI 계열 옵션 등)으로 막힌 경우입니다. 폰에 뜬 확인 창에서 허용을 눌러 보시고, 계속 막히면 이 오류 문구를 그대로 알려 주세요.
- **`adb` 가 인식되지 않음** — PC에 Platform Tools가 설치돼 있는지, 폰 드라이버가 잡혔는지, 케이블이 데이터 전송용인지 확인해 주세요.

---

## 4. 허용(ALLOW) 목록 요약 — 2026-12-31 압축판

기기 네트워크 허용 목록에 아래 주소를 등록해 주세요. **와일드카드(`*.`, 하위 주소를 함께 허용하는 표기)가 되는 항목은 그대로, 안 되는 항목은 도메인 단독 입력** 입니다.

### 4-1. 와일드카드(`*.`) 사용 가능 시

```
*.googleapis.com
api.wavespeed.ai
cdn.wavespeed.ai
api.github.com
junhojay0102.github.io
151.145.74.100
mtalk.google.com
mtalk4.google.com
*.hypenglish.com
*.darakwon.co.kr
```

### 4-2. 와일드카드 불가 시 — FCM(푸시 알림) 최소 핵심

```
generativelanguage.googleapis.com
fcm.googleapis.com
fcmregistrations.googleapis.com
firebaseinstallations.googleapis.com
mtalk.google.com
mtalk4.google.com
```

여기에 위 4-1 의 나머지 기본 도메인들(`api.wavespeed.ai`, `cdn.wavespeed.ai`, `api.github.com`, `junhojay0102.github.io`, `*.hypenglish.com`, `*.darakwon.co.kr` 해당 도메인)도 함께 넣어 주세요.

### 4-3. 공통 주의 사항

- **FCM 필수 포트:** `TCP 443, 5228–5230` — 프록시(중간 대행 서버) 없이 **직접 연결**로 열어 주세요.
- IP 주소 `151.145.74.100` 은 `*.` 와일드카드를 쓸 수 없으니 **단독으로 입력**해 주세요.
- `mtalk.google.com` / `mtalk4.google.com` 은 FCM 푸시 수신용입니다.

### 4-4. 예비 목록 — 테스트 알림이 안 올 때만 추가

```
alt1-mtalk.google.com
alt2-mtalk.google.com
alt3-mtalk.google.com
alt4-mtalk.google.com
alt5-mtalk.google.com
alt6-mtalk.google.com
alt7-mtalk.google.com
alt8-mtalk.google.com
android.apis.google.com
device-provisioning.googleapis.com
```

---

## 5. 서버·허브 링크 (참고용 — 직접 접속해 보실 곳은 보상 센터만)

- **학습 보상 센터:** http://151.145.74.100:5000/study/reward/
- **FCM 토큰 등록 API:** http://151.145.74.100:5000/study/api/fcm-token
  — 앱이 자동으로 호출하므로 직접 열지는 않으셔도 됩니다.
- **GitHub Pages 학습 허브:** https://junhojay0102.github.io/
  — 확인 결과(2026-12-31) 루트 주소는 404(페이지 없음)이고, 실제 페이지는 아래 하위 주소입니다.
  - 종합 학습(study-lab): https://junhojay0102.github.io/study-lab/
  - 영어(함보카·HYP): https://junhojay0102.github.io/english/
  - C15 라벨 프린터: https://junhojay0102.github.io/c15-printer/
  - OMR 체크판: https://junhojay0102.github.io/omr/
  - 문제 해설(answer-plz): https://junhojay0102.github.io/answer-plz/

---

## 6. 설치 후 확인 체크리스트

- [ ] 앱을 열면 첫 화면이 정상적으로 표시됩니다.
- [ ] 알림 권한을 허용했습니다 (Android 13 이상).
- [ ] 4-1 또는 4-2 목록을 기기에 등록하고 `TCP 443, 5228–5230` 직접 연결을 열었습니다.
- [ ] 테스트 알림이 오지 않으면 4-4 예비 목록을 추가해 다시 확인합니다.
- [ ] (선택) PC에서 다운로드한 APK의 SHA256이 위 값과 같습니다.

*이 저장소에는 비밀값(API 키・비밀번호・토큰)을 담지 않습니다.*
