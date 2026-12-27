# NyamDal

파일을 끌어다 주면 먹고, 정해 둔 폴더 안의 `2026-12` 같은 월별 폴더에 **복사**해 정리해 주는 데스크톱 해달입니다. 원본은 원래 자리에 그대로 둡니다. 먹은 파일은 TODO 리스트에 완료 시각과 함께 남습니다.

## 다운로드

**[최신 버전 받기](https://github.com/kangssu/NyamDal-Releases/releases/latest)** 에서 내 컴퓨터에 맞는 파일을 받으세요. 다른 곳에서 받은 파일은 설치하지 마세요.

| 컴퓨터 | 파일 |
|---|---|
| Windows (64비트) | `NyamDal-Setup-버전.exe` |
| Mac (M1 이후, macOS 13 이상) | `NyamDal-버전-mac-arm64.zip` |
| Mac (Intel, macOS 13 이상) | `NyamDal-버전-mac-x64.zip` |

유료 개발자 서명이 없어 처음 실행할 때 경고가 나옵니다.

- **Windows:** "추가 정보" → "실행"
- **Mac:** 압축을 풀어 NyamDal을 응용 프로그램 폴더로 옮기고 한 번 실행한 뒤, 시스템 설정 → 개인정보 보호 및 보안 → "그래도 열기"

받은 파일이 원본인지 확인하려면 릴리스의 `SHA256SUMS.txt`와 비교하세요. Windows는 `certutil -hashfile 파일이름 SHA256`, Mac은 `shasum -a 256 파일이름`입니다.

## 사용법

- **파일 끌어다 놓기:** 보관 폴더의 월별 폴더에 복사. 내용이 원본과 같은지 확인한 뒤 체크가 뜹니다
- **클릭:** TODO 리스트 열기/닫기
- **누른 채 끌기:** 자리 옮기기
- **우클릭:** 방금 복사 취소(사본만 휴지통으로), 보관 폴더 열기/바꾸기, 항상 위에 표시, 종료

## 개인정보

인터넷에 연결하지 않으며, 파일과 기록을 어디에도 보내지 않습니다. 기록은 내 컴퓨터의 사용자 데이터 폴더(`nyamdal.json`)에만 저장됩니다.

## 라이선스 안내

- 앱에 포함된 Electron과 Chromium의 라이선스 문서(`LICENSE.electron.txt`, `LICENSES.chromium.html`)는 설치된 앱 안에 들어 있습니다.
- 폰트: Gaegu, Gamja Flower (SIL OFL 1.1, 라이선스 문서 포함)
- NyamDal의 소스 코드와 캐릭터 그림은 공개하지 않습니다.
