# 발생한 문제
![image](https://github.com/RE-BADGEME/fe/assets/107862297/b5740f1f-c715-4f67-996b-49597823cdda)

찾아보니 운영체제에서 지원을 하지 않는 node 버전을 사용하려고 해서 문제가 발생하는 것이었다.
따라서 `amplify.yml`파일의 내용을 수정하도록 하였다.

```
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm i
    build:
      commands:
        - nvm install 17
        - npm run build
  artifacts:
    baseDirectory: .next
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```