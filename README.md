# ReelDrop

[맥·윈도우 공용 ZIP 받기](https://github.com/Chocotea101/ReelDrop/releases/latest/download/ReelDrop.zip)

1. ZIP을 **모두 풀고** ReelDrop 폴더를 여세요. core 폴더는 실행 파일과 함께 두세요.
2. 맥은 **Mac.command**, Windows는 **Windows.cmd**를 더블클릭하세요.
3. 처음에는 인터넷에서 약 139~156MB의 도구를 받아 검증합니다. 준비가 끝나면 기본 브라우저가 열립니다. 사용하는 동안 터미널 창을 열어 두세요.
4. 링크를 붙여넣고 영상과 음원, 영상만, 음원만 중 하나를 선택하세요. 저장한 파일은 사용자 홈의 Downloads/ReelDrop 폴더에 있습니다.

최근 macOS의 Apple Silicon·Intel 맥과 64비트 Windows 10/11(x64) 대상입니다. 서명·공증된 설치 프로그램이 아니므로 기기 정책에 따라 실행이 제한될 수 있습니다. 보안 기능을 끄지 마세요. 실행에 실패하면 ZIP을 모두 풀었는지, GitHub에 연결할 수 있는지 확인하세요.

## 업데이트

실행 중에는 약 5분마다, 저장을 시작할 때는 최근 확인 후 5초가 지났으면 GitHub 최신 정식 릴리스를 조회합니다. 새 버전이 있으면 진행 중인 저장이 끝난 뒤 터미널을 닫고 위 ZIP을 새 폴더에 풀어 실행하세요. 버전을 확인할 수 없거나 이전 버전이면 새 저장이 중지됩니다. 기존 파일은 유지됩니다.

## 도구와 네트워크

[Python](https://github.com/astral-sh/python-build-standalone), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [Deno](https://github.com/denoland/deno), [FFmpeg·FFprobe](https://github.com/eugeneware/ffmpeg-static)를 사용자별 ReelDrop 폴더에 자동 설치합니다. 맥은 ~/Library/Application Support/ReelDrop/runtime-1, Windows는 %LOCALAPPDATA%/ReelDrop/runtime-1입니다. 삭제할 때는 실행을 종료하고 압축을 푼 폴더와 해당 도구 폴더를 지우세요.

브라우저 화면은 내 컴퓨터에서만 열립니다. 프로그램과 버전 확인은 GitHub, 영상 요청은 YouTube 등 원본 서비스에 연결합니다. 직접 만들었거나 다운로드를 허가받은 콘텐츠에 사용하세요.
