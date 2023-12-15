Shield.io의 SVG파일을 넣으려하는데 문제가 발생했다.

![image](https://github.com/RE-BADGEME/fe/assets/107862297/ac1645b3-cc18-43d3-93e0-0a9ea67575bf)

해당 사진처럼 dangerouslyAllowSVG가 허용되지 않는다는 에러이다.
해당 에러가 나는 이유에 대해서 찾아봤다.

```
The dangerouslyAllowSVG: true configuration option allows us to explicitly override these safety checks and enable the display of SVG images that contain the auto=compress,format parameter. However, it is called “dangerously” because it bypasses some of the security checks that NextJS typically applies to SVG images.
```

SVG이미지에 들어가는 NEXT JS의 security checks를 지나쳐버린다는 이유 때문에 해당 기능을 자동으로 막아둔 것이다.

auto=compress, format parameter가 들어간 SVG 이미지들은 안전 문제 때문에 이를 반려한다.
설정해둔 파일을 보면 SVG를 simpleicons에서 가져오는데 여기서 아마 문제가 발생한 것 같다. import를 2번 해줘야 하는 상황이 발생하니까!! 안그러면 svg url을 사용해야하는데 이는 shield.io 뱃지에 적용이 되지 않는다.


### 일단은 급한불은 끈다.

```javascript
const nextConfig = {
  reactStrictMode: false,
  images: {
    dangerouslyAllowSVG: true,
    domains: ['avatars.githubusercontent.com', 'img.shields.io'],
  },
```

일단은 `nextConfig` 속성에서 dangerouslyAllowSVG를 true로 설정해뒀다. 허나 이는 위험한 방법이라고 생각한다. 누가 simpleIcons에 이상한 문제를 일으키는 코드를 넣을 수 도 있으니까...!!

SVG files can contain scripts, and allowing them without proper validation can expose your application to cross-site scripting (XSS) attacks.
XSS공격에도 당할 수 있다고 한다.


그리고 svg 자체가 html코드랑 유사해서 이러한 문제가 더 심각할 수 도 있다고 한다... 따라서 svg를 이미지 url안에 넣는 방식은 최대한 피해야 할 것 같다.

이러한 문제를 해결하기 위해서 조금 더 리서치가 필요하다. 