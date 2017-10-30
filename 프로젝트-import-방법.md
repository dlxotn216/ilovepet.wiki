- 프로젝트 기반 환경은 Git, Intellij임

(1) 프로젝트 다운받기
1. 개발 PC에 git 설치 (버전은 2.1 이상)
2. 바탕화면 우클릭 -> git bash here 클릭
3. git clone https://github.com/dlxotn216/ilovepet.git 명령어 입력
4. clone이 다 된 경우 cd ilovepet
5. git branch -r 입력 후 master 브랜치 확인

(2) intellij 임포트
1. 인텔리제이 실행 후 File -> New -> Import project from existing source -> 다운받은 프로젝트 폴더 선택
2. import project from external model -> Maven 선택
3. next->next 계속 진행

(3) intellij에 lobmok 플러그인 설치
1. 인텔리제이 실행 후 ctrl+alt+s 
2. plugins -> 하단에 install jetbrains plugin -> lombok 입력 후 설치 및 인텔리제이 재시작
3. ctrl+shift+f9(Debug모드) 로 실행해서 로컬 테스트
4. default는 localhost:8000임

(5) Optional -> 데이터베이스 연결
1. HeidiSQL 같은 관리도구 없는 경우 인텔리제이 우측 Databse 탭 틀릭
2. 데이터베이스 관리 위키를 참조하여 필요한 정보 입력 후 Connection 연결 가능
