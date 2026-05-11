# How to Upload Code

  <br />
  
## 0. 최신 main 브랜치로 시작합니다

작업을 시작하기 전에 `main` 브랜치를 최신 상태로 맞춥니다.

```bash
git switch main
git pull origin main
```

  <br />
  <br />

## 1. 새로운 브랜치를 만듭니다

```bash
git switch -c feat/movement-engine
# 또는
git checkout -b feat/movement-engine
```


> [!NOTE]
> 브랜치 이름은 `작업유형/작업-이름` 형식으로 작성합니다.

예시:
```bash
feat/movement-engine
fix/barcode-scan-error
docs/update-api-guide
chore/update-dependencies
```

작업 유형은 다음 기준으로 정합니다.
```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
chore: 설정, 빌드, 패키지 관리 등 기능 변경이 아닌 작업
```

  <br />
  <br />

## 2. 코드를 수정합니다

필요한 기능 구현, 버그 수정, 문서 수정 등을 진행합니다.
수정한 파일 목록은 아래 명령어로 확인할 수 있습니다.

```bash
git status
```

변경 내용을 자세히 보고 싶다면 아래 명령어를 사용합니다.

```bash
git diff
```

  <br />
  <br />
  
## 3. 깃 커밋을 작성합니다

변경한 파일을 스테이징합니다.

```bash
git add .
```
> [!CAUTION]
> 대부분의 경우 . 말고 아래 방법을 통해 적절한 범위로 나눠서 커밋해주세요!  
> 한 파일에서 코드 단위로 커밋을 하고 싶으시다면 vscode의 gui를 통해 라인별로 add 하시거나 `git add <file> -p`를 활용 할 수 있습니다

특정 파일만 추가하고 싶다면 파일명을 지정합니다.
```bash
git add 파일명
```

커밋을 작성합니다.
```bash
git commit -m "feat: add movement engine"
```

커밋 메시지는 아래 형식을 따릅니다.

```bash
작업유형: 작업 내용
```

예시:
```bash
feat: add movement engine
fix: resolve barcode scan error
docs: update api guide
chore: update dependencies
...
```

  <br />
  <br />
  
## 4. 원격 저장소에 Push합니다

처음 Push하는 브랜치라면 아래 명령어를 사용합니다.
```bash
git push -u origin feat/movement-engine   # 1에서 만든 브랜치 이름으로 업로드하시면 됩니다
```

  <br />
  <br />
  
## 5. Pull Request를 생성합니다

GitHub 저장소로 이동한 뒤, 방금 Push한 브랜치로 Pull Request를 생성합니다.
Pull Request 제목은 커밋 메시지와 비슷하게 작성합니다.

예시:
```bash
feat: add movement engine
```

Pull Request 설명에는 아래 내용을 포함하면 좋습니다.
```bash
## 작업 내용
- movement engine 기능 추가
- 로봇 이동 명령 처리 구조 작성

## 테스트 내용
- 로컬 환경에서 실행 확인
- 관련 명령어 동작 확인

## 참고 사항
- 추후 ROS 2 노드와 연결 예정
```

  <br />
  <br />
  
## 6. 코드 리뷰 후 Merge합니다

최소 한 명의 팀원의 리뷰를 받은 뒤 문제가 없다면 Pull Request를 Merge합니다.
- 현재 main branch에 pr 할 경우 colcon build가 정상적으로 수행되는지 action이 돌아갑니다.
- 만약 해당 action이 실패할 경우 해당 PR을 닫고 **반드시** 해당 문제를 해결한 뒤 다시 PR을 열어주세요


Merge 후에는 로컬 main 브랜치를 최신 상태로 갱신합니다.

```bash
git switch main
git pull origin main
```

작업이 끝난 브랜치는 필요하면 삭제할 수 있습니다.

로컬 브랜치 삭제:
```bash
git branch -d feat/movement-engine
```

원격 브랜치 삭제:
(원격 브랜치는 깃허브 GUI로 하는 게 편합니다!)
```bash
git push origin --delete feat/movement-engine
```