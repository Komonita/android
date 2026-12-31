<p align="center">
  <img src="./assets/komonita.png" width="80" height="80" alt="Komonita">
</p>

<h1 align="center">Komonita</h1>

<p align="center">
  휴대폰에서 직접 실행하는 Android용 AI 어시스턴트<br>
  <a href="./README.md">English</a> · <strong>한국어</strong>
</p>

## [Android APK 다운로드](https://github.com/Komonita/android/releases/latest)

최신 릴리스 페이지의 **Assets**에서 **komonita.apk**를 선택하세요.

**3.3.12 · 17.7 MB · ARM64**　[파일 무결성 확인](./SHA256SUMS) · [이용 조건](./LICENSE) · [모델과 오픈소스](./THIRD_PARTY_NOTICES.md)

처음 실행하면 앱에서 모델 파일을 **약 9.23 GB** 내려받습니다. Wi-Fi에 연결하고 저장 공간을 10 GB 이상 확보해 주세요. 설치를 마치면 인터넷 연결 없이도 대화하고 사진이나 문서를 읽을 수 있습니다.

## 이렇게 써 보세요

| 하고 싶은 일 | 사용 방법 |
| --- | --- |
| 영수증 읽기 | 사진을 첨부하고 “품목별 금액을 표로 정리하고 합계가 맞는지 확인해 줘.” |
| 긴 문서 검토 | PDF나 텍스트 파일을 첨부하고 “제출 기한과 준비 서류만 뽑아 줘.” |
| 사진으로 질문하기 | “간판에 적힌 문구와 바로 왼쪽에 있는 물건을 알려 줘.” |
| 이어서 질문하기 | 같은 대화에서 “방금 정리한 내용을 영어로 옮겨 줘.” |

간단한 질문에는 **빠른 답변**, 여러 단계를 거치는 문제에는 **추론 모드**를 선택하세요. 마이크로 질문하거나 웹 검색을 켜서 최근 자료를 찾아볼 수도 있습니다. 날짜와 금액 등 중요한 정보는 원본과 대조해 주세요.

## 설치와 업데이트

1. [최신 릴리스](https://github.com/Komonita/android/releases/latest)의 **Assets**에서 **komonita.apk**를 내려받고 Android 기기에서 파일을 엽니다.
2. 앱을 설치하고 화면 언어를 한국어 또는 영어로 선택합니다.
3. **다운로드 시작**을 누르고 예상 용량을 확인한 뒤 **다운로드**를 누릅니다. 앱이 [Hugging Face의 모델 팩](https://huggingface.co/DELIQuant/komonita-models)을 직접 받습니다. 중단되면 앱을 다시 열어 이어받을 수 있습니다.

**기존 사용자**는 앱을 삭제하지 않고 같은 서명의 새 APK를 열어 업데이트하세요. 앱을 삭제하거나 데이터를 지우면 기기에 보관한 대화와 모델을 잃을 수 있습니다.

### 기기 호환성

- Android 8.0 이상에서 64비트 ARM 앱(`arm64-v8a`)을 실행할 수 있어야 합니다.
- 이 빌드는 ARMv8.2-A의 FP16 및 Dot Product 명령을 사용합니다. 오래된 64비트 기기에서는 일부 기능이 실행되지 않을 수 있습니다.
- RAM은 8 GB 이상을 권장합니다. Galaxy S23(SM-S911N)에서 설치와 실행을 확인했습니다.

### 네트워크와 대화 기록

대화 기록은 기기에 저장되며 AI 답변은 기기에서 생성됩니다. **웹 검색은 기본적으로 꺼져 있습니다.** 웹 검색을 사용하면 질문을 바탕으로 만든 검색어가 외부 검색 서비스에 전송되고 검색 결과 페이지에 접속합니다. 민감한 정보를 다룰 때는 **웹 검색 → 검색 끄기**를 선택하세요.

### 3.3.12에서 달라진 점

- 주모델을 처음 내려받을 때 Hugging Face가 다운로드 통계를 집계할 수 있도록 `config.json`의 헤더를 한 번 요청합니다. 대화 내용이나 기기 식별자는 보내지 않습니다. 이 요청이 실패해도 다운로드는 계속됩니다.

<details>
<summary>APK 버전과 서명 확인</summary>

| 항목 | 값 |
| --- | --- |
| 패키지 | `com.komonita.ai` |
| 버전 | `3.3.12-Komonita` (66) |
| APK SHA-256 | `32c499968f7aa126c5c03aab43cc03b40581ab3d3c40871e9e9f2db9b509ccb0` |
| 서명 인증서 SHA-256 | `04a5a0b2caebc0df949e8a53bc0c60e38c1514bb0c42b60d2dd90ca6adf98b53` |

Windows PowerShell에서 `Get-FileHash .\komonita.apk -Algorithm SHA256`으로 파일의 해시를 계산한 뒤 위의 **APK SHA-256** 값과 비교하세요.

</details>

## 문의

요청 사항이나 문의 사항이 있다면 `core@orbitaldm.com`으로 연락해 주세요!

## 라이선스

© 2026 DELIQuant. Komonita 앱과 엔진의 독자 개발 부분은 [앱 사용 라이선스](./LICENSE)를 따릅니다. 이 저장소는 Android 설치 파일을 배포합니다. 앱과 양자화 도구의 소스 코드는 포함하지 않습니다.

모델 4종의 출처와 변환 내역, 라이브러리 및 글꼴별 이용 조건은 [제3자 고지](./THIRD_PARTY_NOTICES.md)에서 확인할 수 있습니다.
