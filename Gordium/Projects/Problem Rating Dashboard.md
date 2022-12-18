## Alpha Experiments

```dataviewjs
const rawList = await dv.query(`
	TABLE totalMotivation, totalSpeedToFailure, totalImpact
    FROM "Gordium/Problems"
`);

const parseAndAdd = (value) => {
	const parsed = parseFloat(value);

	if (isNaN(parsed)) {
		return 0;
	} else {
		return parsed;
	}
}

const rankedList = rawList.value.values.filter((a) => { 
	const total1 = parseAndAdd(a[1]) + parseAndAdd(a[2]) + parseAndAdd(a[3]);
	
	return total1 > 3;
});
```


### Ratings for CSV
```dataviewjs

const rawPages = await dv.pages('"Gordium/Problems"');

const output = rawPages.values.map((page) => {
	const {
		file,  
		totalMotivation,
		jimmyMotivation,
		neilMotivation,
		totalSpeedToFailure,
		jimmySpeedToFailure,
		neilSpeedToFailure,
		totalImpact,
		jimmyImpact,
		neilImpact,
	} = page;

	return {
		totalMotivation,
		jimmyMotivation,
		neilMotivation,
		totalSpeedToFailure,
		jimmySpeedToFailure,
		neilSpeedToFailure,
		totalImpact,
		jimmyImpact,
		neilImpact,
		time: page.file.mtime.ts,
		name: page.file.name,
	};
});

const csv = output.map((item) => {
	return Object.values(item).join(',');
}).join(',\n');

console.log('csv: ', csv);
```


### Ratings Table
```dataview
	table jimmyMotivation as "Jimmy Motivation", neilMotivation as "Neil Motivation", totalMotivation as "Total Motivation", jimmySpeedToFailure as "Jimmy Speed to Failure", neilSpeedToFailure as "Neil Speed to Failure", totalSpeedToFailure as "Total Speed to Failure", jimmyImpact as "Jimmy Impact", neilImpact as "Neil Impact", totalImpact as "Total Impact" from "Gordium/Problems"
	sort totalMotivation desc LIMIT 5
```

