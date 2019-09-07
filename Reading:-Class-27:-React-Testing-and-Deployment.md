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

4. 