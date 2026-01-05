# PRD for JS Basics_HW_4

**Promise:-**

* A Promise is an object that represents the eventual completion or failure of an asynchronous operation.
* Promise States-
1. Pending – Initial state
2. Fulfilled – Operation successful (resolve)
3. Rejected – Operation failed (reject)
* Promise Syntax- 

`const promise = new Promise((resolve, reject) => {`

`// async logic`

`})`

`promise`

`.then(result => console.log(result))`

`.catch(error => console.log(error))`

4. Handle asynchronous code cleanly
5. Avoid callback hell
6. Used in APIs, fetch, database calls, timers
7. Foundation for async/await