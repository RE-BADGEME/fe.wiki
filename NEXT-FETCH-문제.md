## NEXT FETCH BASEURL 문제

next에서 fetching을 해올때는 기존 내장 기능인 fetch만을 사용할 수 있다.
따라서 axios처럼 baseurl을 사용할 수 없다.

## NEXT ERROR 처리 문제

fetch는 에러의 내용을 그냥 에러로 퉁친다. 400번대 에러 사항이 발생했을 때 예외 처리를 해야 한다.