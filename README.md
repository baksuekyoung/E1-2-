# 🎯 나만의 퀴즈 게임 (Python Console Quiz Game)

Python 기본 문법, 객체지향(OOP), 파일 입출력(JSON), Git 형상 관리 및 GitHub 협업 워크플로우를 활용하여 개발한 터미널(콘솔) 기반 퀴즈 게임 프로그램입니다.

사용자는 다양한 퀴즈를 풀고, 새로운 문제를 직접 등록하며, 점수와 게임 기록을 저장할 수 있습니다.

---

## 📌 1. 프로젝트 개요

- **프로젝트명**: 나만의 퀴즈 게임
- **개발 기간**: 2026년 11월
- **개발 언어**: Python 3.10 이상
- **개발 환경**: Visual Studio Code, Terminal
- **데이터 저장**: JSON (UTF-8)
- **버전 관리**: Git, GitHub

### 주요 특징

- `Quiz` 및 `QuizGame` 클래스를 활용한 객체지향 설계
- `state.json`을 통한 퀴즈 및 점수 데이터 영구 저장
- `try/except`를 활용한 입력 오류 및 예외 처리
- 프로그램 재실행 후에도 기존 데이터 유지
- Git 브랜치 생성 및 병합을 통한 버전 관리
- GitHub 원격 저장소를 활용한 프로젝트 관리

### 추가 구현 기능 (보너스)

- 랜덤 퀴즈 출제
- 문제 수 선택
- 힌트 기능
- 퀴즈 삭제
- 점수 기록 히스토리

---

## 💡 2. 퀴즈 주제 및 선정 이유

- **퀴즈 주제**: 프로그래밍(Python), IT 상식 및 교양 퀴즈

- **선정 이유**:

프로그래밍을 처음 배우면서 익힌 Python 기초 문법과 객체지향 프로그래밍 개념을 실제 프로그램으로 구현하고 싶었습니다.

단순히 문제를 푸는 것에서 끝나는 것이 아니라, 사용자가 직접 퀴즈를 추가하고 점수를 관리할 수 있도록 구성하였습니다.

이를 통해 Python의 기본 문법뿐만 아니라 파일 입출력, 데이터 관리, 예외 처리 및 Git을 활용한 개발 과정을 종합적으로 경험하고자 하였습니다.

---

## 🚀 3. 실행 방법 (How to Run)

### ① Python 설치 확인

Python 3.10 이상이 설치되어 있어야 합니다.

터미널 또는 명령 프롬프트에서 다음 명령어를 입력합니다.

```bash
python --version
```

Python 버전이 정상적으로 표시되면 설치가 완료된 것입니다.

### ② GitHub 저장소 복제 (Clone)

터미널에서 프로젝트를 저장할 폴더로 이동한 후 다음 명령어를 실행합니다.

```bash
git clone https://github.com/baksuekyoung/E1-2-.git
```

### ③ 프로젝트 폴더 이동

```bash
cd E1-2-
```

### ④ 프로그램 실행

```bash
python main.py
```

※ 컴퓨터 환경에 따라 `python` 대신 `python3` 명령어를 사용할 수 있습니다.

### ⑤ 프로그램 종료 및 재실행

메뉴에서 종료를 선택한 후 프로그램을 다시 실행하면 저장된 퀴즈와 최고 점수를 불러옵니다.

---

## 🎮 4. 기능 목록 (Features)

| 번호 | 기능 | 주요 설명 |
|---|---|---|
| 1 | 퀴즈 풀기 | 등록된 퀴즈를 출제하고 정답 여부 확인 |
| 2 | 퀴즈 추가 | 새로운 문제와 선택지 4개, 정답 등록 |
| 3 | 퀴즈 목록 | 저장된 전체 퀴즈 확인 |
| 4 | 점수 확인 | 최고 점수 및 게임 기록 확인 |
| 5 | 종료 | 프로그램 안전하게 종료 |

### 보너스 기능

| 기능 | 설명 |
|---|---|
| 랜덤 출제 | 문제 순서를 무작위로 섞어서 출제 |
| 문제 수 선택 | 원하는 문제 개수만큼 퀴즈 진행 |
| 힌트 기능 | 문제 풀이 중 힌트 확인 및 점수 차감 |
| 퀴즈 삭제 | 등록된 퀴즈 삭제 |
| 점수 히스토리 | 게임 날짜, 정답 수 및 점수 기록 |

### 입력 및 예외 처리

- 숫자가 아닌 문자를 입력하면 오류 메시지 출력
- 허용 범위를 벗어난 숫자를 입력하면 재입력 안내
- 빈 입력에 대한 안내 메시지 제공
- Ctrl+C 및 EOFError 발생 시 안전하게 종료
- JSON 파일이 없거나 손상된 경우 기본 데이터로 복구

