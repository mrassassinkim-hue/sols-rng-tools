# Sol's RNG Tools

Sol's RNG 플레이어를 위한 비공식 팬 제작 계산기 및 데이터 검색 도구입니다.

## 기능
- 행운, 롤 속도, 오라 획득 시간 및 S 포션 계산
- 제작 재료와 진행률 계산
- 오라·바이옴·아이템·레시피 DB 검색
- PC·모바일 반응형 화면

## 실행
저장소 파일을 내려받은 뒤 프로젝트 폴더에서 다음 명령을 실행합니다.

```bash
py -m http.server 8000
```

브라우저에서 `http://localhost:8000`으로 접속하세요. 데이터 스크립트를 불러오기 때문에 `index.html`을 파일로 직접 열기보다 로컬 웹 서버를 사용하는 것을 권장합니다.

## GitHub Pages 공개
1. 저장소에서 **Settings → Pages**로 이동합니다.
2. **Build and deployment → Source**를 **GitHub Actions**로 설정합니다.
3. 저장소의 **Actions** 탭에서 **Deploy static site to GitHub Pages** 실행이 성공했는지 확인합니다.
4. 배포가 완료되면 `https://mrassassinkim-hue.github.io/sols-rng-tools/`에서 사용할 수 있습니다.

main 브랜치에 커밋하면 자동으로 다시 배포됩니다.

## 데이터 출처 및 이용 조건
데이터별 출처와 관련 이용 조건은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)에 정리되어 있습니다. 특히 일부 자료에는 제3자 라이선스가 적용되며, 상업적 이용이나 재배포 전에 해당 조건과 권리자의 허가를 확인해야 합니다.

이 프로젝트는 비공식 팬 제작 도구이며 Sol's RNG 또는 Roblox와 제휴·승인 관계가 아닙니다.
