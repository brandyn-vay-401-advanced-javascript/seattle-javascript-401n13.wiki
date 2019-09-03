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
    

