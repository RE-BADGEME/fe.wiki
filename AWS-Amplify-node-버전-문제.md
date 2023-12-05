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

# 버전을 낮췄더니...

![image](https://github.com/RE-BADGEME/fe/assets/107862297/ea28679a-677c-4f3a-819d-e5bbcf5a97fb)

NEXT JS 14버전이 필요로하는 최소 node 버전 18.17.0을 충족하지 못해서 에러가 발생했다.

# DOCKER를 말자

이제 나머지 방법은 도커 이미지로 관리를 하는 방법이다.