## 참고자료  
+ [자세히 쓰는 Gemini API](https://wikidocs.net/book/14285)<br>
<!-- -->
---
## 예제 시작하기
+ [[0단계] 개발 환경 준비](#0단계-개발-환경-준비)
<!-- -->
---
## [0단계] 개발 환경 준비
### GOOGLE API KEY 발급  
구글 제미나이 API를 사용하기 위해서는 구글 API 키를 발급받아야 합니다.  

01. 먼저 ai.google.dev 사이트에 접속한 후 [Get API key in Google AI Studio] 버튼을 클릭합니다.  
![사이트에 접속](https://wikidocs.net/images/page/228927/%EC%A0%9C%EB%AF%B8%EB%82%98%EC%9D%B4%EA%B0%80%EC%9E%851.png)

02. 이용 약관을 읽어보고 필요한 항목(맨 위의 항목은 필수)에 체크한 후 [Continue] 버튼을 클릭합니다.  
![Continue](https://wikidocs.net/images/page/228927/%EC%A0%9C%EB%AF%B8%EB%82%98%EC%9D%B4%EA%B0%80%EC%9E%852.png)

03. 아래와 같은 Google AI Studio 화면이 출력되면 상단의 [Get API Key] 버튼을 클릭합니다.
![Get API Key](https://wikidocs.net/images/page/228927/%EC%A0%9C%EB%AF%B8%EB%82%98%EC%9D%B4%EA%B0%80%EC%9E%853.png)

04. [Create API key in new project] 버튼을 클릭합니다.
![Create API key](https://wikidocs.net/images/page/228927/%EC%A0%9C%EB%AF%B8%EB%82%98%EC%9D%B4%EA%B0%80%EC%9E%854.png)

05. API Key가 출력되면 [Copy] 버튼을 클릭하여 API Key를 복사합니다. 타인에게 노출되면 예기치 않은 API 비용이 청구될 수 있으니 주의하기 바랍니다.
![Copy API key](https://wikidocs.net/images/page/228927/%EC%A0%9C%EB%AF%B8%EB%82%98%EC%9D%B4%EA%B0%80%EC%9E%855_.png)

### 환경 변수 등록
발급받은 키는 프로그램 내에서 노출하지 않기 위해 환경변수로 등록합니다.

+ 윈도우(명령 프롬프트)
```
> setx GOOGLE_API_KEY "발급받은 API KEY"
```
+ 리눅스(Ubuntu) 터미널
```
$ echo 'export GOOGLE_API_KEY='"발급받은 API KEY"' >> ~/.bashrc
```

### 파이썬 설치
제미나이 SDK를 사용하기 위해서는 파이썬 3.9 이상이 설치되어야 합니다.

파이썬 다운로드: https://python.org/downloads
구글 제미나이 SDK 설치
```
> pip install google-generativeai
```

### 통합개발환경(IDE)
실습 코드와 프로젝트는 .py 파일을 기준으로 진행합니다. 따라서 파이썬 파일을 직접 다룰 수 있는 vscode나 pycharm을 추천합니다.

+ vscode 다운로드: https://code.visualstudio.com

+ pycharm 커뮤니티 다운로드: https://pycharm-community-edition.softonic.kr

### 기타 설치 사항
버텍스 제미나이 SDK, Streamlit 등 이 책에서 다루는 그 밖의 도구는 해당 도구를 처음 다루는 챕터에서 설치 방법을 설명합니다.

<!-- -->
[처음으로](#예제-시작하기)
<!-- -->
---
