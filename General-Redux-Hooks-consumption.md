Redux data is stored in a store. To access the store, we use the useSelect() and useDispatch() hooks to execute actions within the store.
On the other hand, calls to the restAPI or consumption of external services use RTK Query, which offers other different hooks but which contain the same key functionality, the store.
# React Redux Store Hooks
## useSelector()
Allows you to extract data from the Redux store state, using a selector function

[Official documentation](https://react-redux.js.org/api/hooks#useselector)

In this example we have a state with a `counter` field that stores a number. To access the value, we use the `useSelector()` hook with the corresponding function, accessing the state and displaying the attribute.
```
import { useSelector } from 'react-redux'

export const CounterComponent = () => {
  const counter = useSelector((state) => state.counter)
  return <div>{counter}</div>
}
```

## useDispatch()
This hook returns a reference to the dispatch function from the Redux store.

[Official documentation](https://react-redux.js.org/api/hooks#usedispatch)

In this example we have a state with a `counter` field that stores a number. To access the value, we use the `useSelector()` hook with the corresponding function, accessing the state and displaying the attribute.

```
import { useSelector } from 'react-redux'

export const CounterComponent = () => {
  const dispatch = useDispatch()
  const counter = useSelector((state) => state.counter)
  return (<>
    <div>{counter}</div>
  </>)
}
```