# Sol's RNG Tools

Sol's RNG 플레이어를 위한 비공식 팬 제작 계산기 및 데이터 검색 도구입니다.

## 기능
- 행운, 롤 속도, 오라 획득 시간 및 S 포션 계산
- 제작 재료와 진행률 관리
- 오라·바이옴·아이템·레시피 DB 검색
- 제작 목록과 계산기 설정을 브라우저에 저장
- 제작 목록 백업 및 복원
- PC·모바일 반응형 화면

## 실행
로컬 실행은 프로젝트 폴더에서 `py -m http.server 8000`을 실행한 뒤 `http://localhost:8000`에 접속하세요. HTML 파일을 직접 열기보다 로컬 웹 서버를 권장합니다.

## GitHub Pages
저장소 Settings → Pages → Build and deployment에서 Source를 **GitHub Actions**로 선택하세요. `.github/workflows/pages.yml`이 Pages를 활성화하고 main 브랜치 업데이트 시 배포를 수행합니다.
배포 URL은 보통 `https://mrassassinkim-hue.github.io/sols-rng-tools/`입니다.

## 데이터
앱은 저장소 루트의 `auras.js`, `biomes.js`, `items.js`를 사용합니다. `auras.json`, `biomes.json`, `items.json`은 원본 제공 자료이며 사이트 로딩 경로에는 포함하지 않습니다. 사용자별 제작 목록과 설정은 각자의 브라우저에만 저장됩니다.

## 출처와 기여
데이터별 출처·이용 조건은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), 기여 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)를 확인하세요. 일부 데이터에 제3자 라이선스와 이용 조건이 적용되므로 특히 상업적 이용 전 이를 확인해야 합니다.

이 프로젝트는 Sol's RNG 또는 Roblox의 공식 도구가 아니며, 관련 권리자와 제휴·승인 관계가 없습니다.
