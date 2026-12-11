# Find the Real Character

부스 관람객이 5라운드 동안 목표 캐릭터를 찾는 모바일 게임입니다. 화면, 스타일, 로직은 `index.html`에 있으며 시스템 폰트와 바닐라 HTML/CSS/JS를 사용합니다. 카드 수는 3 → 4 → 6 → 8 → 9장이고 각 라운드의 기본 제한 시간은 5초입니다.

## 로컬 테스트

프로젝트 폴더에서 아래 명령을 실행하고 브라우저에서 `http://localhost:8000`을 엽니다. Python 정적 서버는 로컬 미리보기용입니다.

```powershell
python -m http.server 8000
```

브라우저 개발자 도구에서 세로 화면을 확인하고, 정답 선택으로 5라운드 클리어, 오답 선택, 시간 초과를 각각 테스트합니다. 클리어 결과를 새로고침해 통과 시각이 유지되는지 확인합니다. 저장된 통과 시각이 없는 이전 기록과 탈락 결과에는 통과 시각을 표시하지 않습니다.

**다음 참가자 시작**은 결과 화면의 제목(‘게임 클리어!’ 또는 ‘N라운드 탈락’)을 10초 안에 10번 터치합니다. 이 브라우저의 참여 기록이 지워지고 시작 화면이 열립니다. 공용 기기에서는 결과를 확인한 뒤 이 동작을 사용합니다. 동작을 아는 참가자도 자신의 브라우저에서 초기화할 수 있습니다.

**개발자 도구로 초기화**하려면 해당 주소의 콘솔에서 아래 코드를 실행합니다. 참여 기록은 브라우저 프로필과 사이트 주소(origin)별로 저장됩니다.

```js
localStorage.removeItem('illustration-fair-game-result-v1');
location.reload();
```

## 부스 정보와 이미지

1. `index.html`의 `GAME_CONFIG`에서 `boothName`, `instagramId`, `roundSeconds`, `roundCardCounts`를 수정합니다. 인스타그램 ID를 비우면 화면에서 숨깁니다.
2. `images/`에 `target.webp`와 `dummy1.webp`부터 `dummy4.webp`까지 넣습니다. 다른 이름을 사용하면 `targetImage`와 `dummyImages`도 수정합니다.
3. 페이지를 새로고침하면 기본값 `useImages: 'auto'`가 WebP 다섯 장을 확인합니다. 모두 열리면 목표 미리보기와 카드에 이미지가 표시됩니다. 일부 파일이 없거나 손상되면 '정답'과 '오답' 텍스트를 사용합니다. 텍스트만 테스트하려면 `useImages: false`로 바꿉니다.
4. `index.html`과 WebP 다섯 장의 합계를 **1,000,000바이트 미만**으로 유지합니다. 이미지 연결 후 개발자 도구의 Network 탭에서 캐시를 끄고 로드 용량을 확인합니다.

유지보수 시 외부 웹폰트와 JS/CSS 라이브러리를 추가하지 않습니다. 480px 이하 세로 화면의 터치 간격과 여백을 유지하고, 참여 결과와 저장된 통과 시각의 복원 동작을 보존합니다. 다시 도전하기와 공유하기 버튼은 두지 않습니다.

## GitHub와 Cloudflare Pages 배포

1. GitHub에 빈 저장소를 만들고 프로젝트 폴더에서 원격을 연결합니다. 예시의 `OWNER/REPOSITORY`를 실제 저장소 이름으로 바꿉니다. [GitHub 기존 코드 푸시 안내](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)

   ```powershell
   git remote add origin https://github.com/OWNER/REPOSITORY.git
   git push -u origin main
   ```

2. Cloudflare 대시보드의 **Workers & Pages → Create application**에서 Pages로 이동하고 **Import an existing Git repository**를 선택한 뒤 GitHub 저장소를 연결합니다. [Cloudflare Pages Git 연동 안내](https://developers.cloudflare.com/pages/get-started/git-integration/)
3. 프로덕션 브랜치는 `main`, 프레임워크 프리셋은 없음, 빌드 명령과 루트 디렉터리는 빈칸, 빌드 출력 디렉터리는 `.`로 설정합니다. [Cloudflare Pages 빌드 설정](https://developers.cloudflare.com/pages/configuration/build-configuration/)
4. 배포가 완료되면 `*.pages.dev` 주소를 스마트폰에서 열어 카드 배치와 결과 화면의 새로고침 동작을 확인합니다. [Cloudflare Pages 정적 HTML 안내](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)
