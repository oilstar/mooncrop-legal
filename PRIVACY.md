# 개인정보 처리방침 · Privacy Policy

> 📋 **개발자 메모 / Developer note** — 이 문서는 Mooncrop이 실제로 다루는 데이터에 맞춰 작성된 템플릿입니다. 배포 전에는 법률 자문을 받아 본인 상황(연락처, 준거법, 어린이 보호 정책 등)에 맞게 다듬으세요. / This is a template aligned to what Mooncrop actually does. Have it reviewed by counsel before shipping a real app.

시행일 / Effective: **2026-05-15**

---

## 한국어

Mooncrop("앱")은 개인정보를 최소한으로만 다루도록 설계되었습니다. 이 문서는 어떤 정보가 어떻게 처리되는지 정직하게 알려드립니다.

### 1. 우리가 수집하지 않는 것
다음은 일절 수집하지 않습니다:
- 이름, 이메일, 전화번호, 주소 등 개인 식별 정보
- 위치 정보
- 연락처 / 사진 / 카메라 / 마이크
- 광고 식별자 (IDFA / GAID)
- 분석 / 크래시 리포트 (앱이 외부로 보내는 것 없음)
- 광고

### 2. 기기에만 저장되는 정보
아래는 기기 안에만 저장되며 어떤 외부 서버로도 전송되지 않습니다.
- 게임 진행 상태 (골드, 작물, 직업, 명성 등)
- 앱 설정 (사운드 / 햅틱 / 언어 / 표시 이름 등)
- 알림 권한 부여 여부

앱을 삭제하면 위 데이터는 모두 사라집니다.

### 3. 사용자가 직접 활성화한 클라우드 저장
**메뉴 → 클라우드 저장** 화면에서 본인의 Supabase 프로젝트 URL과 anon key를 입력한 경우에만 다음 데이터가 입력하신 Supabase 프로젝트로 전송됩니다:
- 게임 상태 (JSON)
- 단말에서 자동 생성된 익명 UUID (account_id)

이 데이터의 보관 주체는 입력하신 Supabase 프로젝트의 운영자(대개 본인)입니다. Mooncrop 개발자는 이 데이터에 접근할 수 없습니다. Supabase의 자체 정책은 https://supabase.com/privacy 를 참고하세요.

"연결 끊기" 버튼은 로컬 자격증명을 제거합니다. 서버에 이미 저장된 데이터는 본인 Supabase 콘솔에서 직접 삭제해야 합니다.

### 4. 사용자가 직접 활성화한 리더보드
**메뉴 → 리더보드 → 리더보드에 올리기** 를 직접 누른 경우에만 다음이 같은 Supabase 테이블에 공개됩니다:
- 표시 이름 (직접 입력, 최대 20자)
- 명성 / 누적 골드 / 환생 횟수
- account_id

같은 Supabase 프로젝트의 anon key로 접근 가능한 모든 단말이 이 데이터를 읽을 수 있습니다. "내리기" 버튼을 누르면 본인의 행이 삭제됩니다.

### 5. 알림
작물이 다 자랐을 때 로컬 알림을 보냅니다. 알림은 기기 내부에서만 예약되며, 외부 푸시 서버를 사용하지 않습니다.

OS 설정 또는 **메뉴 → 설정 → 알림** 토글에서 끌 수 있습니다.

### 6. 어린이
Mooncrop은 만 14세 미만 어린이를 특정 대상으로 하지 않습니다. 위에서 설명한 대로 어떤 개인 식별 정보도 의도적으로 수집하지 않습니다.

### 7. 변경 사항
이 방침이 바뀌면 같은 문서가 새 시행일과 함께 갱신됩니다. 의미 있는 변경이 있을 경우 앱 내에서 안내합니다.

### 8. 문의
이 정책에 대한 문의는 다음으로: **REPLACE_WITH_CONTACT_EMAIL_OR_GITHUB_URL**

---

## English

Mooncrop ("the app") is built to handle as little personal data as possible. This document tells you honestly what is processed and how.

### 1. What we never collect
- Names, emails, phone numbers, addresses, or other personally identifying info
- Location data
- Contacts, photos, camera, microphone access
- Advertising identifiers (IDFA / GAID)
- Analytics or crash reports — the app does not phone home
- Ads

### 2. Data stored only on your device
The following stays on your device and is never sent anywhere:
- Game progress (gold, crops, villagers, renown, etc.)
- App settings (sound, haptics, language, display name, etc.)
- Whether notification permission has been granted

Uninstalling the app removes all of it.

### 3. Cloud Save (you must opt in)
Only if you enter your own Supabase project URL and anon key under **Menu → Cloud Save**, the following is sent to **your** Supabase project:
- Your game state, as JSON
- A randomly generated anonymous UUID (account_id)

The data resides in the Supabase project you provided — typically yours. Mooncrop's developer has no access. See Supabase's own privacy policy at https://supabase.com/privacy.

"Disconnect" removes the local credentials. Any data already on your Supabase project must be deleted from your Supabase console.

### 4. Leaderboard (you must opt in)
Tapping "Publish to Leaderboard" under **Menu → Leaderboard** writes the following to the same Supabase table:
- Display name (text you entered, up to 20 chars)
- Renown, lifetime gold, ascension count
- account_id

Anyone using the same Supabase project's anon key can read this row. Tap "Withdraw" to delete your row.

### 5. Notifications
Mooncrop sends local notifications when crops are ready. They are scheduled on the device only — no remote push server is used.

Turn them off in OS settings or via **Menu → Settings → Notifications**.

### 6. Children
Mooncrop is not directed to children under 14. As described above, it does not knowingly collect any personally identifying information from anyone.

### 7. Changes
If this policy changes, the same document is updated with a new effective date. Significant changes will be surfaced inside the app.

### 8. Contact
Questions about this policy: **REPLACE_WITH_CONTACT_EMAIL_OR_GITHUB_URL**

---

© 2026 HAGOPA Studio, BUKSETONG. All rights reserved.
