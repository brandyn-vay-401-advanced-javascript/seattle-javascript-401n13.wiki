1. ## React
  * How to say hello world in react:
    * ```
      ReactDOM.render(
        <h1>Hello, world!</h1>,
        document.getElementById('root')
      );
      ```

---

  * ### Introducing JSX
    * JSX is an syntax extension to JavaScript
    * JSX produces React elements.

---

  * ### Why JSX
    * React embraces the fact that rendering logic is inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display.
    * React `separates concerns` with loosely coupled units called “components” that contain both.

---

  * ### Embedding Expressions in JSX
    * Example: 
      * ```
        const name = 'Josh Perez';
        const element = <h1>Hello, {name}</h1>;

        ReactDOM.render(
          element,
          document.getElementById('root')
        );
        ```
    * You can put any valid JavaScript expression inside the curly braces in JSX. For example, 2 + 2, user.firstName, or formatName(user) are all valid JavaScript expressions.
    * In the example below, we embed the result of calling a JavaScript function, formatName(user), into an h1 element.
      * ```
        function formatName(user) {
          return user.firstName + ' ' + user.lastName;
        }

        const user = {
          firstName: 'Harper',
          lastName: 'Perez'
        };

        const element = (
          <h1>
            Hello, {formatName(user)}!
          </h1>
        );

        ReactDOM.render(
          element,
          document.getElementById('root')
        );
        ```
      * e split JSX over multiple lines for readability. While it isn’t required, when doing this, we also recommend wrapping it in parentheses to avoid the pitfalls of automatic semicolon insertion.

---

    * ### JSX is an Expression Too
      * After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.
        * This means that you can use JSX inside of if statements and for loops, assign it to variables, accept it as arguments, and return it from functions:
          * ```
            function getGreeting(user) {
              if (user) {
                return <h1>Hello, {formatName(user)}!</h1>;
              }
              return <h1>Hello, Stranger.</h1>;
            }

            ```

---

    * ### Specifying Attributes with JSX
      * You may use quotes to specify string literals as attributes:
        * `const element = <div tabIndex="0"></div>;`
      * You may also use curly braces to embed a JavaScript expression in an attribute:
        * `const element = <img src={user.avatarUrl}></img>;`
      * Don’t put quotes around curly braces when embedding a JavaScript expression in an attribute. You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.

---

    * ### Specifying Children with JSX
      * a tag is empty, you may close it immediately with />, like XML:
        * `const element = <img src={user.avatarUrl} />;`
      * JSX tags may contain children:
        * ```
          const element = (
            <div>
              <h1>Hello!</h1>
              <h2>Good to see you here.</h2>
            </div>
          );
          ```

---

    * ### JSX Prevents Injection Attacks
      * It is safe to embed user input in JSX:
        * ```
          const title = response.potentiallyMaliciousInput;
          // This is safe:
          const element = <h1>{title}</h1>;
          ```
      * React DOM `escapes` any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that’s not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (`cross-site-scripting`) attacks.

---

    * ### JSX Represents Objects
      * Babel compiles JSX down to React.createElement() calls.
        * These two examples are identical:
          * ```
            const element = (
              <h1 className="greeting">
                Hello, world!
              </h1>
            );
            ```
          * ```
            const element = React.createElement(
              'h1',
              {className: 'greeting'},
              'Hello, world!'
            );
            ```
      * `React.createElement()` performs a few checks to help you write bug-free code but essentially it creates an object like this:
        * ```
          // Note: this structure is simplified
          const element = {
            type: 'h1',
            props: {
              className: 'greeting',
              children: 'Hello, world!'
            }
          };
          ```
      * These objects are called “React elements”. You can think of them as descriptions of what you want to see on the screen. React reads these objects and uses them to construct the DOM and keep it up to date.

---

2. ## Rendering Elements
  * Elements are the smallest building blocks of React apps.
  * An element describes what you want to see on the screen:
    * `const element = <h1>Hello, world</h1>;`
  * Unlike browser DOM elements, React elements are plain objects, and are cheap to create.
  
---

  * ### Rendering an Element into the DOM
    * Let’s say there is a <div> somewhere in your HTML file:
      * `<div id="root"></div>`
    * We call this a “root” DOM node because everything inside it will be managed by React DOM.
    * Applications built with just React usually have a single root DOM node. If you are integrating React into an existing app, you may have as many isolated root DOM nodes as you like.
    * To render a React element into a root DOM node, pass both to `ReactDOM.render()`:
      * ```
        const element = <h1>Hello, world</h1>;
        ReactDOM.render(element, document.getElementById('root'));
        ```
    * It will display “Hello, world” on the page.
    
---

  * ### Updating the Rendered Element
    * React elements are `immutable`. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time.
    * With our knowledge so far, the only way to update the UI is to create a new element, and pass it to `ReactDOM.render()`.
    * Consider this ticking clock example:
      * ```
        function tick() {
          const element = (
            <div>
              <h1>Hello, world!</h1>
              <h2>It is {new Date().toLocaleTimeString()}.</h2>
            </div>
          );
          ReactDOM.render(element, document.getElementById('root'));
        }

        setInterval(tick, 1000);
        ```
    * It calls `ReactDOM.render()` every second from a `setInterval()` callback.

---

  * ### React Only Updates What’s Necessary
    * React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.
    * You can verify by inspecting the `last example` with the browser tools:
      * ![Hello World Clock Example](https://reactjs.org/granular-dom-updates-c158617ed7cc0eac8f58330e49e48224.gif)
    * Even though we create an element describing the whole UI tree on every tick, only the text node whose contents has changed gets updated by React DOM.