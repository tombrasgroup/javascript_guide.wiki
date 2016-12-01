# RxJS 5

## Queueing
Given a stream that has an array of values you need to transform (or preload or do anything with) asynchronously, you can  create an array of observables from that array and then zip or concat over that array and flatMap over that zip/concat. This will cause the stream to continue only when all the inner observables have returned.

```js
	stream$.flatMap(array => {
		// map over array returning observables - this can be nested and flattened
		let observablesArray = array.map(arrayItem => {
		return Rx.Observable.fromPromise(promiseFunction(arrayItem))
			// whatever other rx-y things you need to do
			.retry(2)
			// what do we really want to do with these errors
			.catch(e => {
				return Rx.Observable.of({
					errorStatus: true,
					error: e
				});
			});
		});
		// zip will return when all promises return - order not guaranteed
		// use concat instead of zip if order matters
		return Rx.Observable.zip.apply(null, observablesArray);
	}).subscribe(...);
```