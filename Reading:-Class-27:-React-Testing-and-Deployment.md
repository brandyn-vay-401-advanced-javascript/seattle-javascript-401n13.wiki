1. ## Shallow Rendering API
  * Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.
  * As of Enzyme v3, the `shallow` API does call React lifecycle methods such as `componentDidMount` and `componentDidUpdate`.

    * ```
      import { shallow } from 'enzyme';
      import sinon from 'sinon';
      import Foo from './Foo';

      describe('<MyComponent />', () => {
        it('renders three <Foo /> components', () => {
          const wrapper = shallow(<MyComponent />);
          expect(wrapper.find(Foo)).to.have.lengthOf(3);
        });

        it('renders an `.icon-star`', () => {
          const wrapper = shallow(<MyComponent />);
          expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
        });

        it('renders children when passed in', () => {
          const wrapper = shallow((
            <MyComponent>
              <div className="unique" />
            </MyComponent>
          ));
          expect(wrapper.contains(<div className="unique" />)).to.equal(true);
        });

        it('simulates click events', () => {
          const onButtonClick = sinon.spy();
          const wrapper = shallow(<Foo onButtonClick={onButtonClick} />);
          wrapper.find('button').simulate('click');
          expect(onButtonClick).to.have.property('callCount', 1);
        });
      });
  * #### `Shallow(node[, options]) => ShallowWrapper`
    * **Arguments**
      * `node` (`ReactElement`): The node to render
      * `options` (`Object` [optional]):
        * `options.context`: (`Object` [optional]): Context to be passed into the component
        * `options.disableLifecycleMethods`: (`Boolean` [optional]): If set to 
true, `componentDidMount` is not called on the component, and `componentDidUpdate` is not called after `setProps` and `setContext`. Default to `false`.
        * `options.wrappingComponent`: (`ComponentType` [optional]): A component that will render as a parent of the `node`. It can be used to provide context to the `node`, among other things. See the `getWrappingComponent()` docs for an example. **Note**: `wrappingComponent` must render its children.
        * `options.wrappingComponentProps`: (`Object` [optional]): Initial props to pass to the `wrappingComponent` if it is specified.
        * `options.suspenseFallback`: (`Boolean` [optional]): If set to true, when rendering `Suspense` enzyme will replace all the lazy components in children with `fallback` element prop. Otherwise it won't handle fallback of lazy component. Default to `true`. Note: not supported in React < 16.6.
    * **Returns**
      * `ShallowWrapper`: The wrapper instance around the rendered output.

---

2. ## Static Rendering API
  * Use enzyme's `render` function to generate HTML from your React tree, and analyze the resulting HTML structure.
  * `Render` returns a wrapper very similar to the other renderers in enzyme, `mount` and `shallow`; however, `render` uses a third party HTML parsing and traversal library **Cheerio**.
    * Cheerio handles parsing and traversing HTML extremely well, and duplicating this functionality ourselves would be a disservice.
  * **Example Usage**
    * ```
      import React from 'react';
      import { render } from 'enzyme';
      import PropTypes from 'prop-types';

      describe('<Foo />', () => {
        it('renders three `.foo-bar`s', () => {
          const wrapper = render(<Foo />);
          expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
        });

        it('rendered the title', () => {
          const wrapper = render(<Foo title="unique" />);
          expect(wrapper.text()).to.contain('unique');
        });

        it('renders a div', () => {
          const wrapper = render(<div className="myClass" />);
          expect(wrapper.html()).to.contain('div');
        });

        it('can pass in context', () => {
          function SimpleComponent(props, context) {
            const { name } = context;
            return <div>{name}</div>;
          }
          SimpleComponent.contextTypes = {
            name: PropTypes.string,
          };

          const context = { name: 'foo' };
          const wrapper = render(<SimpleComponent />, { context });
          expect(wrapper.text()).to.equal('foo');
        });
      });
      ```

---

3. ## Full Rendering API (mount(...))
  * Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs
  * Full DOM rendering requires that a full DOM API be available at the global scope. 
    * It must be run in an environment that at least “looks like” a browser environment. If you do not want to run your tests inside of a browser, the recommended approach to using mount is to depend on a library called jsdom which is essentially a headless browser implemented completely in JS.
  * **NOTE**: Unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use .unmount() or something similar as cleanup.
    * ```
      import { mount } from 'enzyme';
      import sinon from 'sinon';
      import Foo from './Foo';

      describe('<Foo />', () => {
        it('calls componentDidMount', () => {
          sinon.spy(Foo.prototype, 'componentDidMount');
          const wrapper = mount(<Foo />);
          expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
        });

        it('allows us to set props', () => {
          const wrapper = mount(<Foo bar="baz" />);
          expect(wrapper.props().bar).to.equal('baz');
          wrapper.setProps({ bar: 'foo' });
          expect(wrapper.props().bar).to.equal('foo');
        });

        it('simulates click events', () => {
          const onButtonClick = sinon.spy();
          const wrapper = mount((
            <Foo onButtonClick={onButtonClick} />
          ));
          wrapper.find('button').simulate('click');
          expect(onButtonClick).to.have.property('callCount', 1);
        });
      });
      ```
  * **mount(node[, options]) => ReactWrapper**
    * **Arguments**
      * `node` (`ReactElement`): The node to render
      * `options` (`Object` [optional]):
      * `options.context`: (`Object` [optional]): Context to be passed into the component
      * `options.attachTo`: (`DOMElement` [optional]): DOM Element to attach the component to.
      * `options.childContextTypes`: (`Object` [optional]): Merged contextTypes for all children of the wrapper.
      * `options.wrappingComponent`: (`ComponentType` [optional]): A component that will render as a parent of the `node`. It can be used to provide context to the `node`, among other things. See the `getWrappingComponent()`` docs for an example. **Note**: `wrappingComponent` must render its children.
      * `options.wrappingComponentProps`: (`Object` [optional]): Initial props to pass to the `wrappingComponent` if it is specified.
    * **Returns**
      * `ReactWrapper`: The wrapper instance around the rendered output.

