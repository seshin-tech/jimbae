# 짐빼 홈페이지 (GitHub Pages 배포 가이드)

법무법인 인성파트너스가 운영하는 **명도소송 전문 브랜드 "짐빼"** 소개 홈페이지입니다.
Figma 디자인을 그대로 재현했으며, 단일 HTML 파일로 만들어져 있어 **GitHub Pages에 바로 배포**할 수 있습니다.

## 📁 파일 구성

```
jimppae-homepage/
├── index.html   ← 홈페이지 본체 (HTML + CSS + JS 모두 포함)
└── README.md    ← 이 파일
```

파일이 하나(`index.html`)뿐이라 관리가 매우 쉽습니다. 수정도 이 파일만 열어서 편집하면 됩니다.

## 🚀 GitHub Pages에 배포하기 (왕초보용 STEP-BY-STEP)

### 1단계. GitHub 계정 만들기
- https://github.com 접속 → 우측 상단 **Sign up** 클릭 → 이메일/비밀번호 입력 후 가입

### 2단계. 새 저장소(Repository) 만들기
1. 로그인 후 우측 상단 **＋** 버튼 → **New repository** 클릭
2. **Repository name**: 원하는 이름 (예: `jimppae` 또는 `jimppae-homepage`)
3. **Public** 선택 (GitHub Pages 무료 사용하려면 Public이어야 함)
4. **Add a README file** 체크 **해제** (이미 있으므로)
5. 초록색 **Create repository** 버튼 클릭

### 3단계. 파일 업로드하기 (드래그 앤 드롭)
1. 방금 만든 저장소 화면에서 **uploading an existing file** 링크 클릭
   - (또는 **Add file** → **Upload files**)
2. `index.html`과 `README.md` 두 파일을 **그대로 드래그 앤 드롭**
3. 스크롤 아래로 내려서 **Commit changes** 버튼 클릭

### 4단계. GitHub Pages 활성화
1. 저장소 상단 메뉴에서 **Settings** 클릭
2. 좌측 메뉴에서 **Pages** 클릭
3. **Source** 항목에서 **Deploy from a branch** 선택
4. **Branch** 항목에서 **main** 선택 → **/(root)** 선택 → **Save** 클릭
5. 잠시(보통 1~2분) 기다리면 상단에 초록색으로 URL이 표시됩니다:
   ```
   https://[내아이디].github.io/[저장소이름]/
   ```

### 5단계. 확인
- 위 URL로 접속하면 홈페이지가 열립니다 🎉
- 예: `https://myname.github.io/jimppae/`

## ✏️ 내용 수정하는 방법

### 방법 A: GitHub 웹에서 바로 수정 (가장 쉬움)
1. 저장소의 `index.html` 파일 클릭
2. 우측 상단 **연필 아이콘(✏️)** 클릭
3. 원하는 텍스트 수정
4. 아래로 내려서 **Commit changes** 클릭 → 1~2분 후 자동 반영

### 방법 B: 컴퓨터에서 수정 후 다시 업로드
1. `index.html`을 메모장/VSCode 등으로 열기
2. 수정 후 저장
3. GitHub 저장소에서 `index.html` 클릭 → 연필 → 기존 내용 지우고 수정본 붙여넣기 → Commit

### 자주 수정하는 부분 찾기
`index.html`에서 Ctrl+F(찾기)로 아래 텍스트 검색하면 해당 위치로 바로 이동합니다:

| 수정하고 싶은 것 | 찾을 텍스트 |
|---|---|
| 메인 타이틀 | `명도소송, 아무데나` |
| 히어로 배지 | `짐뺴 소개` |
| "짐빼란?" 본문 | `짐빼는 법무법인` |
| 4가지 차별점 카드 | `담당자가 바뀌지` |
| 카카오톡 버튼 링크 | `카카오톡 상담하기` (href="#"를 실제 링크로 변경) |
| 의뢰 신청 버튼 링크 | `의뢰 신청하기` (href="#"를 실제 링크로 변경) |
| 푸터 저작권 | `© 2026 INSUNG` |

## 🎨 기술 사양

- **순수 HTML + CSS + JavaScript** (프레임워크 불필요, 빌드 불필요)
- **반응형** 디자인 (PC / 태블릿 / 모바일 모두 대응)
- **Noto Sans KR** 웹폰트 자동 로드
- **Intersection Observer** 기반 스크롤 페이드인 효과
- 아이콘은 **인라인 SVG**로 구현 (외부 이미지 의존성 없음)

## 📱 모바일에서도 잘 보이나요?

네. 화면 너비 900px 이하에서는:
- 상단 네비게이션이 자동으로 숨겨지고 메뉴 버튼만 표시됩니다
- 카드 그리드가 1열로 변경됩니다
- 폰트 크기가 자동으로 조정됩니다

## ❓ 문제 해결

**Q. URL 들어가면 404 Not Found 뜹니다.**
→ GitHub Pages 활성화 후 1~2분 기다려 주세요. 그래도 안 되면 Settings > Pages에서 Branch가 `main`으로 되어 있는지 확인.

**Q. 한글이 깨져 보여요.**
→ 파일이 UTF-8로 저장되어야 합니다. 메모장 저장 시 "인코딩"을 **UTF-8**로 선택하세요.

**Q. 수정했는데 반영이 안 돼요.**
→ 브라우저 강력 새로고침: **Ctrl + F5** (Mac: Cmd + Shift + R)

## 📝 라이선스
이 홈페이지의 콘텐츠는 법무법인 인성파트너스(짐빼)의 소유입니다.
