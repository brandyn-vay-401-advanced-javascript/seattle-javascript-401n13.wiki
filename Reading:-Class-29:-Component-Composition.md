1. The concepts to know in React.js.
  * **The Component Lifecycle**
    * The component lifecycle is exactly what it sounds like: it details the life of a component. Like us, components are born, do some things during their time here on earth, and then they die 
    * But unlike us, the life stages of a component are a little different. Here’s what it looks like:
      ![Component Lifecycle](https://cdn-media-1.freecodecamp.org/images/1*U13Mlxz_ktcajaeJCyYkwg.png)
    * Each colored horizontal rectangle represents a lifecycle method (except for “React updates DOM and refs”). The columns represent different stages in the components life.
    * A component can only be in one stage at a time. It starts with mounting and moves onto updating. It stays updating perpetually until it gets removed from the virtual DOM. Then it goes into the unmounting phase and gets removed from the DOM.
    * The lifecycle methods allow us to run code at specific points in the component’s life or in response to changes in the component’s life.

---

  * **Mounting**
    * Since class-based components are classes, hence the name, the first method that runs is the `constructor` method. Typically, the `constructor` is where you would initialize component state.
    * Next, the component runs the `getDerivedStateFromProps`. I’m going to skip this method since it has limited use.
    * Now we come to the `render` method which returns your JSX. Now React “mounts” onto the DOM.
    * Lastly, the `componentDidMount` method runs. Here is where you would do any asynchronous calls to databases or directly manipulate the DOM if you need. Just like that, our component is born.

---

  * **Updating**
    * This phase is triggered every time state or props change. Like in mounting, `getDerivedStateFromProps` is called (but no `constructor` this time!).
    * Next `shouldComponentUpdate` runs. Here you can compare old props/state with the new set of props/state. You can determine if your component should re-render or not by returning true or false. This can make your web app more efficient by cutting down on extra re-renders. If `shouldComponentUpdate` returns false, this update cycle ends.
    * If not, React re-renders and `getSnapshotBeforeUpdate` runs afterwards. This method has limited use as well. React then runs `componentDidUpdate`. Like `componentDidMount` you can use it to make any async calls or manipulate the DOM.

---

  * **Unmounting**
    * The unmounting phase is that last stage of the component lifecycle. When you remove a component from the DOM, React runs `componentWillUnmount` right before it gets removed. You should use this method to clean up any open connections such as WebSockets or intervals.

---

  * **Other Lifecycle Methods**
    * Before we move onto the next topic, let’s briefly talk about `forceUpdate` and `getDerivedStateFromError`.
    * `forceUpdate` is a method that directly causes a re-render. While there may be a few use cases for it, it should typically be avoided.
    * `getDerivedStateFromError` on the other hand is a lifecycle method that isn’t directly part of the component lifecycle. In the event of an error in a component, `getDerivedStateFromError` runs and you can update state to reflect that an error occurred. Use this method copiously.
    * The following CodePen snippet shows the steps in the mounting phase:
      ![Mounting Phase](https://cdn-media-1.freecodecamp.org/images/1*f6eAmkAEw-wFCNkkICOVXA.png)
    * Understanding React’s component lifecycle and methods will allow you to maintain proper data flow and handle events in your application.

---

