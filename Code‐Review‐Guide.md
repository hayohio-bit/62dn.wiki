1. 프론트엔드 (Frontend) 검사
프론트엔드 폴더(d:\dn-project\frontend)로 이동한 뒤 실행하세요.

코드 스타일 및 문법 검사 (Lint)
bash
npm run lint
이 명령어를 실행했을 때 gs 0 (Warnings 0) 혹은 별다른 에러 메시지 없이 완료되면 코드가 깨끗한 상태입니다.
빌드 및 타입 체크 (Build)
bash
npm run build
TypeScript 타입 에러(tsc)와 Vite 빌드 프로세스를 모두 체크합니다. built in ...s 메시지가 뜨면 배포 가능한 상태로 에러가 없다는 뜻입니다.
2. 백엔드 (Backend) 검사
백엔드 폴더(d:\dn-project\backend)로 이동한 뒤 실행하세요.

컴파일 및 빌드 검사 (테스트 제외)
bash
../gradlew build -x test
자바 코드의 문법이나 의존성 에러를 체크합니다. BUILD SUCCESSFUL이 뜨면 컴파일상의 문제는 없습니다.
자동화 테스트 실행
bash
../gradlew test
작성된 유닛 테스트들을 실행합니다. (현재 환경에 따라 DB 설정 등으로 일부 실패할 수 있지만, 로직 검증에 유용합니다.)
3. 실제 구동 확인 (Manual Check)
명령어 검사 외에 실제로 화면이 잘 나오는지 확인하려면 아래 서버들을 띄우시면 됩니다.

백엔드 서버 실행: backend 폴더에서 ../gradlew bootRun
프론트엔드 서버 실행: frontend 폴더에서 npm run dev
확인: 브라우저에서 localhost:5173 등에 접속하여 제가 수정한 **관리자 페이지(Admin Dashboard)**의 각 탭이 잘 눌리는지 확인해 보세요.
가장 빠르고 확실한 방법은 프론트엔드에서 **npm run build**를 실행해 보는 것입니다. 제가 이 명령어가 통과되도록 모든 에러를 잡아두었습니다!