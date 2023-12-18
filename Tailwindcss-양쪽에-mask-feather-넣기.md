
![image](https://github.com/RE-BADGEME/fe/assets/107862297/21b02461-a032-4548-8402-ceab13dc45e8)


```javascript

        <div className="w-full relative bg-white">
          <div
            className="w-full flex overflow-x-scroll items-center gap-3 py-3 px-6"
            ref={scrollRef}
          >
            {category.map((item: DataType) => {
              return <SItem key={item.id} item={item} />;
            })}
          </div>
          <div className="absolute top-0 -translate-x-1/2 w-12 h-full  bg-gradient-to-r from-backgroud from-80% to-transparent" />
          <div className="absolute top-0 right-0 translate-x-1/2 w-12 h-full  bg-gradient-to-l from-backgroud from-80% to-transparent" />
        </div>
```

from - to 활용해서 mask feather 넣기