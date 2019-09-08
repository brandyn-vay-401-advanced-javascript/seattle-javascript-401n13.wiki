1. Props and State
  * React components can, and often do, have **state**.
    * State can be anything, but think of things like whether a user is logged in or not and displaying the correct username based on which account is active.
  * React components with state render UI based on that state. When the state of components changes, so does the component UI.

---

  * #### Workings of `setState()`
    * `setState()` is the only legitimate way to update state after the initial state setup.
      * ![UML set State example](https://res.cloudinary.com/css-tricks/image/upload/c_scale,w_645,f_auto,q_auto/v1523920575/image_preview-1_hfr3p1.jpg)
    * This is basically kicking off a process that React calls **reconciliation**.
      * The **reconciliation** process is the way React updates the DOM, by making changes to the component based on the change in state.
      * When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state).
      * This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree. 
      * React knows which changes to implement and will only update the parts of the DOM where necessary. This is why React is fast.
    * That sounds like a lot, but to sum up the flow: 
      * We have a search component that displays a search term
      * That search term is currently empty
      * That search term is currently empty
      * That term is captured and stored by `setState` as a value
      * Reconciliation takes place and React notices the change in value
      * React instructs the search component to update the value and the search term is merged in
    * The reconciliation process does not necessarily change the entire tree, except in a situation where the root of the tree is changed.
    * The rule of thumb is to never mutate state directly. Always use `setState()` to change state.

---

  * #### Access Previous State Using Updater
    * When building React applications, there are times when you'll want to calculate state based the component’s previous state. You cannot always trust `this.state` to hold the correct state immediately after calling `setState()`, as it is always equal to the state rendered on the screen.
    * `setState()` should be treated asynchronously — in other words, do not always expect that the state has changed after calling `setState()`.
  * #### Wrapping Up
    * When working with `setState()`, these are the major things you should know:
      * Update to a component state should be done using `setState()`
      * You can pass an object or a function to `setState()`
      * Pass a function when you can to update state multiple times
      * Do not depend on this.state immediately after calling `setState()` and make use of the updater function instead.
