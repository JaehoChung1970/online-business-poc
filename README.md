# online-business-poc — Landing page + Email capture (PoC)

간단한 목적
- 온라인 비즈니스 런칭을 위한 최소 검증용(POC) 랜딩 페이지와 이메일 캡처 흐름을 빠르게 만듭니다.

구성
- index.html — 헤드라인, 혜택 요약, 이메일 캡처 폼(설치형/폼스프리/Netlify 옵션 안내)
- styles.css — 간단한 스타일
- tasks.md — 다음 작업 항목(이슈 대체)

배포(권장 순서)
1. GitHub에 푸시 → GitHub Pages로 배포(정적 사이트)
2. 이메일 수집: Formspree 또는 Netlify Forms(프로그래밍 불필요) 사용
3. 수신 이메일 자동응답/CRM 연결: Mailchimp/SendGrid/Zapier 연결

빠른 시작 (로컬)
$ cd online-business-poc
$ git init
$ git add .
$ git -c user.name='Chatbotshowcase' -c user.email='chatbot@example.com' commit -m "Initial: landing page"

Formspree 사용 예
- 1) https://formspree.io/ 에 가입 → form id 발급
- 2) index.html의 action 값을 `https://formspree.io/f/{your-form-id}`로 교체

Netlify Forms 사용 예
- data-netlify="true" 속성을 폼에 추가하고 Netlify에 배포하면 자동 수집됩니다.

다음 단계 (제가 자동으로 진행할 항목)
- 로컬 리포지토리 생성 및 초기 커밋 (완료)
- (가능 시) GitHub 원격 리포지토리 생성 및 푸시
- 기본 이슈(연동/배포/결제/추적) 생성

원하시면 지금 바로 GitHub 원격 리포 생성 및 배포(또는 다른 이메일 서비스 연동)를 진행하겠습니다.
