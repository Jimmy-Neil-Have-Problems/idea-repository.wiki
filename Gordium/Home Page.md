## Random Problem
```dataviewjs
// random one
const allProblems = await dv.pages('"Gordium/Problems"');

const total = allProblems.length;

const random = Math.floor(Math.random() * total);

dv.list([allProblems.values[random].file.link]);
```

## Current Alpha
```dataviewjs

const alpha = await dv.pages('#currentAlpha');

dv.list([alpha.values[0].file.link]);
```

## Recently Change Files
```dataviewjs
dv.list(dv.pages('"Gordium/Problems"').sort(f => f.file.mtime, "desc").limit(10).file.link);
```


