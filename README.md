# 몽땅마케팅 홈페이지

자영업자·전문직 대상 마케팅 대행 서비스 홈페이지.

---

## 빠른 시작

**즉시 사이트 보기:** [`index.html`](index.html) 더블클릭 → 브라우저에서 열림

**VSC에서 작업하기:** 이 폴더를 그대로 VSC에서 열면 됩니다 (`code .` 또는 폴더 드래그)

---

## 페이지

| 파일 | 설명 | 디자인 톤 |
|------|------|----------|
| [`index.html`](index.html) | 메인 랜딩 (12개 섹션) | 친근한 틸/오렌지 |
| [`self-employed.html`](self-employed.html) | 자영업자 전문 (36개 업종) | 친근한 틸/오렌지 |
| [`professionals.html`](professionals.html) | 전문직 전문 (31개 분야) | 블랙 + 골드 프리미엄 |
| [`column/index.html`](column/index.html) | 마케팅 칼럼 목록 | 친근한 틸/오렌지 |

---

## 폴더 구조

```
.
├── index.html                  메인 랜딩
├── self-employed.html          자영업자 전용 페이지
├── professionals.html          전문직 전용 페이지 (블랙+골드)
├── column/
│   └── index.html              칼럼 목록 (AI 자동 발행)
├── css/
│   ├── style.css               메인 스타일 + 변수
│   ├── subpage.css             서브페이지 공통
│   ├── column.css              칼럼 가독성 스타일
│   └── premium-theme.css       전문직 프리미엄 다크 테마
├── js/
│   └── main.js                 슬라이더, 폼 검증, 카운트업, 모달
├── assets/                     웹 최적화 이미지 4종 (~600KB 각)
├── data/
│   ├── keywords.json           SEO 키워드 풀 (60개)
│   ├── used-keywords.json      사용한 키워드 기록 (중복 방지)
│   └── column-template.html    AI 칼럼 페이지 템플릿
├── scripts/
│   └── generate-column.js      Claude API 칼럼 자동 생성
├── .github/workflows/
│   └── auto-column.yml         월/수/금 자동 발행 워크플로우
├── sitemap.xml                 SEO
├── robots.txt                  검색엔진 크롤러 안내
├── package.json                Node.js 의존성 (@anthropic-ai/sdk)
└── _원본_리소스/                작업 전 원본 이미지 (대용량)
    ├── td03100000559.jpg       카페 인테리어 (31MB)
    ├── tc02730000540.jpg       음식점 요리 (6.5MB)
    ├── tc00240101822.jpg       미용실 인테리어 (19MB)
    └── wm547945.jpg            피트니스 시설 (17MB)
```

---

## 기술 스택

- **순수 HTML / CSS / JavaScript** (프레임워크 없음, 빌드 불필요)
- **Pretendard** 폰트 (CDN 자동 로드)
- **Claude API** (`@anthropic-ai/sdk`) — AI 칼럼 자동 생성
- **GitHub Actions** — 칼럼 자동 발행 (월/수/금 오전 7시 KST)
- **GitHub Pages** — 정적 호스팅 (배포 예정)

---

## 색상 팔레트

| 페이지 | 메인 | 액센트 |
|--------|------|--------|
| 메인 / 자영업자 / 칼럼 | `#1fa3a4` 틸 | `#FF7849` 코랄 |
| 전문직 (프리미엄) | `#0A0A0A` 블랙 | `#D4AF37` 클래식 골드 |

---

## 회사 정보

- **회사명:** 몽땅마케팅
- **대표번호:** 010-2339-9321
- **이메일:** contact@dcdcompany.com
- **주소:** 청주시 청원구 율량동 881

---

## 상담 신청 폼

폼 제출 시 → 사용자 메일 앱이 열림 → `contact@dcdcompany.com`으로 발송 (mailto 방식)

자동 작성 본문에 포함되는 정보:
- 기본: 이름 / 연락처 / 업체명 / 업종 / 지역
- 운영 현황: 운영 기간 / 직원 수 / 현재 마케팅 (서브페이지만)
- 상담: 예산 / 가장 시급한 고민 / 희망 상담 방식
- 동의: 개인정보 수집 / 신청 일시

---

## AI 자동 칼럼 시스템

### 동작 방식
1. GitHub Actions가 매주 월·수·금 오전 7시 자동 실행
2. `data/keywords.json`에서 미사용 키워드 1개 선택
3. Claude API로 SEO 최적화 칼럼 작성 (1500~2500자)
4. `column/[YYYY-MM-DD-slug].html` 자동 생성
5. `column/index.html` 목록에 카드 자동 추가
6. `sitemap.xml` 자동 갱신
7. GitHub에 자동 commit & push

### 비용
- Claude API: 월 12편 ≈ **840원/월**
- GitHub Pages: **무료**
- GitHub Actions: **무료** (월 2,000분 한도)

---

## 셋업 (사장님이 1회 진행, 약 10분)

1. **Anthropic API 키 발급** — https://console.anthropic.com
2. **GitHub Secrets 등록** — repo Settings → Secrets → `ANTHROPIC_API_KEY`
3. **GitHub Pages 활성화** — repo Settings → Pages → main / root
4. **첫 칼럼 테스트** — Actions 탭 → Run workflow
5. **검색엔진 등록**
   - 구글: https://search.google.com/search-console
   - 네이버: https://searchadvisor.naver.com

---

## GitHub 저장소

https://github.com/univerlabmedia2-byte/dcd-landing

---

## 명령어 참고

```bash
# 로컬에서 칼럼 생성 테스트
export ANTHROPIC_API_KEY="sk-ant-..."
npm install
node scripts/generate-column.js

# 변경 사항 GitHub 푸시
git add -A
git commit -m "update: 변경 내용"
git push
```

---

## 작업 이력

총 17번의 GitHub 커밋으로 완성:
1. 초기 랜딩페이지 (12개 섹션)
2. 메인 컬러 #1fa3a4 + 회사명 몽땅마케팅
3. 케이스 슬라이더 4개 이미지 적용
4. FAQ 답변 카피 다듬기
5. 폼 필드 9개로 확장 (전체 필수)
6. mailto 이메일 발송 연동
7. 서브페이지 추가 (자영업자/전문직/칼럼)
8. AI 자동 칼럼 시스템 구축
9. 전문직 페이지 블랙+골드 프리미엄 테마
10. 폼 select 가독성 개선
11. 회사 정보 업데이트 (010-2339-9321 / 청주시)
