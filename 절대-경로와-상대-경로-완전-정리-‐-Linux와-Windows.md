# 절대 경로와 상대 경로 완전 정리: Linux와 Windows에서 경로 이해하고 이동하기

파일과 디렉터리를 다루는 명령을 제대로 사용하려면 **경로(path)** 를 먼저 이해해야 한다. 경로는 운영체제 안에서 파일이나 디렉터리의 위치를 나타내는 주소다.

이 글은 Linux와 Windows를 가장 큰 두 카테고리로 나누어 다음 내용을 자세히 설명한다.

- 절대 경로와 상대 경로의 정확한 개념
- 루트, 홈 디렉터리, 현재 디렉터리, 부모 디렉터리
- 한 번에 목적지로 이동하는 방법
- 한 단계씩 이동하는 방법
- Linux의 Bash 계열 셸에서 사용하는 경로와 명령
- Windows 명령 프롬프트(CMD)와 PowerShell의 차이
- Windows에서 특히 혼동하기 쉬운 `C:\\dir`, `\\dir`, `C:dir`의 차이
- 공백, 한글, 특수문자가 포함된 경로 처리
- 심볼릭 링크, 경로 정규화, 대소문자, 네트워크 경로
- WSL에서 Linux 경로와 Windows 경로를 연결하는 방법
- 스크립트에서 안전하게 경로를 만드는 방법
- 자주 발생하는 오류와 해결 방법

---

## 1. 경로를 이해하기 위한 공통 개념

### 1.1 파일 시스템을 나무 구조로 생각하기

파일 시스템은 보통 나무(tree) 구조로 설명한다. 디렉터리 안에 다른 디렉터리와 파일이 들어 있고, 각 디렉터리는 다시 하위 항목을 가질 수 있다.

예를 들어 다음과 같은 구조가 있다고 가정하자.

```text
project/
├── README.md
├── docs/
│   ├── guide.md
│   └── images/
│       └── logo.png
└── src/
    ├── main.cpp
    └── util/
        └── path.cpp
```

`project` 디렉터리에서 `logo.png`를 가리키려면 `docs/images/logo.png`처럼 여러 디렉터리 이름을 연결한다. 이때 어디를 출발점으로 삼느냐에 따라 절대 경로와 상대 경로가 나뉜다.

### 1.2 절대 경로란?

**절대 경로(absolute path)** 는 파일 시스템의 기준점부터 대상까지의 전체 위치를 적은 경로다.

