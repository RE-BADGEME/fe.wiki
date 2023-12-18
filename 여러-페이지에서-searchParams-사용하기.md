```javascript
const page = async ({
  searchParams,
}: {
  searchParams: {
    category: string;
  };
}) => {
  const { category } = searchParams;
  console.log(category);
  const arr = [['kim', 'jang', 'kim', 'chi', 'ma', 'si', 'seo', 'yo', 'yeah']];
  const strArr = encodeURIComponent(JSON.stringify(arr));
  console.log(strArr);

  const decoded = decodeURIComponent(strArr);
  console.log(decoded);

  // byte size
  const byteSize = Buffer.byteLength(strArr, 'utf8');
  console.log(byteSize);

  // kb size
  const kbSize = byteSize / 1024;
  console.log(kbSize);
```

나는 client 상태를 사용하기 싫다.
next를 사용하는데 client 쓰기 아깝다.

따라서 쿠키와 queryParameter을 사용하자

일단 쿼리에 배열을 넣으려면 `encodeURIComponent`가 필요하다.

그리고 쿼리가 달라진 것을 확인하려면 그 전에 상태를 기억해야한다.

그래서 쿠키를 사용할 것이다.