---

## 🗂️ 5. 프로젝트 파일 구조 (Directory Structure)

```text
E1-2-/
│
├── main.py             # 프로그램 실행 파일
├── quiz.py             # Quiz 클래스 및 퀴즈 관련 기능
├── quiz_game.py        # QuizGame 클래스 및 게임 진행 관리
│
├── state.json          # 퀴즈 및 점수 데이터 저장 파일
│
├── README.md           # 프로젝트 소개 및 사용 설명서
├── .gitignore          # Git 추적 제외 파일 설정
│
└── docs/
    └── screenshots/
        ├── menu.png        # 메인 메뉴 화면
        ├── play.png        # 퀴즈 실행 화면
        ├── add_quiz.png    # 퀴즈 추가 화면
        ├── quiz_list.png   # 퀴즈 목록 화면
        └── score.png       # 점수 확인 화면
```

### 주요 파일 설명

- **main.py**: 프로그램 시작 및 실행 담당
- **quiz.py**: 개별 퀴즈 문제, 선택지, 정답 관리
- **quiz_game.py**: 퀴즈 실행, 메뉴, 점수, 데이터 저장 및 불러오기 관리
- **state.json**: 사용자가 추가한 퀴즈와 점수 데이터 저장
- **README.md**: 프로젝트 설명 및 실행 방법 안내
- **.gitignore**: 불필요한 파일이 GitHub에 올라가지 않도록 설정

※ 실제 프로젝트의 파일명과 폴더 구조에 맞게 수정해야 합니다.

---

## 💾 6. 데이터 파일 설명 (state.json)

프로그램에서 사용하는 퀴즈와 점수 정보는 프로젝트 최상위 폴더에 있는 `state.json` 파일에 JSON 형식으로 저장됩니다.

### 데이터 저장 목적

프로그램을 종료하더라도 사용자가 추가한 퀴즈와 최고 점수, 게임 기록이 사라지지 않도록 하기 위해 사용합니다.

### 데이터 구조 예시

```json
{
    "quizzes": [
        {
            "question": "Python의 창시자는 누구인가요?",
            "choices": [
                "빌 게이츠",
                "귀도 반 로섬",
                "스티브 잡스",
                "마크 저커버그"
            ],
            "answer": 2,
            "hint": "네덜란드 출신의 프로그래머입니다."
        }
    ],
    "best_score": 100,
    "history": [
        {
            "date": "2026-11-26 18:00:00",
            "total_questions": 5,
            "correct_answers": 5,
            "score": 100
        }
    ]
}
```

### 주요 데이터 항목

| 항목 | 데이터 형식 | 설명 |
|---|---|---|
| quizzes | List | 전체 퀴즈 목록 |
| question | String | 퀴즈 문제 |
| choices | List | 4개의 선택지 |
| answer | Integer | 정답 번호 (1~4) |
| hint | String | 퀴즈 힌트 |
| best_score | Integer | 최고 점수 |
| history | List | 게임 기록 목록 |
| date | String | 게임 실행 날짜 및 시간 |
| total_questions | Integer | 전체 문제 수 |
| correct_answers | Integer | 정답 개수 |
| score | Integer | 게임 점수 |

※ 위 JSON은 데이터 구조를 설명하기 위한 예시이며, 실제 프로그램에서 사용하는 키와 저장 방식에 맞춰야 합니다.

### 데이터 저장 및 불러오기 과정

1. 프로그램 실행 시 `state.json` 파일 확인
2. 파일이 존재하면 JSON 데이터를 읽어오기
3. 파일이 없으면 기본 퀴즈 데이터 사용
4. 퀴즈 추가 및 점수 갱신 시 데이터 저장
5. 파일 오류 발생 시 예외 처리 후 기본 데이터 복구

---

## 🔧 7. Git 및 GitHub 버전 관리 (Version Control)

본 프로젝트는 Git을 활용하여 개발 과정과 기능별 변경 사항을 기록하였습니다.

### 사용한 Git 명령어

| 명령어 | 기능 |
|---|---|
| `git init` | 로컬 Git 저장소 생성 |
| `git add` | 변경 파일 스테이징 |
| `git commit` | 변경 사항 저장 |
| `git push` | GitHub 원격 저장소에 업로드 |
| `git pull` | 원격 저장소 변경 사항 가져오기 |
| `git checkout` | 브랜치 이동 및 생성 |
| `git clone` | 원격 저장소 복제 |

### GitHub 저장소 연결 및 Push

프로젝트를 처음 GitHub에 업로드하는 과정입니다.

