# 나의 일본어 학습장 — 무료 개인용 PWA

## 포함 기능
- 어휘 / 문법 분리 등록
- 한국어 뜻을 보고 일본어 직접 입력 후 자동 채점
- 전체 랜덤 시험 및 오답만 재시험
- 항목별 정답/오답 누적 및 정답률
- 로컬 저장, 인터넷 없이 기본 학습 가능
- JSON 백업 및 복원
- iPhone 홈 화면 추가(PWA) 지원

## 무료로 공개하는 가장 쉬운 방법: GitHub Pages
웹앱은 iPhone 홈 화면 설치를 위해 HTTPS 주소가 필요합니다. GitHub Pages 무료 호스팅을 사용할 수 있습니다.

1. GitHub 계정 생성: https://github.com/
2. 새 Repository를 만들고 이름을 `nihongo-study`로 지정합니다. Public으로 설정합니다.
3. 이 ZIP의 **압축을 푼 폴더 안 파일과 icons 폴더**를 저장소 최상위에 업로드합니다. `index.html`이 저장소 최상위에 있어야 합니다.
4. 저장소의 Settings → Pages로 이동합니다.
5. Build and deployment에서 `Deploy from a branch`를 선택합니다.
6. Branch를 `main`, 폴더를 `/ (root)`로 선택하고 Save를 누릅니다.
7. 잠시 후 `https://깃허브아이디.github.io/nihongo-study/` 주소가 생성됩니다.

## iPhone에 앱처럼 추가하기
1. iPhone에서 Safari로 위 HTTPS 주소를 엽니다.
2. 하단 공유 버튼(네모에서 위 화살표)을 누릅니다.
3. `홈 화면에 추가`를 선택합니다.
4. 이름을 확인하고 추가합니다.
5. 홈 화면의 아이콘으로 실행합니다.

## 데이터 저장 주의
- 입력한 학습 자료는 해당 브라우저/기기의 localStorage에 저장됩니다.
- 같은 URL을 다른 기기에서 열어도 데이터가 자동 동기화되지는 않습니다.
- Safari 방문 기록 및 웹사이트 데이터 삭제, 웹앱 데이터 초기화 시 자료가 사라질 수 있으니 설정 메뉴에서 JSON 백업을 주기적으로 내려받으세요.
- GitHub Pages에 올리는 파일에는 개인 단어 데이터가 포함되지 않습니다. 개인 자료는 브라우저 안에만 저장됩니다.

## 로컬 PC 미리보기
`index.html`을 더블클릭해도 화면 확인은 가능하지만, 오프라인 캐시 및 설치 기능은 HTTPS 또는 localhost에서 테스트해야 합니다. 간단히 테스트하려면 Python이 설치된 PC에서 프로젝트 폴더 터미널을 열고 `python -m http.server 8000` 실행 후 `http://localhost:8000`을 여세요.