---

4. ## Snapshot Testing
  * Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.
  * A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match: either the change is unexpected, or the reference snapshot needs to be updated to the new version of the UI component.
  * **Snapshot Testing with Jest**
    * Instead of rendering the graphical UI, which would require building the entire app, you can use a test renderer to quickly generate a serializable value for your React tree.
      * ```
        import React from 'react';
        import Link from '../Link.react';
        import renderer from 'react-test-renderer';

        it('renders correctly', () => {
          const tree = renderer
            .create(<Link page="http://www.facebook.com">Facebook</Link>)
            .toJSON();
          expect(tree).toMatchSnapshot();
        });
        ```
    * The first time this test is run, Jest creates a snapshot file that looks like this:
      * ```
        exports[`renders correctly 1`] = `
        <a
          className="normal"
          href="http://www.facebook.com"
          onMouseEnter={[Function]}
          onMouseLeave={[Function]}
        >
          Facebook
        </a>
        `;
        ```
    * The snapshot artifact should be committed alongside code changes, and reviewed as part of your code review process. Jest uses pretty-format to make snapshots human-readable during code review.
    * **Updating Snapshots**
      * When a snapshot test fails after a bug has been introduced. When that happens, go ahead and fix the issue and make sure your snapshot tests are passing again.
      * One such situation can arise if we intentionally change the address the Link component in our example is pointing to.
        * ```
          // Updated test case with a Link to a different address
          it('renders correctly', () => {
            const tree = renderer
              .create(<Link page="http://www.instagram.com">Instagram</Link>)
              .toJSON();
            expect(tree).toMatchSnapshot();
          });
          ```
      * In that case, Jest will print this output:
        * ![Jest Test Output](https://jestjs.io/img/content/failedSnapshotTest.png)
      * Since we just updated our component to point to a different address, it's reasonable to expect changes in the snapshot for this component. Our snapshot test case is failing because the snapshot for our updated component no longer matches the snapshot artifact for this test case.
      * To resolve this, we will need to update our snapshot artifacts. You can run Jest with a flag that will tell it to re-generate snapshots:
        * `jest --updateSnapshot`
      * Go ahead and accept the changes by running the above command. You may also use the equivalent single-character -u flag to re-generate snapshots if you prefer. This will re-generate snapshot artifacts for all failing snapshot tests.
        * If we had any additional failing snapshot tests due to an unintentional bug, we would need to fix the bug before re-generating snapshots to avoid recording snapshots of the buggy behavior.
      * If you'd like to limit which snapshot test cases get re-generated, you can pass an additional `--testNamePattern` flag to re-record snapshots only for those tests that match the pattern.

---

5. ## Best Practices
  * Snapshots are a fantastic tool for identifying unexpected interface changes within your application – whether that interface is an API response, UI, logs, or error messages. As with any testing strategy, there are some best-practices you should be aware of, and guidelines you should follow, in order to use them effectively.

  * ### Treat snapshots as code

    * Commit snapshots and review them as part of your regular code review process. This means treating snapshots as you would any other type of test or code in your project.
    * Ensure that your snapshots are readable by keeping them focused, short, and by using tools that enforce these stylistic conventions.
    * As mentioned previously, Jest uses `pretty-format` to make snapshots human-readable, but you may find it useful to introduce additional tools, like `eslint-plugin-jest` with its `no-large-snapshots` option, or `snapshot-diff` with its component snapshot comparison feature, to promote committing short, focused assertions.
    * The goal is to make it easy to review snapshots in pull requests, and fight against the habit of simply regenerating snapshots when test suites fail instead of examining the root causes of their failure.

  * ### Tests should be deterministic

    * Your tests should be deterministic. Running the same tests multiple times on a component that has not changed should produce the same results every time. You're responsible for making sure your generated snapshots do not include platform specific or other non-deterministic data.
    * For example, if you have a Clock component that uses Date.now(), the snapshot generated from this component will be different every time the test case is run. In this case we can mock the Date.now() method to return a consistent value every time the test is run:
      * `Date.now = jest.fn(() => 1482363367071);`
    * Now, every time the snapshot test case runs, `Date.now()` will return `1482363367071` consistently. This will result in the same snapshot being generated for this component regardless of when the test is run.

  * ### Use descriptive snapshot names
    * Always strive to use descriptive test and/or snapshot names for snapshots. The best names describe the expected snapshot content. This makes it easier for reviewers to verify the snapshots during review, and for anyone to know whether or not an outdated snapshot is the correct behavior before updating.
    * For example, compare:

      * ```
        exports[`<UserName /> should handle some test case`] = `null`;

        exports[`<UserName /> should handle some other test case`] = `
        <div>
          Alan Turing
        </div>
        `;
        ```

    * To:

      * ```
        exports[`<UserName /> should render null`] = `null`;

        exports[`<UserName /> should render Alan Turing`] = `
        <div>
          Alan Turing
        </div>
        `;
        ```

    * Since the later describes exactly what's expected in the output, it's easy to see when it's wrong:

      * ```
        exports[`<UserName /> should render null`] = `
        <div>
          Alan Turing
        </div>
        `;

        exports[`<UserName /> should render Alan Turing`] = `null`;
        ```