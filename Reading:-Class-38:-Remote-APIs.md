Reading: Class 38: Remote APIs
#### Async Actions
* **Actions**
	* When you call an asynchronous API, there are two crucial moments in time.
		* The. Moment you start the call
		* The moment when you receive an answer (or a timeout).
	* Each of these two moments usually require a change in the application state.
	* For any API request you'll want to dispatch at least three different kinds of actions:
		* **An action informing the reducers that the request began.**
			* The reducers may handle this action by toggling an `isFetching` flag in the state. This way the UI knows it's time to show a spinner.
		* **An action informing the reducers that the request finished successfully.**
			* The reducers may handle this action by merging the new data into the state they manage and resetting `isFetching`. The UI would hide the spinner, and display the fetched data.
		* **An action informing the reducers that the request failed.**
			* The reducers may handle this action by resetting `isFetching`. Additionally, some reducers may want to store the error message so the UI can display it.
	* You can use a dedicated status field in your actions:
```javascript
{ type: 'FETCH_POSTS' }
{ type: 'FETCH_POSTS', status: 'error', error: 'Oops' }
{ type: 'FETCH_POSTS', status: 'success', response: { ... } }
```
* Or you can define separate types for them:
```javascript
{ type: 'FETCH_POSTS_REQUEST' }
{ type: 'FETCH_POSTS_FAILURE', error: 'Oops' }
{ type: 'FETCH_POSTS_SUCCESS', response: { ... } }
```

---

#### Asynchronous Redux Actions Using Redux Thunk
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object.
* That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
* When receiving the dispatch method from the state, the function returned by an asynchronous action creator with Redux Thunk also receives the store’s `getState` method.

---

#### React Suspense
* It aims to help with handling async operations respectively in regard to CPU power and data fetching.
	* Suspense allows you to defer rendering part of your application tree until some condition is met (for example, data from an endpoint or a resource is loaded).
* **Why React Suspense?**
	* The key module that makes Suspense work is the `createFetcher` function.
	* Suspense helps with async rendering by deferring rendering part of your application tree until some data or resource has been fetched.
