![image](https://github.com/RE-BADGEME/fe/assets/107862297/c6c10897-a157-4129-ae45-9035b1518733)

이렇게 스크롤을 하면 svg 필터가 차도록 만들 예정이다.

next를 활용해서 만들었다

```javascript
'use client'

import React from 'react'
import { MotionValue, motion } from 'framer-motion'

const ProgressCircleSVG = ({progress} : {
  progress: MotionValue<number>
}) => {

  return (
    <svg id="progress" width="50" height="50" viewBox="0 0 100 100" className='fill-none'>
      <circle cx="50" cy="50" r="30" pathLength="1" className=" stroke-basic stroke-[3px]" />
        <motion.circle
          cx="50"
          cy="50"
          r="30"
          className="stroke-orange-900 stroke-[3px]"
          style={{ pathLength: progress }}
        />
    </svg>
  )
}

export default ProgressCircleSVG
```

먼저 progress 값을 가져와야 한다.

```javascript
'use client';

import React, { useRef } from 'react';
import { useScroll } from 'framer-motion';
import { DataType } from '@/types/fetchingDataTypes';
import SItem from '../SItem/SItem';
import ProgressCircleSVG from '@/public/svg/svgReactComponent/ProgressCircleSVG';

const SBanner = ({ category }: { category: DataType[] }) => {
  const ref = useRef(null);
  const { scrollXProgress } = useScroll({ container: ref });

  return (
    <div className="w-full flex items-center justify-center bg-gradient-to-t from-primary to-secondary rounded-lg p-1 shadow-sm hover:ring hover:ring-blue-500">
      <div className="w-full rounded-lg px-12 py-8 bg-backgroud">
        <ProgressCircleSVG progress={scrollXProgress} />
        <div>
          <h3>Explore by</h3>
          <strong>{category[0].partition}</strong>
        </div>
        <div
          className="w-full flex items-center gap-3 overflow-x-scroll p-3"
          ref={ref}
        >
          {category.map((item: DataType) => {
            return <SItem key={item.id} item={item} />;
          })}
        </div>
      </div>
    </div>
  );
};

export default SBanner;
```

framer motion을 통해서 만들 수 있다.