- Linux의 기준점은 루트 디렉터리 `/`다.
- Windows의 일반적인 기준점은 드라이브 루트(`C:\`, `D:\`) 또는 네트워크 공유 루트(`\\server\share`)다.
- 현재 작업 디렉터리가 어디인지와 관계없이 같은 대상을 가리킨다.

예:

```text
Linux   : /home/jinho/project/docs/guide.md
Windows : C:\Users\jinho\project\docs\guide.md
UNC     : \\fileserver\team\project\docs\guide.md
```

절대 경로는 길 수 있지만, 출발 위치에 영향을 받지 않아 대상이 명확하다는 장점이 있다.

### 1.3 상대 경로란?

**상대 경로(relative path)** 는 어떤 기준 디렉터리에서 대상까지 가는 경로만 적은 것이다. 터미널 명령에서는 일반적으로 **현재 작업 디렉터리(current working directory)** 가 기준이 된다.

현재 위치가 `project`라면 다음 경로는 모두 상대 경로다.

```text
README.md
docs/guide.md
docs/images/logo.png
src/util/path.cpp
```

현재 위치가 바뀌면 같은 문자열이 다른 대상을 가리키거나, 존재하지 않는 경로가 될 수 있다.

### 1.4 현재 디렉터리 `.`과 부모 디렉터리 `..`

대부분의 운영체제와 셸에서 다음 표기가 사용된다.

| 표기 | 의미 | 예 |
|---|---|---|
| `.` | 현재 디렉터리 | `./run.sh`, `.\run.ps1` |
| `..` | 부모 디렉터리, 즉 한 단계 위 | `../docs`, `..\docs` |
| `../..` 또는 `..\..` | 두 단계 위 | 상위 디렉터리로 두 번 이동 |

`..`은 “바로 이전에 방문했던 위치”가 아니다. **파일 시스템 구조에서 현재 디렉터리를 포함하는 부모 디렉터리**를 뜻한다. 바로 전에 있던 위치로 돌아가는 명령은 Linux에서는 보통 `cd -`, PowerShell에서는 위치 기록을 활용한 별도 방법을 사용한다.

### 1.5 현재 작업 디렉터리란?

프로세스마다 “현재 위치”가 있다. 터미널에서 프로그램을 실행하면 그 프로그램은 보통 터미널의 현재 작업 디렉터리를 물려받는다.

예를 들어 현재 위치가 프로젝트 루트이고 다음 명령을 실행한다면,

```bash
python scripts/build.py
```

`scripts/build.py`는 현재 위치를 기준으로 찾는다. 프로그램 내부에서 `config.json` 같은 상대 경로를 열 때도 일반적으로 **실행 파일이 저장된 디렉터리**가 아니라 **프로세스의 현재 작업 디렉터리**를 기준으로 찾는다는 점이 중요하다.

### 1.6 경로 구분자

| 환경 | 일반적인 구분자 | 예 |
|---|---|---|
| Linux | `/` | `/home/jinho/docs` |
| Windows CMD/PowerShell | `\` | `C:\Users\jinho\docs` |
| Windows의 많은 API와 프로그램 | `\` 및 `/`를 일부 또는 대부분 허용 | `C:/Users/jinho/docs` |

Windows 프로그램이 `/`를 허용하더라도 모든 명령과 모든 문맥에서 완전히 동일하다고 가정하면 안 된다. 특히 CMD의 일부 명령은 `/`로 시작하는 문자열을 옵션으로 해석할 수 있으므로 Windows 명령 예제에서는 기본적으로 `\`를 사용하는 편이 안전하다.

---

# 2. Linux의 절대 경로와 상대 경로

## 2.1 Linux 파일 시스템의 출발점: `/`

Linux는 `/` 하나에서 시작하는 단일 디렉터리 트리를 사용한다. `/`를 **루트 디렉터리(root directory)** 라고 한다.

```text
/
├── bin/
├── etc/
├── home/
│   ├── jinho/
│   └── guest/
├── tmp/
├── usr/
└── var/
```

`/home/jinho`와 `/var/log`는 모두 `/`에서 시작하는 절대 경로다. 별도의 디스크나 파티션도 보통 `/mnt/data`, `/media/user/disk` 같은 디렉터리에 마운트되어 하나의 트리 안에 나타난다.

## 2.2 Linux 절대 경로의 판별 방법

Linux 경로가 `/`로 시작하면 절대 경로다.

```bash
/home/jinho
/home/jinho/project/src/main.cpp
/etc/hosts
/var/log/syslog
/tmp/output.txt
```

현재 위치가 어디든 `/etc/hosts`는 같은 파일을 가리킨다.

```bash
cd /home/jinho
cat /etc/hosts

cd /tmp
cat /etc/hosts
```

두 `cat` 명령은 동일한 `/etc/hosts`를 읽는다.

## 2.3 Linux 상대 경로의 판별 방법

`/`로 시작하지 않는 일반 경로는 현재 작업 디렉터리를 기준으로 해석된다.

```bash
docs
docs/guide.md
./docs/guide.md
../README.md
../../shared/config.json
```

현재 위치가 `/home/jinho/project`라면 다음 두 경로는 같은 대상을 가리킨다.

```text
절대 경로: /home/jinho/project/docs/guide.md
상대 경로: docs/guide.md
```

`./docs/guide.md`도 같은 대상이다. 일반적인 파일 접근에서는 `docs/guide.md`와 `./docs/guide.md`가 같지만, 실행 파일을 실행할 때는 `./`가 중요하다.

```bash
./my_program
```

Linux 셸은 보안과 예측 가능성을 위해 현재 디렉터리를 실행 파일 검색 경로인 `$PATH`에서 제외하는 경우가 많다. 따라서 현재 디렉터리의 실행 파일은 `my_program`이 아니라 `./my_program`으로 실행해야 하는 경우가 일반적이다.

## 2.4 홈 디렉터리와 `~`

사용자의 홈 디렉터리는 보통 다음과 같다.

```text
/home/사용자이름
```

관리자 계정 `root`의 홈은 보통 `/root`다.

Bash 같은 셸에서 `~`는 현재 사용자의 홈 디렉터리로 확장된다.

```bash
cd ~
cd ~/project
cat ~/.bashrc
```

예를 들어 사용자 이름이 `jinho`라면 셸은 `~/project`를 `/home/jinho/project`로 바꾼 뒤 명령을 실행한다.

중요한 점은 `~`가 Linux 커널 수준의 특별한 경로 문자가 아니라 **셸이 처리하는 확장 문법**이라는 것이다. 다음 차이도 알아두자.

```bash
echo ~       # 홈 경로로 확장됨
echo "~"     # 따옴표 때문에 보통 물결표 문자 그대로 출력됨
```

홈 경로가 필요할 때 스크립트에서는 `~`뿐 아니라 환경 변수 `$HOME`도 자주 사용한다.

```bash
cd "$HOME/project"
```

변수 경로에는 공백이 있을 가능성을 고려하여 큰따옴표를 사용하는 습관이 좋다.

## 2.5 현재 위치 확인: `pwd`

```bash
pwd
```

예상 출력:

```text
/home/jinho/project
```

`pwd`는 print working directory의 약자다.

심볼릭 링크를 거쳐 이동한 경우 셸이 기억하는 논리 경로와 실제 물리 경로가 다를 수 있다.

```bash
pwd      # 일반적으로 논리 경로
pwd -L   # 논리 경로
pwd -P   # 심볼릭 링크를 해석한 물리 경로
```

## 2.6 디렉터리 내용 확인: `ls`

```bash
ls
ls -l
ls -la
ls /var/log
ls ../docs
```

- `ls`: 현재 디렉터리 내용 표시
- `ls -l`: 상세 정보 표시
- `ls -a`: 점(`.`)으로 시작하는 숨김 항목 포함
- `ls -la`: 상세 정보와 숨김 항목을 함께 표시

이동하기 전에 `ls 대상경로`로 목적지가 존재하는지 확인할 수 있다.

## 2.7 한 단계씩 이동하기

다음 구조를 사용하자.

```text
/home/jinho/project/docs/images
```

루트에서 한 단계씩 내려가려면 다음과 같이 입력한다.

```bash
cd /
cd home
cd jinho
cd project
cd docs
cd images
```

각 명령 뒤에 `pwd`를 실행하면 위치가 단계적으로 변한다.

```text
/
/home
/home/jinho
/home/jinho/project
/home/jinho/project/docs
/home/jinho/project/docs/images
```

한 단계 위로 이동하려면 다음과 같이 입력한다.

```bash
cd ..
```

`/home/jinho/project/docs/images`에서 세 단계 위인 `project`로 한 단계씩 이동하려면 다음과 같다.

```bash
cd ..   # /home/jinho/project/docs
cd ..   # /home/jinho/project
```

주석을 제외하면 `cd ..`를 두 번 실행한 것이다. `images -> docs`가 한 단계, `docs -> project`가 한 단계다.

## 2.8 한 번에 이동하기

현재 위치와 관계없이 절대 경로를 사용하면 한 번에 이동할 수 있다.

```bash
cd /home/jinho/project/docs/images
```

현재 위치가 `/home/jinho/project`라면 상대 경로로도 한 번에 이동할 수 있다.

```bash
cd docs/images
```

현재 위치가 `/home/jinho/project/src/util`이고 `/home/jinho/project/docs/images`로 이동하려면 다음과 같다.

```bash
cd ../../docs/images
```

해석 과정은 다음과 같다.

1. 첫 번째 `..`: `util`에서 `src`로 이동
2. 두 번째 `..`: `src`에서 `project`로 이동
3. `docs/images`: `project` 아래의 `docs/images`로 이동

복잡한 상대 경로가 잘못될 가능성이 높다면 절대 경로가 더 읽기 쉽다.

```bash
cd /home/jinho/project/docs/images
```

## 2.9 루트, 홈, 이전 위치로 즉시 이동하기

```bash
cd /     # 루트 디렉터리
cd ~     # 현재 사용자의 홈
cd       # 인수 없이 실행해도 일반적으로 홈
cd -     # 직전에 있던 작업 디렉터리
```

예:

```bash
cd /var/log
cd /home/jinho/project
cd -
```

마지막 `cd -`를 실행하면 일반적으로 `/var/log`로 돌아간다. 다시 `cd -`를 실행하면 `/home/jinho/project`로 돌아가 두 위치를 번갈아 이동할 수 있다.

관련 환경 변수도 있다.

```bash
echo "$PWD"       # 현재 작업 디렉터리
echo "$OLDPWD"    # 직전 작업 디렉터리
```

## 2.10 디렉터리 스택: `pushd`, `popd`, `dirs`

여러 위치를 오갈 때는 디렉터리 스택이 편리하다.

```bash
pushd /var/log
pushd /home/jinho/project
dirs
popd
popd
```

- `pushd 경로`: 현재 위치를 스택에 보관하면서 새 위치로 이동
- `popd`: 스택 맨 위 위치를 꺼내 이동
- `dirs`: 스택 내용 표시

단, POSIX 표준 `sh`의 모든 구현에서 동일하게 제공된다고 가정하면 안 된다. Bash와 Zsh 등에서 주로 사용한다.

## 2.11 공백과 특수문자가 있는 Linux 경로

다음 디렉터리 이름에는 공백이 있다.

```text
/home/jinho/My Project
```

공백을 그대로 쓰면 셸이 인수를 둘로 나누므로 큰따옴표 또는 역슬래시 이스케이프를 사용한다.

```bash
cd "/home/jinho/My Project"
cd /home/jinho/My\ Project
```

한글 경로도 인코딩 환경이 정상이라면 동일하게 사용할 수 있다.

```bash
cd "/home/jinho/개인 문서/프로젝트"
```

변수가 포함되면 큰따옴표가 특히 중요하다.

```bash
PROJECT_DIR="/home/jinho/My Project"
cd "$PROJECT_DIR"
```

다음처럼 따옴표 없이 쓰면 공백, 와일드카드, 빈 값 때문에 예상치 못한 동작이 생길 수 있다.

```bash
# 권장하지 않음
cd $PROJECT_DIR
```

## 2.12 대소문자 구분

일반적인 Linux 파일 시스템에서는 대소문자를 구분한다.

```text
Documents
documents
DOCUMENTS
```

위 세 이름은 서로 다른 디렉터리가 될 수 있다.

```bash
cd Documents
```

라는 명령은 `documents`로 이동하지 않는다. 다만 실제 동작은 마운트된 파일 시스템과 설정에 따라 달라질 수 있으므로 “Linux에서는 무조건”이라고 단정하기보다 일반적인 기본 동작으로 이해하는 것이 정확하다.

## 2.13 숨김 파일과 `.`의 관계

Linux에서는 이름이 `.`으로 시작하는 파일과 디렉터리를 관례적으로 숨김 항목으로 취급한다.

```text
.bashrc
.config/
.git/
```

현재 디렉터리를 뜻하는 `.`과 이름의 첫 글자가 점인 숨김 파일은 관련된 모양이지만 역할은 다르다.

```bash
ls -a
cd .config
```

## 2.14 절대 경로로 변환하고 정규화하기

상대 경로가 실제로 어느 절대 경로를 가리키는지 확인할 때 다음 명령이 유용하다.

```bash
realpath docs/../docs/guide.md
readlink -f docs/../docs/guide.md
```

예상 결과:

```text
/home/jinho/project/docs/guide.md
```

`realpath`와 `readlink -f`의 제공 여부 및 존재하지 않는 경로 처리 방식은 운영체제와 구현에 따라 다를 수 있다. 이식성이 중요한 스크립트에서는 사용 환경을 확인해야 한다.

경로 정규화는 보통 다음을 단순화한다.

- `.` 제거
- 가능한 `..` 해석
- 중복 구분자 정리
- 옵션이나 도구에 따라 심볼릭 링크 해석

하지만 문자열 형태의 `a/../b`를 무조건 `b`로 바꾸는 것이 항상 안전한 것은 아니다. `a`가 심볼릭 링크라면 실제 해석 결과가 달라질 수 있다.

## 2.15 심볼릭 링크와 논리 경로/물리 경로

예를 들어 다음 링크가 있다고 가정하자.

```bash
ln -s /mnt/data/project /home/jinho/project-link
cd /home/jinho/project-link
```

논리적으로는 `/home/jinho/project-link`에 있지만, 실제 데이터는 `/mnt/data/project`에 있다.

```bash
pwd -L
pwd -P
```

가능한 출력:

```text
/home/jinho/project-link
/mnt/data/project
```

따라서 로그, 권한, 백업, 컨테이너 마운트 문제를 분석할 때는 “사용자가 입력한 논리 경로”와 “링크를 모두 해석한 물리 경로”를 구분해야 한다.

## 2.16 `--`로 옵션과 경로 구분하기

Linux에서는 파일 이름이 `-`로 시작할 수 있다. 예를 들어 `-report.txt`를 명령에 전달하면 옵션으로 오인될 수 있다.

```bash
rm -- -report.txt
cat -- -report.txt
```

`--` 뒤의 값은 옵션이 아니라 일반 인수로 처리하라는 관례다. 모든 프로그램이 지원하는 것은 아니지만 GNU 및 많은 Unix 명령에서 널리 사용된다.

## 2.17 Bash 스크립트 자신의 위치 기준으로 파일 찾기

스크립트를 어느 디렉터리에서 실행하든 스크립트 옆의 파일을 찾고 싶을 수 있다.

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P)"
CONFIG_PATH="$SCRIPT_DIR/config/app.conf"

printf '설정 파일: %s\n' "$CONFIG_PATH"
```

여기서 중요한 점은 `$PWD`가 스크립트 파일의 위치가 아니라 **스크립트를 실행한 프로세스의 현재 작업 디렉터리**라는 것이다. Bash 전용 기능인 `${BASH_SOURCE[0]}`을 사용했으므로 순수 POSIX `sh` 스크립트에 그대로 적용하면 안 된다.

## 2.18 Linux 이동 종합 예제

현재 위치가 `/home/jinho/project/src/util`일 때:

| 목적지 | 명령 | 경로 종류 |
|---|---|---|
| 현재 위치 확인 | `pwd` | 해당 없음 |
| 부모 `src` | `cd ..` | 상대 |
| 프로젝트 루트 | `cd ../..` | 상대 |
| `docs/images` | `cd ../../docs/images` | 상대 |
| 홈 | `cd` 또는 `cd ~` | 셸의 홈 이동/확장 |
| 루트 | `cd /` | 절대 |
| `/var/log` | `cd /var/log` | 절대 |
| 직전 위치 | `cd -` | 셸 기능 |

---

# 3. Windows의 절대 경로와 상대 경로

Windows 경로는 Linux보다 형태가 다양하다. 특히 **드라이브 문자**, **현재 드라이브**, **드라이브별 현재 디렉터리**, **UNC 네트워크 경로** 때문에 단순히 “`\`로 시작하면 절대 경로”라고 설명하면 틀릴 수 있다.

## 3.1 Windows 드라이브와 루트

Windows에서는 저장 장치나 볼륨이 보통 드라이브 문자로 표시된다.

```text
C:\
D:\
E:\
```

각 드라이브에는 별도의 루트가 있다.

```text
C:\Users\jinho\Documents
D:\Work\Project
```

Linux처럼 사용자에게 보이는 모든 경로가 하나의 `/` 아래에만 연결되는 형태와 다르다.

## 3.2 Windows에서 완전한 절대 경로

로컬 드라이브의 완전한 절대 경로는 일반적으로 `드라이브 문자 + 콜론 + 역슬래시`로 시작한다.

```text
C:\Users\jinho
C:\Users\jinho\Documents\report.docx
D:\Work\AXI-wiki\README.md
```

네트워크 공유의 완전한 경로인 UNC 경로는 서버와 공유 이름으로 시작한다.

```text
\\fileserver\team
\\fileserver\team\docs\guide.md
```

UNC는 Universal Naming Convention 경로를 뜻한다. `\\서버\공유`가 기준점이며, 그 뒤에 하위 디렉터리와 파일이 이어진다.

## 3.3 Windows에서 반드시 구분해야 할 세 가지

다음 세 경로는 서로 다르다.

```text
C:\work
\work
C:work
```

| 경로 | 정확한 의미 | 완전한 절대 경로인가? |
|---|---|---|
| `C:\work` | C 드라이브 루트 아래의 `work` | 예 |
| `\work` | **현재 드라이브** 루트 아래의 `work` | 드라이브가 생략된 루트 기준 경로 |
| `C:work` | C 드라이브에서 기억 중인 현재 디렉터리를 기준으로 한 `work` | 아니요, 드라이브 상대 경로 |

### `C:\work`

현재 드라이브와 현재 위치가 무엇이든 C 드라이브 루트 아래의 `work`를 뜻한다.

### `\work`

역슬래시로 시작하지만 드라이브 문자가 없다. 현재 드라이브가 `D:`라면 `D:\work`, 현재 드라이브가 `C:`라면 `C:\work`를 뜻한다. 따라서 다른 프로세스나 환경에서도 동일한 위치를 보장하는 완전한 절대 경로는 아니다.

### `C:work`

콜론 뒤에 역슬래시가 없다. 이것은 `C:\work`가 아니다. Windows는 드라이브별 현재 디렉터리를 기억할 수 있으므로, C 드라이브의 현재 디렉터리가 `C:\Users\jinho`라면 `C:work`는 다음처럼 해석될 수 있다.

```text
C:\Users\jinho\work
```

이 차이는 배치 파일과 오래된 프로그램에서 뜻밖의 오류를 만드는 대표적인 원인이다. 절대 경로를 의도했다면 반드시 `C:\work`처럼 콜론 뒤에 역슬래시를 쓴다.

## 3.4 Windows 상대 경로

다음은 일반적인 상대 경로다.

```text
docs
docs\guide.md
.\docs\guide.md
..\README.md
..\..\shared\config.json
```

현재 위치가 `C:\Users\jinho\project`라면:

```text
절대 경로: C:\Users\jinho\project\docs\guide.md
상대 경로: docs\guide.md
```

## 3.5 Windows 명령 프롬프트(CMD)에서 현재 위치 확인

CMD에서는 인수 없이 `cd` 또는 `chdir`을 실행하면 현재 디렉터리를 표시한다.

```bat
cd
chdir
```

예상 출력:

```text
C:\Users\jinho\project
```

현재 디렉터리는 환경 변수 `%CD%`로도 확인할 수 있다.

```bat
echo %CD%
```

## 3.6 CMD에서 한 단계씩 이동하기

다음 위치로 이동한다고 가정하자.

```text
C:\Users\jinho\project\docs\images
```

C 드라이브 루트에서 한 단계씩 이동:

```bat
cd \
cd Users
cd jinho
cd project
cd docs
cd images
```

한 단계 위로 이동:

```bat
cd ..
```

두 단계 위로 한 번에 이동:

```bat
cd ..\..
```

현재 디렉터리 자체를 명시하려면 `.`을 사용한다.

```bat
dir .
```

## 3.7 CMD에서 한 번에 이동하기

같은 드라이브 안에서는 절대 경로 또는 상대 경로로 한 번에 이동할 수 있다.

```bat
cd C:\Users\jinho\project\docs\images
cd docs\images
cd ..\..\docs\images
```

## 3.8 CMD에서 다른 드라이브로 이동하기

CMD에서 다음 명령은 D 드라이브의 디렉터리를 설정하더라도 현재 드라이브가 자동으로 D로 바뀌지 않는 상황이 있을 수 있다.

```bat
cd D:\Work\Project
```

가장 명확한 방법은 `cd /d`를 사용하는 것이다.

```bat
cd /d D:\Work\Project
```

`/d`는 드라이브와 디렉터리를 함께 변경한다.

두 명령으로 나누어도 된다.

```bat
D:
cd \Work\Project
```

CMD에서 드라이브 전환 문제를 피하려면 배치 파일에서도 다음 형태가 유용하다.

```bat
cd /d "D:\Work\My Project"
```

## 3.9 CMD의 홈과 루트 이동

Windows CMD의 `cd`는 Linux의 인수 없는 `cd`처럼 자동으로 홈으로 이동하지 않는다. 인수 없는 `cd`는 현재 위치를 표시한다.

현재 드라이브의 루트로 이동:

```bat
cd \
```

사용자 프로필 디렉터리로 이동:

```bat
cd /d "%USERPROFILE%"
```

예를 들어 `%USERPROFILE%`은 보통 다음과 비슷하다.

```text
C:\Users\jinho
```

## 3.10 CMD에서 디렉터리 내용 확인: `dir`

```bat
dir
dir C:\Windows
dir ..\docs
dir /a
```

- `dir`: 현재 디렉터리 내용 표시
- `dir 경로`: 지정 경로의 내용 표시
- `dir /a`: 숨김 및 시스템 항목 등을 포함해 표시

## 3.11 CMD에서 이전 위치 관리: `pushd`, `popd`

```bat
pushd C:\Windows\System32
pushd D:\Work\Project
popd
popd
```

`pushd`는 현재 디렉터리를 스택에 보관한 후 이동하고, `popd`는 저장된 위치로 돌아간다.

UNC 경로에 대해 CMD의 `pushd`를 사용하면 명령 프롬프트가 임시 드라이브 문자를 할당하여 작업하는 경우가 있다.

```bat
pushd \\fileserver\team\docs
rem 작업 수행
popd
```

네트워크 접근 권한과 연결 상태가 필요하다.

## 3.12 CMD에서 공백과 특수문자가 있는 경로

공백이 있는 경로는 큰따옴표로 묶는다.

```bat
cd /d "C:\Program Files"
cd /d "D:\Work\My Project"
type "C:\Users\jinho\My Documents\memo.txt"
```

환경 변수도 따옴표로 묶는 편이 안전하다.

```bat
cd /d "%USERPROFILE%\My Project"
```

배치 파일에서 `&`, `|`, `<`, `>`, `(`, `)`, `^`, `%`, `!` 등은 명령 해석에 특별한 의미가 있을 수 있다. 단순히 공백만 생각해서는 부족하며, 복잡한 파일 이름을 자동 처리할 때는 CMD의 이스케이프와 지연 환경 변수 확장 규칙까지 고려해야 한다.

## 3.13 PowerShell에서 현재 위치 확인

PowerShell에서는 다음 명령을 사용한다.

```powershell
Get-Location
pwd
```

PowerShell의 `pwd`는 일반적으로 `Get-Location`의 별칭이다.

```powershell
$PWD
```

`$PWD`는 현재 위치를 나타내는 객체다. 문자열이 필요한 문맥에서는 자동 변환되기도 하지만, 명시적으로 경로 문자열을 사용할 때는 `$PWD.Path`를 사용할 수 있다.

```powershell
$PWD.Path
```

## 3.14 PowerShell에서 이동하기

정식 명령은 `Set-Location`이며 `cd`, `chdir`, `sl` 같은 별칭을 사용할 수 있다.

```powershell
Set-Location C:\Users\jinho\project
cd C:\Users\jinho\project
```

한 단계씩 이동:

```powershell
cd C:\
cd Users
cd jinho
cd project
cd docs
cd images
```

한 단계 위:

```powershell
cd ..
```

두 단계 위:

```powershell
cd ..\..
```

한 번에 상대 이동:

```powershell
cd .\docs\images
cd ..\..\docs\images
```

PowerShell의 `Set-Location`은 CMD의 `cd`와 달리 다음처럼 다른 드라이브의 전체 경로로 바로 이동할 수 있다.

```powershell
Set-Location D:\Work\Project
```

## 3.15 PowerShell에서 홈과 루트로 이동

홈으로 이동:

```powershell
cd ~
Set-Location $HOME
```

현재 드라이브의 루트로 이동:

```powershell
cd \
```

명시적으로 C 드라이브 루트로 이동:

```powershell
cd C:\
```

PowerShell의 `~`는 PowerShell이 홈 위치로 해석하는 문법이다. Linux의 Bash와 비슷해 보이지만, 셸마다 확장 규칙과 동작 세부사항이 같다고 가정해서는 안 된다.

## 3.16 PowerShell의 `Resolve-Path`

상대 경로를 확인하고 실제 경로를 구할 때 다음 명령을 사용할 수 있다.

```powershell
Resolve-Path .\docs\guide.md
Resolve-Path ..\..\shared\config.json
```

문자열 경로만 필요하면 다음처럼 쓸 수 있다.

```powershell
(Resolve-Path .\docs\guide.md).Path
```

`Resolve-Path`는 기본적으로 실제로 존재하는 경로를 해석한다. 아직 만들지 않은 파일의 절대 경로를 문자열로 조합하려면 .NET API나 `Join-Path` 등을 목적에 맞게 사용해야 한다.

```powershell
$target = Join-Path $PWD 'output\result.txt'
$target
```

## 3.17 PowerShell에서 안전하게 경로 조합하기

문자열을 직접 이어 붙이기보다 `Join-Path`를 사용하면 구분자 처리가 명확해진다.

```powershell
$projectRoot = 'D:\Work\Project'
$configPath = Join-Path $projectRoot 'config\app.json'
$configPath
```

여러 경로 작업에 유용한 명령:

```powershell
Join-Path 'D:\Work' 'Project\README.md'
Split-Path 'D:\Work\Project\README.md' -Parent
Split-Path 'D:\Work\Project\README.md' -Leaf
Test-Path 'D:\Work\Project\README.md'
```

- `Join-Path`: 경로 구성 요소 결합
- `Split-Path -Parent`: 부모 경로 구하기
- `Split-Path -Leaf`: 마지막 이름 구하기
- `Test-Path`: 대상 존재 여부 확인

## 3.18 PowerShell의 와일드카드와 `-LiteralPath`

PowerShell의 여러 명령은 `-Path`에서 `*`, `?`, `[` 같은 문자를 와일드카드로 해석한다. 파일 이름 자체에 이런 문자가 포함될 가능성이 있거나, 입력을 문자 그대로 처리해야 한다면 지원되는 명령에서 `-LiteralPath`를 사용한다.

```powershell
Get-Item -LiteralPath 'C:\Data\report[1].txt'
Remove-Item -LiteralPath 'C:\Data\report[1].txt'
```

`-LiteralPath`는 변수 확장을 막는 옵션이 아니라, 전달된 경로 안의 와일드카드 문자를 패턴으로 해석하지 않게 하는 매개변수다. 작은따옴표와 큰따옴표의 PowerShell 문자열 확장 규칙은 별개의 문제다.

## 3.19 PowerShell은 파일 시스템 외의 위치도 다룬다

PowerShell의 위치 개념은 파일 시스템에만 한정되지 않는다. Provider를 통해 레지스트리, 인증서 저장소 등도 드라이브처럼 탐색할 수 있다.

```powershell
Get-PSDrive
cd HKCU:\Software
cd Cert:\CurrentUser\My
```

이 경로는 Windows 파일 경로가 아니라 PowerShell Provider 경로다. 일반적인 파일 API에 그대로 전달할 수 없다.

파일 시스템 경로만 다룬다고 확실히 하고 싶으면 드라이브의 Provider를 확인할 수 있다.

```powershell
(Get-Location).Drive.Provider.Name
```

## 3.20 Windows 네트워크 경로와 UNC

UNC 경로 예:

```text
\\server\share
\\server\share\team\docs\report.xlsx
```

PowerShell에서는 일반적으로 직접 이동할 수 있다.

```powershell
Set-Location '\\server\share\team\docs'
```

CMD에서는 UNC를 현재 디렉터리로 사용하는 데 제약이 있는 명령과 환경이 있으므로 `pushd`가 실용적이다.

```bat
pushd \\server\share\team\docs
rem 작업
popd
```

탐색기에서 네트워크 공유를 `Z:` 같은 드라이브 문자로 연결할 수도 있지만, 서비스 계정, 관리자 권한으로 실행된 프로세스, 예약 작업, 다른 로그인 세션에서는 같은 매핑이 보이지 않을 수 있다. 자동화에는 가능하면 명시적인 UNC 경로와 적절한 인증 구성을 고려한다.

## 3.21 Windows의 대소문자

Windows의 일반적인 NTFS 사용 환경에서는 파일 이름의 대소문자를 보존하지만, 대부분의 접근은 기본적으로 대소문자를 구분하지 않는다.

```text
C:\Users\jinho\Documents
C:\USERS\JINHO\DOCUMENTS
```

보통 같은 위치로 접근할 수 있다. 그러나 디렉터리별 대소문자 구분 설정, WSL, 특정 파일 시스템, 개발 도구에 따라 동작이 달라질 수 있다. Git 프로젝트에서 `Readme.md`를 `README.md`로 바꾸는 것처럼 대소문자만 변경할 때는 특히 주의해야 한다.

## 3.22 Windows 긴 경로와 `\\?\` 접두사

Windows에는 역사적으로 `MAX_PATH`로 알려진 경로 길이 제약이 있었다. 현대 Windows와 최신 프로그램은 긴 경로를 지원할 수 있지만, 애플리케이션 매니페스트, 시스템 정책, 사용 API에 따라 여전히 제약을 만날 수 있다.

Win32 확장 길이 경로 형식의 예:

```text
\\?\C:\very\long\path\...
\\?\UNC\server\share\very\long\path\...
```

이 접두사는 단순한 장식이 아니며, 일부 경로 정규화 규칙을 달리 적용한다. 모든 프로그램이 이를 지원하는 것도 아니다. 일반 사용자가 터미널 이동을 위해 상시 사용할 문법이라기보다, 긴 경로 문제를 처리하는 프로그램과 API 문맥에서 이해해야 하는 형식이다.

## 3.23 배치 파일 자신의 위치 기준으로 이동하기

배치 파일에서 `%~dp0`는 실행 중인 배치 파일의 드라이브와 디렉터리 부분을 나타낸다.

```bat
@echo off
setlocal
cd /d "%~dp0"
echo 현재 위치: %CD%
```

`%~dp0`는 보통 끝에 역슬래시를 포함한다. `cd /d`를 함께 사용하면 배치 파일이 다른 드라이브에 있어도 드라이브까지 전환한다.

배치 파일 옆의 `config\app.ini`를 가리키려면:

```bat
set "CONFIG_PATH=%~dp0config\app.ini"
echo %CONFIG_PATH%
```

## 3.24 PowerShell 스크립트 자신의 위치 기준으로 파일 찾기

PowerShell 스크립트에서는 `$PSScriptRoot`를 사용할 수 있다.

```powershell
$configPath = Join-Path $PSScriptRoot 'config\app.json'
Write-Host "설정 파일: $configPath"
```

`$PWD`는 현재 작업 디렉터리이고 `$PSScriptRoot`는 실행 중인 스크립트 파일이 있는 디렉터리다. 둘을 혼동하면 다른 위치에서 스크립트를 실행했을 때 파일을 찾지 못한다.

## 3.25 Windows 이동 종합 예제

현재 위치가 `C:\Users\jinho\project\src\util`일 때:

| 목적지 | CMD | PowerShell | 경로 종류 |
|---|---|---|---|
| 현재 위치 확인 | `cd` | `Get-Location` | 해당 없음 |
| 부모 `src` | `cd ..` | `cd ..` | 상대 |
| 프로젝트 루트 | `cd ..\..` | `cd ..\..` | 상대 |
| `docs\images` | `cd ..\..\docs\images` | `cd ..\..\docs\images` | 상대 |
| C 드라이브 루트 | `cd \` | `cd C:\` | 루트/절대 |
| 사용자 프로필 | `cd /d "%USERPROFILE%"` | `cd $HOME` | 환경 변수/홈 |
| D 드라이브 프로젝트 | `cd /d D:\Work\Project` | `cd D:\Work\Project` | 절대 |
| 네트워크 공유 | `pushd \\server\share` | `cd '\\server\share'` | UNC 절대 |

---

# 4. Linux와 Windows 핵심 비교

| 항목 | Linux | Windows |
|---|---|---|
| 대표 루트 | `/` | `C:\`, `D:\` 등 드라이브별 루트 |
| 기본 구분자 | `/` | `\` |
| 절대 경로 예 | `/home/jinho/project` | `C:\Users\jinho\project` |
| 상대 경로 예 | `docs/guide.md` | `docs\guide.md` |
| 현재 디렉터리 | `.` | `.` |
| 부모 디렉터리 | `..` | `..` |
| 홈 이동 | `cd`, `cd ~` | CMD: `cd /d "%USERPROFILE%"`; PowerShell: `cd ~` |
| 현재 위치 확인 | `pwd` | CMD: `cd`; PowerShell: `Get-Location` |
| 내용 보기 | `ls` | CMD: `dir`; PowerShell: `Get-ChildItem` 또는 `ls` 별칭 |
| 다른 볼륨 이동 | 마운트 지점으로 `cd` | CMD: `cd /d`; PowerShell: 전체 경로로 `cd` |
| 네트워크 경로 | 마운트 후 디렉터리로 접근하는 경우가 일반적 | UNC `\\server\share` |
| 일반적인 대소문자 동작 | 구분 | 대개 구분하지 않음 |
| 사용자 홈 변수 | `$HOME` | CMD: `%USERPROFILE%`; PowerShell: `$HOME` |

---

# 5. 한 번에 이동할 것인가, 한 단계씩 이동할 것인가?

## 5.1 한 번에 이동하기 좋은 경우

- 목적지의 정확한 경로를 알고 있다.
- 반복 작업이나 스크립트다.
- 현재 위치와 무관하게 동일한 위치로 가야 한다.
- 중간 디렉터리를 확인할 필요가 없다.

Linux:

```bash
cd /home/jinho/project/src/util
```

Windows CMD:

```bat
cd /d D:\Work\Project\src\util
```

PowerShell:

```powershell
cd D:\Work\Project\src\util
```

## 5.2 한 단계씩 이동하기 좋은 경우

- 디렉터리 구조가 확실하지 않다.
- 중간마다 `ls`나 `dir`로 내용을 확인하고 싶다.
- 비슷한 이름이 많아 오타 가능성이 있다.
- 권한 오류가 어느 단계에서 생기는지 확인하고 싶다.

Linux:

```bash
cd /home
ls
cd jinho
ls
cd project
ls
```

Windows CMD:

```bat
cd /d C:\Users
dir
cd jinho
dir
cd project
dir
```

PowerShell:

```powershell
cd C:\Users
Get-ChildItem
cd jinho
Get-ChildItem
cd project
Get-ChildItem
```

## 5.3 가장 실용적인 방법: 자동 완성

경로를 모두 손으로 입력하기보다 디렉터리 이름의 일부를 입력하고 `Tab` 키로 자동 완성하면 오타를 크게 줄일 수 있다.

Linux Bash 예:

```bash
cd /home/ji<Tab>
```

Windows CMD/PowerShell 예:

```text
cd C:\Users\ji<Tab>
```

동일한 접두사를 가진 항목이 여러 개면 `Tab`을 반복하거나 셸의 후보 표시 기능을 사용할 수 있다. 자동 완성은 공백이 있는 경로의 따옴표나 이스케이프 처리에도 도움을 줄 수 있지만, 결과가 항상 의도한 항목인지 실행 전에 확인해야 한다.

---

# 6. 실전 시나리오별 예제

## 6.1 형제 디렉터리로 이동

구조:

```text
project/
├── docs/
└── src/
```

현재 위치가 `project/src`이고 `project/docs`로 이동하려면 부모로 한 단계 올라간 뒤 `docs`로 내려간다.

Linux:

```bash
cd ../docs
```

Windows:

```text
cd ..\docs
```

## 6.2 세 단계 위로 이동

Linux:

```bash
cd ../../..
```

Windows:

```text
cd ..\..\..
```

`..`의 개수를 눈으로 세기 어려워지면 `pwd`/`Get-Location`으로 확인하거나 절대 경로를 사용하는 편이 안전하다.

## 6.3 프로젝트 루트에서 파일 실행

Linux:

```bash
cd /home/jinho/project
python3 scripts/build.py
./bin/my_program
```

Windows CMD:

```bat
cd /d D:\Work\Project
py scripts\build.py
bin\my_program.exe
```

PowerShell:

```powershell
cd D:\Work\Project
py .\scripts\build.py
& .\bin\my_program.exe
```

PowerShell에서 현재 디렉터리의 실행 파일은 보통 `my_program.exe`가 아니라 `.\my_program.exe`처럼 명시한다.

## 6.4 파일을 이동하지 않고 다른 위치의 파일 읽기

파일을 사용하기 위해 반드시 그 디렉터리로 `cd`할 필요는 없다.

Linux:

```bash
cat /etc/hosts
cat ../docs/guide.md
```

Windows CMD:

```bat
type C:\Windows\System32\drivers\etc\hosts
type ..\docs\guide.md
```

PowerShell:

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
Get-Content ..\docs\guide.md
```

## 6.5 새 디렉터리를 만들고 이동

Linux:

```bash
mkdir -p /home/jinho/project/output/images
cd /home/jinho/project/output/images
```

PowerShell:

```powershell
New-Item -ItemType Directory -Path 'D:\Work\Project\output\images' -Force
Set-Location 'D:\Work\Project\output\images'
```

CMD:

```bat
mkdir D:\Work\Project\output\images
cd /d D:\Work\Project\output\images
```

## 6.6 존재 여부를 확인한 뒤 이동

Linux Bash:

```bash
target="/home/jinho/project"
if [[ -d "$target" ]]; then
    cd "$target" || exit 1
else
    printf '디렉터리가 없습니다: %s\n' "$target" >&2
fi
```

PowerShell:

```powershell
$target = 'D:\Work\Project'
if (Test-Path -LiteralPath $target -PathType Container) {
    Set-Location -LiteralPath $target
} else {
    Write-Error "디렉터리가 없습니다: $target"
}
```

---

# 7. WSL에서 Linux 경로와 Windows 경로 연결하기

WSL(Windows Subsystem for Linux)에서는 Linux 환경 안에서 Windows 드라이브가 보통 `/mnt` 아래에 마운트된다.

```text
Windows: C:\Users\jinho\project
WSL    : /mnt/c/Users/jinho/project
```

D 드라이브라면:

```text
Windows: D:\Work\Project
WSL    : /mnt/d/Work/Project
```

WSL에서 이동:

```bash
cd /mnt/c/Users/jinho/project
```

경로 변환에는 `wslpath`가 유용하다.

```bash
wslpath 'C:\Users\jinho\project'
wslpath -w /mnt/c/Users/jinho/project
```

가능한 출력:

```text
/mnt/c/Users/jinho/project
C:\Users\jinho\project
```

주의할 점:

- WSL 셸 안에서는 Linux 구분자 `/`를 사용한다.
- Windows 경로의 역슬래시는 Bash에서 이스케이프 문자로 해석될 수 있으므로 따옴표가 중요하다.
- Linux 파일 권한, 대소문자, 심볼릭 링크 동작은 Windows 프로그램에서 볼 때 차이가 날 수 있다.
- 성능이 중요한 Linux 도구 작업은 프로젝트를 WSL의 Linux 파일 시스템 안에 둘 때 더 유리한 경우가 있다.
- Windows 탐색기에서는 최근 WSL 배포판 파일에 `\\wsl$\배포판이름\...` 형식으로 접근할 수 있지만, 배포판 상태와 권한을 고려해야 한다.

---

# 8. 프로그래밍에서 경로를 다룰 때의 원칙

## 8.1 문자열 직접 연결을 피하기

다음과 같은 문자열 연결은 구분자 중복, 누락, 운영체제 차이를 만들기 쉽다.

```text
base + "/" + child
```

언어가 제공하는 경로 라이브러리를 우선 사용한다.

Python:

```python
from pathlib import Path

project_root = Path.home() / "project"
config_path = project_root / "config" / "app.json"

print(config_path)
print(config_path.resolve())
```

C++17 이상:

```cpp
#include <filesystem>
#include <iostream>

namespace fs = std::filesystem;

int main()
{
    fs::path projectRoot = fs::current_path();
    fs::path configPath = projectRoot / "config" / "app.json";

    std::cout << configPath << '\n';
}
```

.NET/PowerShell에서 기반이 되는 .NET API:

```powershell
[System.IO.Path]::Combine('D:\Work\Project', 'config', 'app.json')
[System.IO.Path]::GetFullPath('.\config\app.json')
```

## 8.2 실행 파일 위치와 현재 작업 디렉터리를 구분하기

다음 세 위치는 서로 다를 수 있다.

1. 실행 파일이 저장된 위치
2. 스크립트가 저장된 위치
3. 프로세스의 현재 작업 디렉터리

예를 들어 `D:\Tools\app.exe`를 `C:\Users\jinho`에서 실행하면 프로그램 파일 위치는 `D:\Tools`지만 현재 작업 디렉터리는 `C:\Users\jinho`일 수 있다.

설정 파일을 어디서 읽을지 프로그램 설계 단계에서 명확히 결정해야 한다.

- 실행 파일 옆
- 사용자 설정 디렉터리
- 시스템 설정 디렉터리
- 현재 작업 디렉터리
- 명령행 인수로 받은 명시적 경로

## 8.3 정규화와 실제 파일 확인은 다르다

경로 문자열을 정리하는 것과 파일 시스템에서 실제 대상을 확인하는 것은 다르다.

- lexical normalization: 문자열 수준에서 `.`과 `..` 등을 정리
- canonicalization: 심볼릭 링크 등을 해석해 실제 정규 경로 계산
- existence check: 파일이나 디렉터리가 실제로 존재하는지 확인
- authorization check: 현재 사용자가 접근 권한을 갖는지 확인

“정상적인 모양의 절대 경로”라는 사실만으로 파일 존재, 권한, 안전성이 보장되지 않는다.

## 8.4 사용자 입력 경로와 Path Traversal

웹 서버나 압축 해제 프로그램이 사용자 입력을 기반 디렉터리에 단순히 붙이면 다음 입력이 상위 디렉터리로 탈출할 수 있다.

```text
../../etc/passwd
..\..\Windows\System32\config
```

이를 Path Traversal이라고 한다. 방어할 때는 단순히 `..` 문자열을 제거하는 방식에 의존하지 않는다.

일반적인 원칙:

1. 입력을 신뢰하지 않는다.
2. 운영체제와 언어의 경로 API로 정규화한다.
3. 최종 경로가 허용된 기준 디렉터리 내부인지 경로 구성 요소 기준으로 확인한다.
4. 심볼릭 링크와 junction을 통한 탈출 가능성을 고려한다.
5. 필요한 최소 권한으로 프로세스를 실행한다.
6. 파일을 열기 전 확인과 실제 열기 사이의 경쟁 조건(TOCTOU)을 고려한다.

## 8.5 URL과 파일 경로를 혼동하지 않기

다음은 URL이다.

```text
https://example.com/docs/guide
file:///C:/Users/jinho/report.pdf
```

다음은 운영체제 파일 경로다.

```text
/home/jinho/report.pdf
C:\Users\jinho\report.pdf
```

URL과 파일 경로는 모두 `/` 같은 구분자를 사용할 수 있지만, 인코딩과 해석 규칙이 다르다. 예를 들어 URL의 `%20`은 공백 인코딩일 수 있지만 로컬 파일 경로 문자열에서 항상 자동으로 공백으로 바뀌는 것은 아니다.

---

# 9. 자주 하는 실수와 해결 방법

## 9.1 현재 위치를 확인하지 않고 상대 경로 사용

증상:

```text
No such file or directory
The system cannot find the path specified.
```

확인:

```bash
pwd
ls
```

```bat
cd
dir
```

```powershell
Get-Location
Get-ChildItem
```

## 9.2 Windows에서 `C:folder`를 `C:\folder`로 착각

잘못된 의도 표현:

```text
C:folder
```

C 드라이브 루트 아래의 폴더를 의도했다면:

```text
C:\folder
```

## 9.3 CMD에서 다른 드라이브로 이동되지 않음

다음처럼 `/d`를 사용한다.

```bat
cd /d D:\Work\Project
```

## 9.4 공백 경로를 따옴표로 묶지 않음

잘못된 예:

```text
cd C:\Program Files
```

올바른 예:

```bat
cd /d "C:\Program Files"
```

Linux:

```bash
cd "/home/jinho/My Project"
```

## 9.5 `..`을 이전 방문 위치로 오해

`..`은 부모 디렉터리다.

- Linux에서 직전 위치: `cd -`
- CMD/PowerShell에서 여러 위치 복귀: `pushd`/`popd` 또는 PowerShell 위치 기록 기능 활용

## 9.6 Linux에서 파일명 대소문자를 틀림

```bash
ls
```

로 실제 이름을 확인하고 `Tab` 자동 완성을 사용한다.

## 9.7 실행 파일 앞의 `./` 또는 `.\`를 빠뜨림

Linux:

```bash
./program
```

PowerShell:

```powershell
.\program.exe
```

현재 디렉터리가 실행 파일 검색 경로에 자동으로 포함된다고 가정하면 안 된다.

## 9.8 권한 오류를 경로 오류로 착각

경로가 존재해도 권한이 없으면 접근할 수 없다.

Linux:

```bash
ls -ld /target/path
namei -l /target/path
```

Windows PowerShell:

```powershell
Get-Acl 'C:\Target\Path'
```

오류 메시지의 “없음”과 “접근 거부”를 구분한다. 권한 문제를 무조건 관리자 실행이나 `sudo`로 덮기보다, 필요한 권한과 소유자를 먼저 확인하는 것이 안전하다.

## 9.9 심볼릭 링크나 junction 때문에 예상 위치와 다름

Linux에서는 `pwd -P`, `readlink`, `realpath`를 확인한다. Windows에서는 PowerShell의 `Get-Item`으로 링크 관련 속성을 확인할 수 있다.

```powershell
Get-Item -LiteralPath 'C:\Path\Link' | Format-List *
```

---

# 10. 빠른 참조표

## 10.1 Linux

```bash
pwd                              # 현재 위치
ls                               # 현재 디렉터리 내용
ls -la                           # 숨김 항목 포함 상세 목록
cd /                             # 루트로 이동
cd                               # 홈으로 이동
cd ~                             # 홈으로 이동
cd ..                            # 한 단계 위
cd ../..                         # 두 단계 위
cd -                             # 직전 위치
cd /home/jinho/project           # 절대 경로로 한 번에 이동
cd docs/images                   # 상대 경로로 한 번에 이동
cd "/home/jinho/My Project"      # 공백 경로
realpath ./docs/../docs/guide.md # 절대/정규 경로 확인
pushd /var/log                   # 현재 위치를 스택에 저장하고 이동
popd                             # 스택의 위치로 복귀
```

## 10.2 Windows CMD

```bat
cd                                      rem 현재 위치 표시
dir                                     rem 현재 디렉터리 내용
cd \                                    rem 현재 드라이브 루트
cd ..                                   rem 한 단계 위
cd ..\..                                rem 두 단계 위
cd /d C:\Users\jinho\project           rem 절대 경로로 이동
cd /d D:\Work\Project                   rem 드라이브까지 바꿔 이동
cd /d "%USERPROFILE%"                   rem 사용자 프로필로 이동
cd /d "D:\Work\My Project"             rem 공백 경로
pushd \\server\share\docs               rem UNC 경로로 이동
popd                                    rem 이전 스택 위치로 복귀
```

## 10.3 Windows PowerShell

```powershell
Get-Location                              # 현재 위치
Get-ChildItem                             # 현재 디렉터리 내용
Set-Location C:\                          # C 드라이브 루트
Set-Location ..                           # 한 단계 위
Set-Location ..\..                        # 두 단계 위
Set-Location $HOME                        # 홈으로 이동
Set-Location D:\Work\Project              # 다른 드라이브로 바로 이동
Set-Location 'D:\Work\My Project'         # 공백 경로
Resolve-Path .\docs\guide.md              # 실제 절대 경로 해석
Join-Path $PWD 'docs\guide.md'             # 경로 안전하게 결합
Test-Path -LiteralPath '.\docs\guide.md'   # 존재 확인
Push-Location C:\Windows                  # 위치 저장 후 이동
Pop-Location                              # 저장 위치로 복귀
```

---

# 11. 연습 문제

다음 구조를 기준으로 직접 명령을 만들어 보자.

Linux:

```text
/home/jinho/work/AXI-wiki/
├── docs/
│   └── path-guide.md
├── images/
│   └── path.png
└── scripts/
    └── publish.sh
```

Windows:

```text
D:\Work\AXI-wiki\
├── docs\
│   └── path-guide.md
├── images\
│   └── path.png
└── scripts\
    └── publish.ps1
```

문제:

1. 프로젝트 루트에서 `docs`로 상대 경로를 사용해 이동한다.
2. `docs`에서 `images`로 한 번에 이동한다.
3. `images`에서 두 단계 위로 이동한다.
4. 현재 위치를 확인한다.
5. 현재 위치와 무관하게 `scripts`로 절대 경로를 사용해 이동한다.
6. 홈 디렉터리로 이동한다.
7. 직전 위치로 돌아간다.
8. 공백이 있는 `My Project`라는 하위 디렉터리로 안전하게 이동한다.

예시 답:

Linux:

```bash
cd docs
cd ../images
cd ../..
pwd
cd /home/jinho/work/AXI-wiki/scripts
cd ~
cd -
cd "/home/jinho/work/AXI-wiki/My Project"
```

Windows CMD:

```bat
cd docs
cd ..\images
cd ..\..
cd
cd /d D:\Work\AXI-wiki\scripts
cd /d "%USERPROFILE%"
rem CMD에서는 직전 위치 전용 cd -가 없으므로 pushd/popd를 미리 사용
cd /d "D:\Work\AXI-wiki\My Project"
```

PowerShell:

```powershell
cd docs
cd ..\images
cd ..\..
Get-Location
cd D:\Work\AXI-wiki\scripts
cd $HOME
# 반복 복귀가 필요하면 Push-Location/Pop-Location을 사용
cd 'D:\Work\AXI-wiki\My Project'
```

---

# 12. 최종 정리

1. **절대 경로**는 파일 시스템의 기준점부터 전체 위치를 적는다.
2. **상대 경로**는 현재 작업 디렉터리 같은 기준 위치에서 대상까지의 경로를 적는다.
3. Linux의 완전한 절대 경로는 `/`로 시작한다.
4. Windows 로컬 경로의 완전한 절대 경로는 일반적으로 `C:\`처럼 드라이브 루트를 포함한다.
5. Windows의 `\folder`는 현재 드라이브 루트 기준이고, `C:folder`는 C 드라이브의 현재 디렉터리 기준이므로 `C:\folder`와 다르다.
6. `.`은 현재 디렉터리, `..`은 부모 디렉터리다.
7. Linux의 `~`와 PowerShell의 `~`는 홈을 편리하게 나타내지만, 셸이 해석하는 문법이라는 점을 이해해야 한다.
8. 경로에 공백이나 특수문자가 있으면 각 셸의 따옴표와 이스케이프 규칙을 지킨다.
9. 스크립트의 위치와 프로세스의 현재 작업 디렉터리는 같지 않을 수 있다.
10. 자동화와 프로그래밍에서는 문자열을 직접 연결하기보다 운영체제와 언어가 제공하는 경로 API를 사용한다.
11. 경로가 올바르게 보이는 것, 실제로 존재하는 것, 접근 권한이 있는 것, 보안상 안전한 것은 각각 별개의 문제다.
12. 경로가 헷갈리면 먼저 현재 위치를 확인하고, 디렉터리 내용을 조회한 뒤, `Tab` 자동 완성을 사용한다.

절대 경로는 **어디에서 출발하든 같은 목적지를 지정해야 할 때**, 상대 경로는 **프로젝트처럼 함께 이동하는 디렉터리 구조 안에서 관계를 표현할 때** 특히 유용하다. 둘 중 하나가 항상 더 좋은 것이 아니라, 실행 환경과 목적에 따라 적절히 선택하는 것이 핵심이다.
