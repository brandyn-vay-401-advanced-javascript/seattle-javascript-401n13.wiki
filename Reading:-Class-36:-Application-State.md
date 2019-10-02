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