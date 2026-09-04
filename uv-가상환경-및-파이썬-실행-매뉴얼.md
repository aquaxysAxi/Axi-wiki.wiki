# uv 가상환경 및 파이썬 실행 매뉴얼

## 목차

1. [폴더 생성](#1-단계-03_python-폴더-생성)
2. [Python 버전 확인](#3-단계-python-버전-확인)
3. [uv 설치](#4-단계-uv-설치-파워셸-관리자-권한)
4. [uv 버전 확인 및 문제 해결](#5-단계-uv-버전-확인)
5. [Python 설치 목록 확인](#7-단계-설치된-python-목록-확인)
6. [프로젝트 생성](#9-단계-프로젝트-폴더로-이동)
7. [가상환경 생성](#11-단계-가상환경-생성)
8. [가상환경 활성화 / 비활성화](#12-단계-가상환경-활성화)
9. [VS Code에서 프로젝트 열기](#13-단계-vscode-열기)
10. [원본 자료 복사](#14-단계-원본-자료를-프로젝트에-복사)
11. [터미널에서 가상환경 진입](#16-단계-vscode-터미널-열기)
12. [파이썬 파일 실행](#18-단계-파이썬-파일-실행)
13. [LLM을 활용한 주석 해설 예시](#21-단계-llm에-주석-해설-요청)

---

## 1 단계) `03_python` 폴더 생성

```
C:\leehyoungyeol\03_python
```

## 2 단계) `py_w3schools` 폴더 생성

```
C:\leehyoungyeol\03_python\py_w3schools
```

## 3 단계) Python 버전 확인

```powershell
C:\leehyoungyeol\03_python\py_w3schools> python --version
```

**출력 예시**
```
Python 3.12.4
```

---

## 4 단계) uv 설치 (파워셸 관리자 권한)

파워셸을 **관리자 권한**으로 실행한 후 아래 명령어를 입력합니다.

```powershell
PS C:\WINDOWS\system32> winget install --id=astral-sh.uv -e
```

**설치 과정 예시**
```
Found uv [astral-sh.uv] Version 0.12.9
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
This package requires the following dependencies:
  - Packages
      Microsoft.VCRedist.2015+.x64
Downloading https://github.com/astral-sh/uv/releases/download/0.12.9/uv-x86_64-pc-windows-msvc.zip
  ██████████████████████████████  16.1 MB / 16.1 MB
Successfully verified installer hash
Extracting archive...
Successfully extracted archive
Starting package install...
Command line alias added: "uvx"
Command line alias added: "uv"
Command line alias added: "uvw"
Path environment variable modified; restart your shell to use the new value.
Successfully installed
```

> **참고**: 설치가 완료되면 **셸을 재시작**해야 `uv` 명령을 사용할 수 있습니다.

---

## 5 단계) uv 버전 확인

```powershell
PS C:\WINDOWS\system32> uv --version
```

**출력 예시**
```
uv 0.12.8 (68209e5c6 2026-08-31 x86_64-pc-windows-msvc)
```

---

## 6 단계) 설치가 안 되는 경우 (일반 사용자 권한)

관리자 권한으로 설치가 안 될 경우, **일반 사용자 권한** 파워셸에서 아래 명령어를 실행합니다.

```powershell
Get-Command uv -ErrorAction SilentlyContinue
```

또는 공식 설치 스크립트를 사용할 수 있습니다.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## 7 단계) 설치된 Python 목록 확인

```powershell
PS C:\WINDOWS\system32> uv --version
uv 0.12.8 (68209e5c6 2026-08-31 x86_64-pc-windows-msvc)

PS C:\WINDOWS\system32> uv python list
```

**출력 예시**
```
cpython-3.15.0rc1-windows-x86_64-none          <download available>
cpython-3.15.0rc1+freethreaded-windows-x86_64-none  <download available>
cpython-3.14.7-windows-x86_64-none
C:\Users\PC\AppData\Roaming\uv\python\cpython-3.14.7-windows-x86_64-none\python.exe
cpython-3.14.7-windows-x86_64-none
C:\Users\PC\.local\bin\python3.14.exe
cpython-3.14.7-windows-x86_64-none
C:\Users\PC\AppData\Roaming\uv\python\cpython-3.14-windows-x86_64-none\python.exe
```

---

## 8 단계) 특정 Python 버전 설치

```powershell
PS C:\WINDOWS\system32> uv python install 3.12
```

**출력 예시**
```
Python 3.12 is already installed
```

---

## 9 단계) 프로젝트 폴더로 이동

```powershell
PS C:\WINDOWS\system32> cd C:\leehyoungyeol\03_python\py_w3schools
PS C:\leehyoungyeol\03_python\py_w3schools>
```

---

## 10 단계) 프로젝트 초기화

```powershell
uv init myproject1
```

**생성되는 폴더/파일 구조**
```
03_python
└── py_w3schools
    └── myproject1
        ├── src/
        ├── .python-version
        ├── pyproject.toml
        └── README.md
```

---

## 11 단계) 가상환경 생성

```powershell
PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> uv venv --python 3.12
```

**출력 예시**
```
Using CPython 3.12.14
warning: The requested interpreter resolved to Python 3.12.14, which is incompatible with
the project's Python requirement: `>=3.14` (from `project.requires-python`)
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate
```

**생성 후 디렉터리 확인**
```powershell
PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> ls
```

```
디렉터리: C:\leehyoungyeol\03_python\py_w3schools\myproject1

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----      2026-09-04  오전 10:37                .venv
d-----      2026-09-04  오전 10:30                src
-a----      2026-09-04  오전 10:30              5 .python-version
-a----      2026-09-04  오전 10:30            289 pyproject.toml
-a----      2026-09-04  오전 10:30              0 README.md
```

---

## 12 단계) 가상환경 활성화

`.venv\Scripts` 폴더 안에 `activate` 관련 파일들이 생성됩니다.

```
.venv
└── Scripts
    ├── activate
    ├── activate.bat
    ├── activate.csh
    ├── activate.fish
    ├── activate.nu
    ├── activate.ps1
    ├── activate.xsh
    ├── activate_this.py
    ├── deactivate.bat
    ├── pydoc.bat
    ├── python.exe
    └── pythonw.exe
```

### 가상환경 진입
```powershell
PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> .\.venv\Scripts\activate
```

**활성화 후 프롬프트 변화**
```
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1>
```

### 가상환경 나가기
```powershell
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> deactivate
```

---

## 13 단계) VS Code 열기

```powershell
PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> code .
```

---

## 14 단계) 원본 자료를 프로젝트에 복사

### 원본 경로
```
C:\leehyoungyeol\ftpserver\02_이형열선생님_공유자료\01_파이썬문법_w3schools_프로젝트코드및해설파일\py_w3schools_11Dictionaries
```

### 프로젝트 경로
```
C:\leehyoungyeol\03_python\py_w3schools\myproject1\src\myproject1
```

원본 자료를 위 프로젝트 경로에 **복사(복붙)** 합니다.

**복사 후 예시 구조**
```
src
└── myproject1
    ├── 01_Variables
    ├── 02_DataTypes
    ├── 03_Numbers
    ├── 04_Casting
    ├── 05_Strings
    ├── 06_Booleans
    ├── 07_Operators
    ├── 08_Lists
    ├── 09_Tuples
    ├── 10_Sets
    ├── 11_Dictionaries
    ├── 12_If_..._elif_..._else
    ├── 13_Match(case)
    ├── 14_WhileLoops
    ├── 15_ForLoops
    ├── 16_Functions
    ├── 17_Decorators
    └── __init__.py
```

---

## 15 단계) 프로젝트 폴더 구조 확인

```
C:\leehyoungyeol\03_python\py_w3schools\myproject1
├── .venv
├── src
│   └── myproject1
├── .python-version
├── pyproject.toml
└── README.md
```

---

## 16 단계) VS Code 터미널 열기

VS Code에서 터미널을 여는 단축키:

```
Ctrl + `   (ESC 키 아래, Tab 키 위에 있는 백틱 키)
```

또는 메뉴에서:
- **Terminal → New Terminal** (`Ctrl + Shift + ``)

---

## 17 단계) VS Code 터미널에서 가상환경 진입 / 나가기

```powershell
# 가상환경 진입
PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> .\.venv\Scripts\activate

# 활성화 확인 (프롬프트 앞에 (myproject1) 표시됨)
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1>

# 가상환경 나가기
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1> deactivate
```

---

## 18 단계) 파이썬 파일 실행

### 방법 1) 전체 경로로 실행
```powershell
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1>
python .\src\myproject1\01_Variables\03_ManyValuestoMultipleVariables.py
```

**출력 결과**
```
Orange
Banana
Cherry
Orange
Orange
Orange
apple
banana
cherry
```

> 경로가 너무 복잡하면 아래처럼 폴더를 이동해서 실행합니다.

### 방법 2) 폴더 이동 후 실행
```powershell
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1>
cd .\src\myproject1\

(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1\src\myproject1>
python .\01_Variables\03_ManyValuestoMultipleVariables.py
```

### 방법 3) 해당 폴더까지 이동 후 실행
```powershell
(myproject1) PS C:\leehyoungyeol\03_python\py_w3schools\myproject1\src\myproject1\01_Variables>
python .\03_ManyValuestoMultipleVariables.py
```

---

## 21 단계) LLM에 주석 해설 요청

### 프롬프트 예시

```
C:\leehyoungyeol\03_python\py_w3schools\myproject1\src\myproject1\01_Variables\04_OutputVariables.py

원본 코드:
x = "Python is awesome"
print(x)
x = "Python"
y = "is"
z = "awesome"
print(x, y, z)
x = "Python "
y = "is "
z = "awesome"
print(x + y + z)
x = 5
y = 10
print(x + y)
x = 5
y = "John"
# print(x + y)  에러
x = 5
y = "John"
print(x, y)

원본 코드를 유지하고 주석으로 초급자도 이해할 수 있도록 해설 작성해줘
```

---

### 해설 예시 결과

```python
# ============================================================
# 파일명: 04_OutputVariables.py
# 주제: Python 변수 출력(Output Variables)
# 설명:
#   변수에 값을 저장하고 print() 함수를 이용해 출력하는 방법을 학습한다.
#   문자열(str), 정수(int), 여러 변수 출력, 문자열 연결 방법 등을 확인한다.
# ============================================================


# ------------------------------------------------------------
# 1. 문자열 변수 하나 출력하기
# ------------------------------------------------------------

# x 라는 변수에 "Python is awesome"이라는 문자열을 저장한다.
x = "Python is awesome"

# print() 함수는 괄호 안의 값을 화면에 출력한다.
# 따라서 x 변수에 저장된 문자열이 출력된다.
print(x)

# 출력 결과:
# Python is awesome


# ------------------------------------------------------------
# 2. 여러 개의 변수를 쉼표(,)로 출력하기
# ------------------------------------------------------------

# x 변수에 문자열 "Python"을 저장한다.
x = "Python"

# y 변수에 문자열 "is"를 저장한다.
y = "is"

# z 변수에 문자열 "awesome"을 저장한다.
z = "awesome"

# print() 안에서 여러 변수를 쉼표(,)로 구분하면
# 각각의 값 사이에 자동으로 공백이 들어간다.
print(x, y, z)

# 출력 결과:
# Python is awesome


# ------------------------------------------------------------
# 3. 문자열을 + 연산자로 연결하기
# ------------------------------------------------------------

# 문자열 끝에 공백이 포함되어 있다.
# "Python "에서 Python 뒤에 공백이 하나 존재한다.
x = "Python "

# "is "에서도 is 뒤에 공백이 하나 존재한다.
y = "is "

# 마지막 문자열에는 별도의 공백이 필요하지 않다.
z = "awesome"

# 문자열끼리 + 연산자를 사용하면
# 문자열을 서로 이어 붙일 수 있다.
print(x + y + z)

# 실제 연결 과정:
# "Python " + "is " + "awesome"
#
# 결과:
# "Python is awesome"

# 출력 결과:
# Python is awesome


# ------------------------------------------------------------
# 4. 숫자 변수끼리 더하기
# ------------------------------------------------------------

# x 변수에 정수 5를 저장한다.
x = 5

# y 변수에 정수 10을 저장한다.
y = 10

# x와 y 모두 정수(int)이므로
# + 연산자는 숫자 덧셈을 수행한다.
print(x + y)

# 계산:
# 5 + 10 = 15

# 출력 결과:
# 15


# ------------------------------------------------------------
# 5. 숫자와 문자열을 + 연산자로 연결하면 오류 발생
# ------------------------------------------------------------

# x 변수에는 정수(int) 5가 저장된다.
x = 5

# y 변수에는 문자열(str) "John"이 저장된다.
y = "John"

# 아래 코드는 원본 코드에서 주석 처리되어 있다.
# print(x + y)  에러

# 오류가 발생하는 이유:
#
# x는 정수(int)
# y는 문자열(str)
#
# Python에서는 정수와 문자열을 + 연산자로
# 직접 더하거나 연결할 수 없다.
#
# 즉 다음과 같은 계산은 허용되지 않는다.
#
# 5 + "John"
#
# 실행하면 다음과 비슷한 오류가 발생한다.
#
# TypeError:
# unsupported operand type(s) for +: 'int' and 'str'
#
# 문자열로 연결하고 싶다면 숫자를 str() 함수로 변환할 수 있다.
#
# 예:
# print(str(x) + y)
#
# 출력:
# 5John
#
# 공백까지 넣으려면:
# print(str(x) + " " + y)
#
# 출력:
# 5 John


# ------------------------------------------------------------
# 6. 서로 다른 자료형을 쉼표(,)로 출력하기
# ------------------------------------------------------------

# x 변수에 정수 5를 저장한다.
x = 5

# y 변수에 문자열 "John"을 저장한다.
y = "John"

# print() 함수에서 쉼표(,)를 사용하면
# 정수와 문자열처럼 서로 다른 자료형도 함께 출력할 수 있다.
#
# print()가 각각의 값을 별도로 처리하기 때문이다.
print(x, y)

# 출력 결과:
# 5 John
```

---

### 핵심 개념 정리

| 코드                    | 의미                  | 결과              |
|-------------------------|-----------------------|-------------------|
| `print(x)`              | 변수 하나 출력        | 변수 값 출력      |
| `print(x, y, z)`        | 여러 변수 출력        | 값 사이에 공백 자동 추가 |
| `print(x + y + z)`      | 문자열 연결           | 하나의 문자열로 연결 |
| `print(5 + 10)`         | 숫자 덧셈             | `15`              |
| `5 + "John"`            | 정수 + 문자열         | **오류 발생**     |
| `print(5, "John")`      | 서로 다른 자료형 출력 | `5 John`          |

---

### 초급자가 반드시 구분해야 할 부분: `+`와 `,`의 차이

#### 쉼표(`,`) 사용
```python
print("Python", "is", "awesome")
# 출력: Python is awesome
```
- `print()`가 값 사이에 **기본적으로 공백**을 넣어준다.

#### `+` 연산자 사용
```python
print("Python " + "is " + "awesome")
# 출력: Python is awesome
```
- 문자열 **자체에 필요한 공백**을 직접 넣어야 한다.

#### `+` 연산자의 자료형에 따른 동작 차이

```python
# 숫자 + 숫자
print(5 + 10)
# 결과: 15

# 문자열 + 문자열
print("5" + "10")
# 결과: 510
```

| 연산              | 결과           |
|-------------------|----------------|
| `int + int`       | 숫자 계산      |
| `str + str`       | 문자열 연결    |
| `int + str`       | **오류 발생**  |

> **핵심 포인트**  
> Python에서 `+` 연산자는 **자료형에 따라 동작이 달라진다**.

---

## 참고 사항

- 가상환경을 활성화하면 프롬프트 앞에 `(myproject1)`이 표시됩니다.
- `deactivate` 명령으로 가상환경에서 나올 수 있습니다.
- VS Code에서 터미널을 열 때 가상환경이 자동으로 활성화되지 않는 경우, 수동으로 `.venv\Scripts\activate`를 실행하세요.
- 경로가 복잡할 경우 `cd` 명령으로 해당 폴더까지 이동한 후 실행하는 것이 편리합니다.

