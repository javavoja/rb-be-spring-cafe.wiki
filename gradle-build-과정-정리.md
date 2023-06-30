Welcome to the rb-be-spring-cafe wiki!

### <1. gradle 설치>

gradlew wrapper로 만들어진 프로젝트를 clone하는 경우와 달리, local에서 gradle 프로젝트 생성을 시작하려면 먼저 gradle이 설치되어 있어야 합니다. 설치과정은 다음과 같습니다.

1. gradle 버전 선택 - 의존성 체크: 사용하려는 의존성과의 호환성 이슈가 있을 수 있습니다. <br> 
예를 들어 사용이 확실한 플러그인 중 gradle 특정 넘버 이상의 버전이 필요할 수 있으므로 미리 확인합니다.<br> 
여기서는 'io.spring.dependency-management' version '1.0.15.RELEASE'와의 호환성 때문에 gradle 버전이 6.8 이상으로 제한되었습니다. 

2. gradle 파일 다운로드.
Binary-only와 Complete(checksums) 중 선택: 체크섬 파일을 다루는 것은 선택사항이며 대부분의 사용자들은 Binary-only 옵션을 선택한다고 하여 이걸 선택했습니다. 다운받은 압축파일을 압축해제하면 gradle 파일들이 들어있습니다.

3. gradle home 폴더 생성. 
gradle 설치는 수동 설정에 가깝습니다. 원하는 위치에 원하는 이름으로 직접 만들어야 합니다. 
이 정리내용의 경우는 한 사용자가 모든 프로젝트에서 공통적으로 사용할 gradle 버전을 설치하는 경우입니다.<br>  
공용 컴퓨터에서 여러 사용자마다 또는 프로젝트마다 다른 버전의 gradle을 사용하려는 경우 방법이 다를 수 있습니다.

C:/, C:/Program Files/ 등 임의로 위치를 정할 수 있습니다. <br>폴더 이름도 gradle 또는 gradle-버전넘버 등 어떻게 해도 문제가 없으므로, 다운받아 압축 해제한 폴더를 그대로 원하는 위치에 옮겨서 home 폴더로 쓰는 것도 가능합니다. 

(빌드까지 마친 이후 C:/사용자/(아이디)/.gradle/ 폴더가 확인될 수 있습니다. 이것은 자동으로 관리되는 폴더입니다. <br>
여기에도 bin폴더가 있는데 환경 변수를 여기로 설정해도 괜찮은지는 아직 확인하지 못했습니다)

4. 환경 변수 설정

- 윈도우 탐색기에서 '내 컴퓨터' 우클릭.
- '속성' 선택.
- '고급 시스템 설정' 클릭.
- '환경 변수' 클릭.
- '시스템 변수' 클릭. 시스템 변수는 시스템 전역에 영향을 주는데 제 경우 목적에 적합했습니다.
- 변수 중 'PATH'를 선택. 여러 가지 경로가 등록된 상태를 볼 수 있습니다.
- 직접 만든 gradle home의 경로에 /bin/까지 추가해서 등록. 이것으로 설치 완료.

5. 여기까지 진행 후 결과를 확인하는 방법으로 콘솔에서 gradle -v(버전확인)을 입력합니다.
설치 완료 전에 콘솔에서 이 명령어를 쓴다면 'gradle을 명령어로 인식하지 않는다'라는 메시지가 나옵니다.<br>
설치가 완료되었고, 경로 설정이 정확한 경우 다운로드 받은 버전이 출력되는 것을 확인할 수 있습니다.

설치가 되었다면 빌드를 하기 위한 다음 순서로 gradle 초기화를 할 수 있습니다.

### <2. gradle init로 초기화>

gradle은 빌드 자동화 도구이고, gradle 빌드는 아직 빌드 도구를 장착하지 않은 plain 프로젝트를 gradle 프로젝트로 바꾸는 과정입니다. <br>
빌드 도구는 기본적으로 수동으로 처리해야 하는 컴파일 및 실행을 자동화합니다.

gradle 빌드 방법은 콘솔에서 gradle build 또는 gradlew wrapper 명령 중 하나로 할 수 있습니다.<br> 

어느 방법으로 빌드하더라도, 그 전에 먼저 콘솔에서 gradle init 명령으로 초기화가 필요합니다.<br> 
초기화를 하면 build.gradle을 포함한 기본적인 gradle 프로젝트 구조가 생깁니다. 그때 빌드 명령을 쓸 수 있습니다.

명령 경로가 프로젝트 폴더 경로인지 확인한 후 gradle init를 입력합니다. 작동하며 여러가지 선택지가 나옵니다.

선택 내역:
- type of project: 2.application (1.basic보다 나은 점이 무엇인지 미확인)
- implementation language: 3.java (원하는 언어 선택)
- Split functionality across multiple subprojects: 1.no (멀티 프로젝트가 아니므로)
- Select build script DSL: 1.Groovy (큰 이유는 없는 선택)
- test fradmework: 4.JUnit Jupiter (Junit 5를 선호하여 선택)
- Project name과 Source pacakage name은 자유롭게 수정 가능하므로 부담 없이 입력.

init 완료 후 팝업의 load버튼을 누르거나 잠시 기다리면서 프로젝트 구조의 변화를 확인합니다.<br> 
application type init의 경우 초기화를 하면 gradle/, gradlew, gradlew.bat, settings.gradle,app/이 생긴 것을 볼 수 있습니다. <br> 
app/안에 빌드 필수 파일인 build.gradle이 있습니다.

gradle/wrapper, gradlew, gradlew.bat는 gradle wrapper 관련 파일입니다. <br> 
gradle wrapper는 gradle build 방법 중 하나이고 일반적으로 협업이 많은 개발 프로젝트에선 이것이 바람직한 방법입니다.

### <3. 빌드 실행>

...작성중...