# Sol's RNG Tools

Sol's RNG 플레이어를 위한 비공식 팬 제작 웹 도구입니다.

**주요 기능**
- 행운, 롤 속도, 오라 획득 확률 및 S 포션 계산
- 오라·바이옴·아이템·레시피 데이터 검색
- 제작 재료와 진행률 관리
- 계산기 설정 및 제작 목록 JSON 백업/복원
- PC와 모바일 반응형 화면

## 사이트 공개

이 저장소는 GitHub Actions로 GitHub Pages에 배포하도록 구성되어 있습니다.

1. 저장소의 **Settings → Pages**를 엽니다.
2. **Build and deployment → Source**를 **GitHub Actions**로 설정합니다.
3. **Actions** 탭에서 **Deploy static site to GitHub Pages** 실행을 확인합니다.
4. 완료되면 공개 주소는 보통 `https://mrassassinkim-hue.github.io/sols-rng-tools/` 입니다.

main 브랜치에 변경 사항을 올릴 때마다 자동 배포됩니다.

## 데이터 및 사용자 저장

웹사이트에서 사용하는 원본 데이터는 `data/` 아래 JSON 파일입니다. 계산기 설정과 제작 목록은 각 사용자의 브라우저에만 저장되며, 서버 계정이나 클라우드 동기화는 제공하지 않습니다. 다른 기기에서 사용하려면 백업 내보내기/가져오기를 사용하세요.

## 로컬 실행

프로젝트 파일을 내려받은 뒤 프로젝트 폴더에서 다음 명령을 실행합니다.

```bash
py -m http.server 8000
```

브라우저에서 `http://localhost:8000`으로 접속합니다. JSON 데이터를 `fetch()`로 읽기 때문에 `index.html`을 파일로 직접 열지 마세요.

## 기여와 출처

오류 제보 및 수정 제안은 GitHub Issues 또는 Pull Request로 보내주세요. 기여 절차는 [CONTRIBUTING.md](CONTRIBUTING.md), 데이터별 출처와 이용 조건은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)를 확인하세요.

특히 일부 데이터는 제3자 라이선스 또는 출처별 이용 조건이 적용됩니다. 상업적 이용이나 별도 재배포 전에 해당 조건과 권리자의 허가를 확인하세요.

이 프로젝트는 비공식 팬 제작 도구이며 Sol's RNG 또는 Roblox와 제휴·승인 관계가 아닙니다.
