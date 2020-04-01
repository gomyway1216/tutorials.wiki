### Map vs ForEach
Map just returns a new array while ForEach modifies the array
<br />
https://codeburst.io/javascript-map-vs-foreach-f38111822c0f
<br />
<br />
## Use async and await to prevent the next line to be executed.
```javascript
const fucName = async () => {
  const apiResult = await apiCall()
  console.log(apiResult)
}
```

## Understanding Async in forEach
This is a very useful link to understand async forEach and how to implement it correctly.

https://codeburst.io/javascript-async-await-with-foreach-b6ba62bbf404

## String concatenation
Use array.join("")

https://2ality.com/2011/10/string-concatenation.html

https://stackoverflow.com/questions/16124032/js-strings-vs-concat-method

## function declaration vs function expression
```javascript
console.log(funcD());
console.log(funcE());

function funcD() {
  console.log('function declaration');
}

const funcE = function() {
  console.log('function expression');
}
```
"function declaration" would be printed, but funcE would throw an error, because it is storing the function to the variable and the console.log occurs before that. 

## Javascript closure
``` javascript
function outerFunction(outerVariable) {
  const outer2 = 'hi';
  return function innerFunction(innerVariable) {
    console.log('Outer Oval:', outerVariable);
    console.log('Outer Oval:', outerVariable);
    console.log('outer2: ', outer2);
  }
}

const newFunction = outerFunction(outerVariable);
newFunction('inner');
```

## How to fetch data example from my project
```javascript
export const doFetch = requestBody => {
  const loginInfo = JSON.parse(localStorage.getItem('loginInfo'))
  if (!loginInfo || !loginInfo.token) {
    window.location = '/auth'
  }

  const { token } = loginInfo

  return fetch(`${process.env.REACT_APP_URL}graphql`, {
    method: 'POST',
    body: JSON.stringify(requestBody),
    headers: {
      'Content-Type': 'application/json',
      Authorization: 'Bearer ' + token,
    },
  }).then(async res => {
    if (res.status !== 200 && res.status !== 201) {
      const resBody = await res.json()
      const errorMessage = resBody?.errors?.[0]?.message || 'Failed fetching'
      if (errorMessage === 'Unauthenticated!') {
        localStorage.removeItem('loginInfo')
        window.location = '/auth'
      } else {
        throw new Error(errorMessage)
      }
    }

    return res.json()
  })
}
```

## Async JS Crash Course - Callbacks, Promises, Async Await
https://www.youtube.com/watch?v=PoRJizFvM7s