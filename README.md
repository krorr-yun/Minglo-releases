<div align="center">

# Minglo

**바이브코딩으로 만든 데스크톱 업무 도우미**

화면 위를 돌아다니는 캐릭터와 업무 도구 13종을 하나로 묶은 Windows 프로그램

[**⬇ 최신 버전 받기**](https://github.com/krorr-yun/Minglo-releases/releases/latest) &nbsp;·&nbsp; Windows 10 / 11 (64비트)

</div>

<br>

## 시연 영상
<!--
<p align="center">
  <img src="docs/screen-translate.gif" alt="영어 웹페이지 위에 화면 번역 틀을 놓고 번역 버튼을 누르자 그 자리에 한국어 번역이 덮이는 모습" width="80%">
</p>
-->
<p align="center">https://github.com/user-attachments/assets/0a3e1bc3-47dc-4014-a8cc-fd8973d33a3d</p>

<!--
README 안에서 바로 재생되게 하려면 (GitHub 무료 계정은 영상 1개당 10MB까지)
1. 이 저장소의 Issues → New issue를 엽니다.
2. 본문 칸에 docs/demo.mp4 파일을 끌어다 놓고, 주소가 생길 때까지 기다립니다.
3. 생긴 주소(https://github.com/user-attachments/assets/... 형태)를 복사하고, 이슈는 저장하지 않고 닫습니다.
4. 위의 "전체 시연 영상 보기" 줄을 그 주소 한 줄로 바꾸면 재생 화면으로 보입니다.
-->

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/overview.png" alt="관리 창 홈 화면과 바탕화면에 띄운 할 일, 캘린더, 작업 표시줄 위 고양이 캐릭터가 함께 보이는 Minglo 실행 화면" width="85%">
</p>

| 화면 번역 | 바탕화면 캘린더 |
|:---:|:---:|
| <img src="docs/screen-translate.png" alt="영어 화면 위에 번역 틀을 놓고 그 자리에 번역이 덮인 모습" width="100%"> | <img src="docs/calendar.png" alt="바탕화면 캘린더에서 날짜를 선택해 일정을 입력하는 모습" width="100%"> |
| **클립보드 기록** | **관리 창 · 도구 막대 설정** |
| <img src="docs/clipboard.png" alt="웹페이지에서 복사한 여러 문장이 쌓인 클립보드 기록 창" width="100%"> | <img src="docs/settings.png" alt="도구 막대에 넣을 버튼과 투명도를 설정하는 관리 창 설정 화면" width="100%"> |

<br>

## 왜 만들었나

데스크톱에서 키우는 캐릭터 프로그램은 많지만, 오래 쓰는 경우는 많지 않습니다. 시간이 지나면 아무 기능 없이 화면만 가리는 캐릭터가 귀찮아져 결국 지우게 되기 때문입니다.

그래서 **사소하지만 자주 쓰는 PC 기능을 캐릭터와 함께 편하게 쓸 수 있게** 하고 싶었습니다. 쓸모가 있으면 항상 켜두고, 켜 둔 동안 캐릭터도 함께 자랍니다.

<br>

## 주요 기능

| 영역 | 기능 |
|---|---|
| 🐾 캐릭터 | 뽑기와 성장 · 작업 표시줄과 창 위 올라타기 · 다중 모니터 이동 · 꾸미기와 계절 한정 테마 |
| 🗓 일정 · 정리 | 할 일 목록 · 메모 · 바탕화면 캘린더 |
| 📋 복사 · 입력 | 클립보드 기록(텍스트, 이미지) · 추가 단축키(프로그램 실행, 텍스트 자동 입력) |
| 🌐 화면 · 언어 | 화면 번역(`Ctrl+Alt+O`) · 텍스트 번역 · 맞춤법 검사 · 돋보기 |
| ⏱ 집중 | 타이머 · 집중한 시간만큼 캐릭터 코인 적립 |
| 🪟 창 · 환경 | 화면 배치 저장과 복원 · 기능별 단축키 관리와 단축키 충돌 확인 |

<br>

## 설치

1. [Releases](https://github.com/krorr-yun/Minglo-releases/releases/latest)에서 `Minglo-Setup-버전.exe`를 받아 실행합니다.
2. 설치가 끝나면 캐릭터가 화면에 나타납니다. 자동 업데이트 기능 활성화 시 새 버전은 6시간 주기로 확인하며, 다음 실행 때 자동으로 적용됩니다.

> [!NOTE]
> 아직 코드 서명이 없어서 처음 실행할 때 **"Windows의 PC 보호"** 창이 뜰 수 있습니다.
> **추가 정보 → 실행**을 누르면 설치됩니다.

**다른 설치 방식**

| 파일 | 용도 |
|---|---|
| `Minglo-Setup-버전.exe` | 설치판 (권장) · 자동 업데이트 |
| [`Minglo-win64.zip`](https://github.com/krorr-yun/Minglo-releases/releases/latest/download/Minglo-win64.zip) | 설치 없이 압축을 풀어 바로 실행 |
| [`Minglo-win64-intranet.zip`](https://github.com/krorr-yun/Minglo-releases/releases/latest/download/Minglo-win64-intranet.zip) | 외부 연결이 막힌 회사 PC용 · 업데이트와 AI 기능 없음 |

번역, 화면 번역, 맞춤법 검사는 설정에서 AI API 키를 넣어야 사용할 수 있습니다. 화면 번역은 글자 인식을 PC 안에서 처리하고, 인식한 글자만 번역합니다.
화면 번역 기능은 아직 완벽하지 않아 지속 보완 예정입니다.

<br>

## 개인정보와 보안

- 키보드 입력은 기록하지 않습니다.
- 화면 캡처는 화면 번역에만 쓰고 저장하지 않습니다.
- 모든 데이터는 로컬(본인) PC(`%APPDATA%\Minglo`)에만 저장합니다.
- 인트라넷판은 설치된 PC 밖으로 나가는 연결을 프로그램 전체에서 막습니다.

<br>

## 만든 방식

1인 **바이브코딩** 프로젝트입니다.

- **직접 한 일:** 기획, 기능과 화면 설계, 용어 결정, 실제 PC 테스트, 배포 관리
- **AI 도구:** 코드 작성은 Claude, 캐릭터 · 아이템 그림 생성은 ChatGPT
- **기술:** Electron · JavaScript · PowerShell · Tesseract.js
- **배포:** 버전을 올리면 GitHub Actions가 빌드해 이 저장소의 Releases에 자동으로 올립니다.

변경 내역은 [Releases](https://github.com/krorr-yun/Minglo-releases/releases)에서 볼 수 있습니다.

문의와 버그 제보는 [Issues](https://github.com/krorr-yun/Minglo-releases/issues)에 남겨 주세요.
