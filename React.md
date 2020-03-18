Explains the concept of context in React
<br />
https://reactjs.org/docs/context.html#contextconsumer

General React Hooks reference
<br />
https://reactjs.org/docs/hooks-reference.html#usecontext

React Context
<br />
https://www.youtube.com/watch?v=lhMKvyLRWo0

useMemo vs useCallback
<br />
https://kentcdodds.com/blog/usememo-and-usecallback
<br />
<br />
Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
<br />
Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is just one other valid place to call Hooks — your own custom Hooks. We’ll learn about them in a moment.)
<br />
State update is async and happens when necessary.'

## for Material-UI select API
use event.target.name instead of event.target.id, because id would be undefined. 

## uncontrolled and controlled error
https://github.com/reactstrap/reactstrap/issues/570