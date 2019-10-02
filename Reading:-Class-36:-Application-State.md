#### Redux

[Reference Book](https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/)

  * Redux helps you write applications that behave consistently.
  	* Redux takes away some of the hassles faced with state management in large applications.
  	*  It provides you with a great developer experience, and makes sure that the testability of your app isn’t sacrificed for any of those.
  	* You might also have a lot of data changing in your application over time.
  		* Redux helps solve these kinds of problems.

---

#### Why use Redux?
  * In larger apps with a lot of moving pieces, state management becomes a huge concern.
  	* Redux checks that box off quite well without performance concerns or trading off testability.
  
---

### Redux Continued
1. The Bank Vault is to the bank what the `Redux Store` is to Redux.
  * **The Redux Store can be likened to the Bank Vault. It holds the state of your application — and keeps it safe.**
  * This leads to the first Redux principle:
  	* Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux store.
  * With Redux, it is is advisable to store your application state in a single object managed by the Redux `store`. It’s like having `one vault` as opposed to littering money everywhere along the bank hall.

2. Go to the bank with an `action` in mind.
  * If you’re going to get any money from the bank, you’re going to have to go in with some intent or action to withdraw money.
  * If you want to update the state of your Redux application (like you do with setState in React), you need to let Redux know about that with an action.
  * In the same way you follow a due process to withdraw your own money from the bank, Redux also accounts for a due process to change/update the state of your application.
  * This leads to Redux principle #2.
  	* State is read-only:
  	* The only way to change the state is to emit an action, an object describing what happened.
  * When you walk to the bank, you go there with a clear action in mind. In this example, you want to withdraw some money.
  * If we chose to represent that process in a simple Redux application, your action to the bank may be represented by an object.
  * One that looks like this:

```javascript
{ 
  type: "WITHDRAW_MONEY",
  amount: "$10,000"
}
```
* This object is called an `action`! It always has a `type` field that describes the action you want to perform. In this case, it is `WITHDRAW_MONEY`.
* Whenever you need to change/update the state of your Redux application, you need to dispatch an action.

3. The Cashier is to the bank what the reducer is to Redux
  * Like you made your action known to the Cashier, you have to do the same in your Redux application. If you want to update the state of your application, you convey your `action` to the `reducer` — our own Cashier.
  * This process is mostly called dispatching an `action`.
  	* Dispatch in this example, and in the Redux world, it is used to mean sending off the action to the reducers.
  * The `reducer` knows what to do. In this example, it will take your action to `WITHDRAW_MONEY` and ensure that you get your money.
  	* In Redux terms, the money you spend is your `state`. So, your reducer knows what to do, and it always returns your `new state`.
  * To specify how the state tree is transformed by actions, you write pure reducers.
  * `To update the state of your application (like you do with setState in React,) your actions must always be sent off (dispatched) to the reducers to get your new state.`
 
---

#### Testing a React-Redux app
* **Reason to use Jest testing**
	* **Can be easily setup** and start testing. i.e spend minimum time to setup the framework for my project.
	* **Ability to run tests in parallel**. For a huge app with lot of tests, it will be quick if the tests could run in parallel.
	* **Snapshot testing**. Helps to reduce the number of tests you have to write as it just creates a snapshot and if anything changes in my component, you will get an error when the snapshot is generated the next time.
	* **Code coverage** is available right out of the box.
	* **In-built Manual mocking**

---

#### Testing redux reducers with Jest
* **Reducers**
	* A reducer is a pure function that takes the previous state and an action, and returns the next state.
		* Usually reducer consists of initial state and switch statement to handle every action.
	* Break down the store into different sub-stores and have separate reducers for each sub-store. 
	* Sometimes one switch/case may handle few actions, because the business logic is the same and outcome should be the same.
		* Some example GET_POST and UPDATE_POST should update the same store and produce same outcome.
	* It’s important to test reducers. That’s where business logic should happen and where new application state is formed based on external (API) or internal response.
* **Boilerplate**
	* As any unit test, it starts with boilerplate setup and writing empty tests just to outline what needs to be tested.
	* Test the initial state and then every switch/case in the reducer to see if action.payload will produce expected store.
* **Add tests and mock data**
	* Start filling in the tests one by one. Create mock files and store the API response at the time of testing. So It tests against “real” data. 
		* This strategy uncovered few accidental API changes where the response was changed without any warning.
* `Having unit tests for all reducers will prevent any issues related to global application state. It’s especially useful if there are a lot of different API calls and every call will modify a state. It’s easy to break entire application state with a small refactoring without realizing it.`