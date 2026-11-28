# Sol's RNG Tools

Sol's RNG 플레이어를 위한 비공식 팬 제작 계산기 및 데이터 검색 도구입니다.

## 포함 기능
- 행운, 롤 속도, 오라 획득 시간 및 S 포션 계산
- 제작 진행률과 재료 관리
- 오라, 바이옴, 아이템 및 레시피 검색
- 제작 목록은 각 사용자의 브라우저에 로컬 저장됩니다.

## 실행
프로젝트 폴더에서 `py -m http.server 8000` 실행 후 `http://localhost:8000`으로 접속하세요. HTML을 파일로 직접 여는 대신 로컬 서버를 사용하는 것을 권장합니다.

## GitHub Pages
저장소 Settings → Pages → Build and deployment → Source에서 **GitHub Actions**를 선택하세요. main 브랜치에 변경사항이 올라가면 `.github/workflows/pages.yml`이 사이트를 배포합니다.

## 데이터 출처
- 오라: BloxGuidesGG 및 원본 데이터에 기록된 Sol's RNG Fandom 위키 출처
- 바이옴: 사용자 수기 정리
- 아이템·레시피: 나무위키 Sol's RNG/아이템 (원본 파일에 CC BY-NC-SA 2.0 KR로 표기)

자세한 내용은 `THIRD-PARTY-NOTICES.md`를 참고하세요.

## 주의
이 프로젝트는 Sol's RNG 또는 Roblox의 공식 도구가 아닙니다. 데이터는 제공 당시의 스냅샷이며 최신성·완전성을 보증하지 않습니다. 제작 목록과 계산기 값은 브라우저 로컬 저장소에 남습니다.
