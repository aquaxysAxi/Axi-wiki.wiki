# VS Code Copilot로 LEARN101 웹사이트 만들기

이 문서는 VS Code와 GitHub Copilot을 이용하여 React 기반 온라인 클래스 플랫폼 **LEARN101**을 만든 과정을 정리한 기록입니다.

완성된 소스 코드는 다음 저장소에서 확인할 수 있습니다.

- [webVibe-learn101 GitHub 저장소](https://github.com/aquaxysAxi/webVibe-learn101)

## 1. 작업 폴더에서 CMD와 VS Code 실행

Windows 파일 탐색기에서 다음 폴더를 엽니다.

```text
C:\chunjinho\01_html_copilot_class101_learn101
```

탐색기 주소 표시줄에 `cmd`를 입력하거나 해당 폴더에서 명령 프롬프트를 실행한 뒤 VS Code를 엽니다.

```cmd
cd /d C:\chunjinho\01_html_copilot_class101_learn101
code .
```

`code` 명령을 인식하지 못한다면 VS Code를 다시 설치하면서 **Add to PATH** 옵션을 활성화하거나, VS Code의 명령 팔레트에서 PATH 관련 설치 항목을 확인합니다.

## 2. VS Code의 Copilot에 프롬프트 전달

VS Code에서 GitHub Copilot Chat을 열고 프로젝트 요구사항을 전달했습니다. 프롬프트에는 다음과 같은 내용을 포함했습니다.

- React, TypeScript, Vite 기반 프로젝트
- React Router를 이용한 페이지 이동
- Tailwind CSS와 Lucide 아이콘 사용
- 온라인 클래스 탐색, 검색, 상세 페이지, 로그인·회원가입 UI
- Mock 클래스 및 크리에이터 데이터
- 반응형 레이아웃과 기본 접근성
- CLASS101의 정보 구조와 사용성만 참고하고 콘텐츠와 디자인은 독창적으로 제작
- 최종 TypeScript 빌드 및 동작 확인

긴 프롬프트 원문은 Wiki 본문에 중복해서 싣지 않고 파일로 연결합니다.

- [Copilot 프롬프트 보기](https://github.com/aquaxysAxi/webVibe-learn101/blob/main/prompt.txt)
- [prompt.txt 원본 다운로드](https://raw.githubusercontent.com/aquaxysAxi/webVibe-learn101/main/prompt.txt)

## 3. 결과물 생성

Copilot이 프롬프트를 바탕으로 프로젝트 구조와 화면을 생성했습니다. 주요 결과물은 다음과 같습니다.

- 홈페이지와 Hero 캐러셀
- 카테고리 및 검색 페이지
- 클래스 상세 페이지
- 로그인 및 회원가입 화면
- 내 학습 페이지
- 클래스·크리에이터 Mock 데이터
- 반응형 컴포넌트와 공통 레이아웃

생성 후에는 파일이 존재하는지만 확인하지 말고 다음 항목을 직접 점검해야 합니다.

1. `package.json`의 의존성과 실행 명령
2. TypeScript 컴파일 오류
3. 브라우저 콘솔 오류
4. 페이지 이동과 버튼 동작
5. 모바일 및 데스크톱 레이아웃
6. 프로덕션 빌드 성공 여부

## 4. 개발 환경 설정

### 4.1 Node.js와 npm 설치

Vite 프로젝트를 실행하려면 먼저 Node.js가 필요합니다. Windows에서는 [Node.js 공식 다운로드 페이지](https://nodejs.org/en/download)에서 **LTS 버전**의 Windows Installer를 내려받아 설치하는 방법이 가장 간단합니다.

Node.js 설치 프로그램에는 npm이 함께 포함됩니다. 설치가 끝나면 기존 CMD를 닫고 새 CMD를 연 다음 버전을 확인합니다.

```cmd
node -v
npm -v
```

이번 작업에서 확인한 버전은 다음과 같습니다.

```text
v24.20.0
11.19.0
```

Node.js가 인식되지 않는 경우 먼저 실행 파일 위치를 확인합니다.

```cmd
where node
where npm
```

일반적인 Windows 설치 경로는 다음과 같습니다.

```text
C:\Program Files\nodejs\
```

설치 프로그램이 PATH를 자동으로 등록하지 못했다면 현재 CMD 세션에서 다음처럼 기존 PATH 뒤에 Node.js 경로를 추가할 수 있습니다.

```cmd
set "PATH=%PATH%;C:\Program Files\nodejs"
```

작업 당시 확인한 PATH에는 다음과 같이 Node.js 경로가 포함되어 있었습니다.

```text
C:\Program Files (x86)\VMware\VMware Workstation\bin;
%SystemRoot%\system32;
%SystemRoot%;
%SystemRoot%\System32\Wbem;
%SYSTEMROOT%\System32\WindowsPowerShell\v1.0;
%SYSTEMROOT%\System32\OpenSSH;
C:\Program Files\Bandizip;
C:\Program Files (x86)\NetSarang\Xftp 8;
C:\Program Files (x86)\NetSarang\Xshell 8;
C:\Program Files\Git\cmd;
C:\Program Files\nodejs\
```

> `path 전체경로`처럼 PATH 전체를 직접 다시 입력하면 기존 항목을 실수로 누락할 수 있습니다. 가능하면 Node.js 설치 프로그램으로 등록하거나 Windows의 **환경 변수 편집**에서 `C:\Program Files\nodejs\` 항목만 추가하는 편이 안전합니다.

### 4.2 Vite 설치 방식

Vite는 일반적으로 컴퓨터 전체에 전역 설치하지 않고 프로젝트의 개발 의존성으로 관리합니다. 새 React + TypeScript 프로젝트를 처음 만드는 경우에는 다음 명령을 사용할 수 있습니다.

```cmd
npm create vite@latest learn101 -- --template react-ts
cd learn101
npm install
npm run dev
```

이번 프로젝트는 이미 `package.json`과 Vite 설정이 생성되어 있으므로 프로젝트 폴더에서 의존성만 설치했습니다.

```cmd
cd /d C:\chunjinho\01_html_copilot_class101_learn101
npm install
```

프로젝트에서 사용하는 Vite 버전은 `package.json`과 설치 결과를 기준으로 `4.5.14`입니다.

```cmd
npx vite --version
```

#### 이 프로젝트에서 Vite를 사용한 이유

LEARN101처럼 여러 페이지와 컴포넌트를 반복해서 수정하는 프론트엔드 프로젝트에서는 코드 변경 결과를 빠르게 확인하는 것이 중요합니다. Vite는 개발 중 브라우저가 필요한 모듈을 중심으로 제공하는 방식을 사용하여 개발 서버의 시작이 빠르고, 파일을 수정했을 때 전체 페이지를 다시 불러오지 않고 변경된 모듈을 즉시 반영하는 **HMR(Hot Module Replacement)**을 지원합니다.

이 프로젝트에서 Vite를 선택한 주요 이유는 다음과 같습니다.

- 개발 서버가 빠르게 시작되어 작업 대기 시간이 짧습니다.
- React 컴포넌트와 CSS를 수정하면 변경 결과를 브라우저에서 빠르게 확인할 수 있습니다.
- React + TypeScript 템플릿을 제공하여 초기 프로젝트 구성이 간단합니다.
- TypeScript, JSX, CSS, 정적 파일 처리를 위한 기본 개발 환경이 잘 갖추어져 있습니다.
- 개발할 때는 빠른 서버를 제공하고, 배포할 때는 `vite build` 명령으로 최적화된 정적 파일을 생성합니다.
- 설정이 비교적 단순하여 Copilot이 생성한 컴포넌트를 추가하고 검증하는 흐름에 잘 맞습니다.

따라서 이번 프로젝트에서는 다음과 같은 짧은 반복 작업 흐름을 만들 수 있었습니다.

```text
Copilot으로 컴포넌트 생성 또는 수정
        ↓
Vite 개발 서버가 변경 사항 감지
        ↓
브라우저에서 결과 즉시 확인
        ↓
오류 수정 후 다시 확인
```

Vite가 애플리케이션 기능 자체를 대신 구현하는 것은 아닙니다. React가 화면과 상태를 구성한다면, Vite는 개발 서버 실행, 소스 변환, 빠른 변경 반영 및 배포용 빌드를 담당하는 **개발·빌드 도구**입니다.

최신 Vite의 Node.js 요구 버전은 달라질 수 있으므로 새 프로젝트를 만들 때는 [Vite 공식 시작 문서](https://vite.dev/guide/)의 호환성 안내를 확인합니다.

### 4.3 npm install 결과 이해하기

이번 설치에서는 250개 패키지가 추가되었고 다음과 같은 경고가 출력되었습니다.

```text
added 250 packages, and audited 251 packages in 2m

58 packages are looking for funding
10 vulnerabilities (3 moderate, 7 high)
```

`deprecated` 경고는 프로젝트가 사용하는 일부 간접 의존성의 버전이 오래되었다는 뜻입니다. 설치 자체가 실패했다는 의미는 아니지만 추후 의존성 업그레이드가 필요할 수 있습니다.

보안 취약점의 상세 내용을 확인합니다.

```cmd
npm audit
```

호환성을 깨뜨리지 않는 범위의 자동 수정은 다음 명령으로 시도할 수 있습니다.

```cmd
npm audit fix
```

다음 명령은 주요 버전 변경을 동반하여 프로젝트가 동작하지 않을 수 있으므로 결과와 변경 내용을 검토하지 않은 상태에서는 실행하지 않는 것이 좋습니다.

```cmd
npm audit fix --force
```

### 4.4 npm 업데이트

작업 중 npm의 새 주요 버전 안내가 표시되어 다음 명령으로 npm을 업데이트했습니다.

```cmd
npm install -g npm@12.0.2
```

업데이트 후 새 CMD를 열어 버전을 다시 확인합니다.

```cmd
npm -v
```

프로젝트 재현성을 우선할 때는 npm을 무조건 최신 버전으로 올리기보다 Node.js LTS에 포함된 npm 버전을 그대로 사용해도 됩니다.

### 4.5 개발 서버 실행

프로젝트 폴더에서 다음 명령을 실행합니다.

```cmd
npm run dev
```

정상 실행되면 다음과 비슷한 메시지가 표시됩니다.

```text
VITE v4.5.14  ready in 580 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
➜  press h to show help
```

브라우저에서 다음 주소로 접속하여 화면을 확인합니다.

```text
http://localhost:5173/
```

개발 서버를 종료하려면 CMD에서 `Ctrl+C`를 누릅니다.

### 4.6 빌드 및 코드 검사

개발 서버에서 보이는 것만으로 작업을 끝내지 않고 프로덕션 빌드와 린트도 확인합니다.

```cmd
npm run build
npm run lint
```

이 프로젝트는 최종 업로드 전에 두 명령이 모두 성공하는 것을 확인했습니다.

## 5. 마지막 정리

전체 작업 흐름은 다음과 같습니다.

```text
작업 폴더에서 CMD 실행
        ↓
code . 명령으로 VS Code 실행
        ↓
Copilot Chat에 prompt.txt 전달
        ↓
React + TypeScript + Vite 프로젝트 생성
        ↓
npm install로 의존성 설치
        ↓
npm run dev로 브라우저 확인
        ↓
npm run build와 npm run lint로 검증
        ↓
Git 커밋 및 GitHub 저장소 업로드
```

주요 명령만 모으면 다음과 같습니다.

```cmd
cd /d C:\chunjinho\01_html_copilot_class101_learn101
code .
node -v
npm -v
npm install
npm run dev
npm run build
npm run lint
```

## 참고 자료

- [LEARN101 GitHub 저장소](https://github.com/aquaxysAxi/webVibe-learn101)
- [Copilot 프롬프트 원문](https://github.com/aquaxysAxi/webVibe-learn101/blob/main/prompt.txt)
- [Node.js 공식 다운로드](https://nodejs.org/en/download)
- [Vite 공식 시작 문서](https://vite.dev/guide/)
