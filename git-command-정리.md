## 리포지토리 생성 및 원격 저장소 연결

1. init + remote

- 로컬 저장소에 리포지토리를 생성한 뒤 원격 저장소에 추가하는 방식

```
<!-- 로컬 저장소 생성 -->
git init

<!-- url에 원격 저장소를 추가 -->
<!-- name은 주로 origin 사용 -->
git remote add <name> <repository url>
```

2. clone

- 원격 저장소에 리포지토리를 생성한 후 로컬에 복제하는 방식

```
git clone <repository url>
```

<br>

## 스냅샷 관리

1. add

- 파일을 인덱스에 추가하는 명령어
- untracked 상태의 파일을 staged로 바꿔줌

```
git add <file or folder>
```

- 모든 파일에 대해 명령을 실행할 경우엔 . 또는 --all을 붙여줌

```
git add --all
```

2. status

- 워크 트리의 현재 상태를 보여주는 명령어
- 어떤 파일이 untracked 상태인지 확인 가능

```
git status
```

3. commit

- 리포지토리에 수정된 부분을 저장하는 명령어
- 커밋 메시지를 한줄로만 남길 때에는 -m 옵션 사용

```
git commit
git commit -m "commit message"
```

<br>

## 리포지토리 공유

1. pull

- 다른 저장소나 브랜치의 내역을 가져와 현재 저장소 내용과 합칠 때 사용

```
git pull <repository name>
```

2. push

- 로컬 저장소의 내용을 원격 저장소에 업데이트할 때 사용

```
git push <repository name> <branch name>
```

<br>

## 브랜치 관리

1. branch

- 브랜치 생성, 삭제 등 전반적인 브랜치 관리에 사용

```
<!-- branch 생성 -->
git branch <branch name>

<!-- branch 삭제 -->
git branch -d <branch name>
```

2. checkout

- 브랜치 이동시 사용

```
<!-- branch 이동 -->
git checkout <branch name>

<!-- branch 생성 후 이동 -->
git checkout -b <branch name>
```

3. merge

- 서로 다른 저장소, 브랜치의 변경 사항을 합칠 때 사용
- base가 되는 브랜치에서 명령어 사용

```
<!-- main에서 이 명령어를 사용할 경우 -->
<!-- main에 해당 branch 내용을 통합 -->
git merge <branch name>
```

<br>

## 참고

https://git-scm.com/docs
<br>
[Git 브랜치 배우기](https://learngitbranching.js.org/?locale=ko)