```bash
# 1. Git 저장소 초기화
git init

# 2. 파일 추가
git add .

# 3. 첫 번째 커밋
git commit -m "Init: 프로젝트 기본 구조 생성"

# 4. 기본 브랜치 설정
git branch -M main

# 5. 원격 저장소 연결
git remote add origin https://github.com/baksuekyoung/E1-2-.git

# 6. GitHub에 업로드
git push -u origin main
```

### 기능별 커밋 관리 예시

```bash
git add .
git commit -m "Feat: 메인 메뉴 기능 구현"

git add .
git commit -m "Feat: Quiz 클래스 작성"

git add .
git commit -m "Feat: 기본 퀴즈 데이터 추가"

git add .
git commit -m "Feat: 퀴즈 출제 기능 구현"

git add .
git commit -m "Feat: 퀴즈 추가 기능 구현"

git add .
git commit -m "Feat: 퀴즈 목록 기능 구현"

git add .
git commit -m "Feat: 최고 점수 저장 기능 구현"

git add .
git commit -m "Feat: JSON 파일 저장 및 불러오기 구현"

git add .
git commit -m "Fix: 잘못된 입력 예외 처리"

git add .
git commit -m "Docs: README 프로젝트 설명 작성"
```

※ 위 커밋 메시지는 작업 기록 예시입니다. 실제 작업을 완료한 뒤 각 단계별로 커밋해야 합니다.

### 브랜치 생성 및 병합

퀴즈 출제 기능을 별도의 브랜치에서 개발한 후 main 브랜치에 병합합니다.

```bash
# 새 브랜치 생성 및 이동
git checkout -b feature/quiz-play

# 기능 개발 후 커밋
git add .
git commit -m "Feat: 퀴즈 플레이 기능 구현"

# main 브랜치로 이동
git checkout main

# 기능 브랜치 병합
git merge feature/quiz-play

# GitHub에 업로드
git push origin main
```

### Clone 및 Pull 실습

별도의 폴더에 저장소를 복제하고 원격 저장소의 변경 사항을 기존 작업 폴더에 반영합니다.

```bash
# 별도 폴더에 저장소 복제
git clone https://github.com/baksuekyoung/E1-2-.git E1-2-copy

# 복제된 폴더로 이동
cd E1-2-copy

# README 파일 수정 후 커밋
git add README.md
git commit -m "Docs: Clone 실습 내용 추가"

# GitHub에 변경 사항 업로드
git push origin main

# 기존 작업 폴더로 이동
cd ../E1-2-

# 원격 저장소 변경 사항 가져오기
git pull origin main
```

### Git 작업 내역 확인

```bash
git log --oneline --graph --all
```

해당 명령어를 사용하면 브랜치 생성, 커밋 및 병합 이력을 확인할 수 있습니다.

---

## 📸 8. 실행 결과 및 스크린샷 (Screenshots)

실제 프로그램 실행 화면을 캡처하여 아래 폴더에 저장합니다.

| 파일명 | 캡처 내용 |
|---|---|
| menu.png | 메인 메뉴 화면 |
| play.png | 퀴즈 문제 및 정답 확인 화면 |
| add_quiz.png | 새로운 퀴즈 등록 화면 |
| quiz_list.png | 등록된 퀴즈 목록 |
| score.png | 최고 점수 및 게임 기록 |

스크린샷 저장 위치:

`docs/screenshots/`

---

## 🎓 9. 프로젝트를 통해 배운 점 (What I Learned)

이번 프로젝트를 통해 Python의 기본 문법을 실제 프로그램에 적용하는 경험을 하였습니다.

특히 변수, 조건문, 반복문, 함수 등의 기초 문법을 활용하여 프로그램의 실행 흐름을 구성하였고, 클래스와 객체를 이용해 기능별로 코드를 분리하는 객체지향 프로그래밍을 경험하였습니다.

또한 JSON 파일을 활용해 데이터를 저장하고 불러오는 방법을 익혔으며, 예외 처리를 통해 사용자의 잘못된 입력이나 파일 오류에 대응하는 방법을 배웠습니다.

Git과 GitHub를 활용하여 기능별 변경 이력을 관리하고, 브랜치 생성 및 병합, Clone과 Pull 실습을 통해 협업 개발의 기본 과정을 이해할 수 있었습니다.

앞으로는 이번 프로젝트에서 배운 내용을 바탕으로 더 다양한 기능을 추가하고 실제 생활에 활용할 수 있는 프로그램을 개발하고 싶습니다.

---

## 🔗 10. GitHub 저장소

- **Repository**: https://github.com/baksuekyoung/E1-2-

- **개발 언어**: Python
- **프로젝트 유형**: Python Console Application
- **학습 분야**: Python 기초 / 객체지향 프로그래밍 / JSON / Git / GitHub

