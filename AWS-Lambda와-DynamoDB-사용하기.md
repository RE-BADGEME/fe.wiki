# AWS Lambda란?
![image](https://github.com/RE-BADGEME/fe/assets/107862297/f9f2bac2-1224-4212-b914-f6378e8d3224)

- 백엔드를 구축하지 않고 DB와 연동해서 API를 만들어낼 수 있습니다.
- API를 작성하는데 있어서 모든 다른 요건들은 aws Lambda가 해주기 때문에 서버 관리를 할 필요가 없어서 상당히 편리합니다. labmda에서는 node, python, java등 다양한 언어로 함수를 제작할 수 있습니다.

# AWS DynamoDB란?
![image](https://github.com/RE-BADGEME/fe/assets/107862297/17e17ba1-0762-4564-8297-2b42ecaeade5)

- AWS 전용 비관계형 DB입니다. 자유롭게 객체 안에 데이터를 넣을 수 있습니다. javascript에서 객체를 만들어서 활용하는 것과 비슷합니다.
- DynamoDB에서는 table이름과 partition key, sort key가 있습니다. partition key는 말 그대로 구분을 할 수 있는 키 입니다.
- 중요한 것은 **partition key와 sort key**로만 쿼리를 진행할 수 있습니다.
- 올바른 partition key와 sort key에 대해서 알아보고 싶다면 다음의 링크를 참고해주세요.

[다이나모 디비에 대해서 완벽하게 이해하기](https://www.youtube.com/watch?v=I7zcRxHbo98)

# 이제 Lambda와 DynamoDB를 연동해서 Lambda를 활용한 API를 만들어보도록 하겠습니다.

![image](https://github.com/RE-BADGEME/fe/assets/107862297/4677a439-ee7a-41c7-b99c-1c87d6987e99)

AWS 람다 콘솔에 들어가서 




