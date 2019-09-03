1. ## React
  * How to say hello world in react:
    * ```
      ReactDOM.render(
        <h1>Hello, world!</h1>,
        document.getElementById('root')
      );
      ```
  * ### Introducing JSX
    * JSX is an syntax extension to JavaScript
    * JSX produces React elements.
  * ### Why JSX
    * React embraces the fact that rendering logic is inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display.
    * React `separates concerns` with loosely coupled units called “components” that contain both.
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