# WeDESK 설치

내 구독(Claude · ChatGPT · Google AI Pro)으로 쓰는 AI 데스크톱 앱입니다.

| 내 컴퓨터 | 설치 파일 (누르면 바로 최신 버전) |
| --- | --- |
| **Windows** | [WeDESK-Setup.exe 내려받기](https://github.com/pmkid00/wedesk-releases/releases/latest/download/WeDESK-Setup.exe) |
| **Mac** (Apple 실리콘 · Intel 공용) | [WeDESK-mac.dmg 내려받기](https://github.com/pmkid00/wedesk-releases/releases/latest/download/WeDESK-mac.dmg) |

## Windows
1. **WeDESK-Setup.exe** 실행
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**
3. 설치가 끝나면 WeDESK가 열립니다. 이후 업데이트는 자동입니다.

## Mac
1. 다운로드 폴더의 **WeDESK-mac.dmg** 를 열고, WeDESK를 **응용 프로그램** 폴더로 끌어다 놓기
2. 응용 프로그램에서 WeDESK를 열면 "열리지 않음" 경고가 뜹니다 → **완료**
3. ** 메뉴 → 시스템 설정 → 개인정보 보호 및 보안** → 아래로 스크롤 → **그래도 열기**
4. 한 번 더 **그래도 열기** → 맥 로그인 암호 입력 → WeDESK가 열립니다
5. "'문서' 폴더에 접근하려고 합니다" 창이 뜨면 **허용**

> 그림으로 된 자세한 안내는 dmg 창 안의 **처음 열기 안내** 를 열어 보세요.
> Apple 공증을 받지 않은 사내용 앱이라 처음 한 번만 허용이 필요합니다.
> "손상되었기 때문에 열 수 없습니다"가 뜨면 터미널에서 아래 명령을 실행한 뒤 다시 여세요.
>
> ```
> xattr -dr com.apple.quarantine /Applications/WeDESK.app
> ```

맥은 자동 업데이트가 되지 않습니다. 새 버전이 나오면 앱에 알림이 뜨고, **내려받기**를 누르면 순서를 안내합니다.

## 처음 실행하면
**AI 연결 설정** 화면에서 쓰려는 AI의 **설치 → 로그인**을 누르세요. 각자 자기 구독 계정이 필요합니다.
