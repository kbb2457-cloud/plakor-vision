[PLAKOR 범용 누락방지 비전검사기 - GitHub 클라우드 자동 APK 빌드 안내]

PC에 Android Studio나 Node.js를 전혀 설치하지 않고 무료로 .apk 파일을 생성하는 방법입니다.

1. GitHub 저장소 생성
 - https://github.com 로그인 후 우측 상단 [+] > [New repository] 클릭
 - Repository name 입력 (예: plakor-vision) 후 [Create repository] 클릭

2. 압축 해제 후 파일 업로드
 - 이 ZIP 파일의 압축을 풉니다. (숨김 폴더인 .github 폴더가 반드시 포함되어야 합니다!)
 - 생성된 GitHub 저장소 화면에서 [uploading an existing file] 링크를 클릭합니다.
 - 압축 푼 폴더 안의 모든 파일과 폴더(.github, www, package.json, capacitor.config.json)를 드래그해서 올린 뒤 하단 [Commit changes] 버튼을 누릅니다.

3. 자동 빌드 확인 및 .APK 다운로드 (약 3~4분 소요)
 - GitHub 저장소 상단 탭 메뉴에서 [Actions]를 클릭합니다.
 - 'Build PLAKOR Vision Android APK' 작업이 초록색 체크 표시(✓)로 완료될 때까지 기다립니다.
 - 완료된 작업을 클릭해 맨 아래 [Artifacts] 영역의 'PLAKOR-Vision-APK'를 클릭하면 app-debug.apk가 포함된 압축 파일이 다운로드됩니다.
 - 압축 해제 후 app-debug.apk 파일을 공기계 스마트폰으로 옮겨 설치하시면 됩니다.
