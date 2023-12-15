## NEXT JS Link 외부 사이트 시 새 창 열림

next js link를 사용했을 때 새 창으로 외부 링크를 띄우고 싶다.

```javascript
        <Link href={item.homepage}>
          <span>홈페이지 바로가기</span>
        </Link>
```

## 결론
link 태그를 띄울 수 없다


target="_blank" 및 rel="noopener noreferrer"은 웹 개발에서 새 창에서 링크를 열 때 발생할 수 있는 보안 및 사용자 경험에 관련된 이슈를 다루기 위한 것입니다.

target="_blank":

target="_blank"는 링크를 클릭했을 때 새 창 또는 새 탭에서 해당 링크를 열도록 지정하는 HTML 속성입니다.
그러나 이 속성을 사용할 때, 새로 열린 창이나 탭에서 window.opener를 통해 원래 페이지에 접근할 수 있는 보안 취약점이 있습니다. 이는 다른 페이지에서 window.opener를 통해 부모 창을 조작하는 스크립트 공격에 이용될 수 있습니다.
rel="noopener noreferrer":

rel 속성은 현재 링크와 연결된 리소스와의 관계를 정의합니다.
noopener은 새 창이나 탭에서 열릴 때, 새로 열리는 창이 부모 창에게 window.opener를 통한 접근을 막는 역할을 합니다. 이를 통해 위에서 언급한 보안 취약점을 방지할 수 있습니다.
noreferrer는 참조 헤더(referrer header)를 요청 시에 전송하지 않도록 지시합니다. 이는 사용자의 개인 정보를 지키기 위한 것으로, 외부 사이트로 사용자가 어디에서 왔는지에 대한 정보를 전송하지 않습니다.
따라서, 보안을 강화하고 부모 창에 민감한 정보를 노출하지 않기 위해 외부 링크를 열 때는 보통 target="_blank" rel="noopener noreferrer"를 함께 사용합니다.

이렇게 a tag의 `target _blank`를 사용 할 수 밖에 없다.