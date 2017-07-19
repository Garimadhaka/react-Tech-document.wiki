Welcome to the react-Tech-document wiki!

 ## REACT: WHAT, WHY ?

React is a JavaScript library for building user interfaces. It is maintained by Facebook, Instagram and a community of individual developers and corporations.
It's used for handling view layer for web and mobile apps. ReactJS allows us to create reusable UI components.
React uses virtual DOM which is JavaScript object. This will improve apps performance since JavaScript virtual DOM is faster than the regular DOM.
React can be used with other frameworks.

## Features of react:
1) JSX: JSX is a preprocessor step that adds XML syntax to JavaScript. We can definitely use React without JSX but JSX makes React a lot more elegant. 
2) Unidirectional data flow: Implements only one way data flow.
3) Components approach,Parts of components should be encapsulated in div while returning from render function.
4) To wrap java script component in jsx use {}.
5) If else cannot be used inside jsx, ternary opartor is used.
6) React recommends to use inline styling.
7) Write comments in{/* your comment here...*/} or {//comment..}
8) this.props used in render method to render dynamic data. 
9) Compatible with JQuery.
10) use camelcase for events ex "onClick" instead of "onclick".
11) React recommends using inline styles. When you want to set inline styles, you need to use camelCase syntax. React will also automatically append px after the number value on specific elements.
12) Naming Convention
HTML tags are always using lowercase tag names, while React components starts with Uppercase.
You should use className and htmlFor as XML attribute names instead of class and for.
This is explained on React official page −
Since JSX is JavaScript, identifiers such as class and for are discouraged as XML attribute names. Instead, React DOM components expect DOM property names like className and htmlFor, respectively.

## Benefits of JSX
1) JSX is faster because it performs optimization while compiling code to JavaScript.
2) It is also type-safe and most of the errors can be caught during compilation.
3) JSX makes it easier and faster to write templates if you are familiar with HTML.
4) JSX Prevents Injection Attacks : By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that's not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks.


## Virtual DOM in React

Like the actual DOM, the Virtual DOM is a node tree that lists elements and their attributes and content as objects and properties. React’s render() method creates a node tree from React components and updates this tree in response to mutations in the data model, caused by actions.

Each time the underlying data changes in a React app, a new Virtual DOM representation of the user interface is created.

Whenever anything may have changed, it runs diff algorithm(to find out the difference between fake and actual DOM) and rather than building the actual DOM from scratch, it updates the actual DOM with the result of diff.

## States and Props of Components

Both props and state are plain JS objects
Both props and state changes trigger a render update
Both props and state are deterministic. If your Component generates different outputs for the same combination of props and state then you're doing something wrong.

If a Component needs to alter one of its attributes at some point in time, that attribute should be part of its state, otherwise it should just be a prop for that Component, because props are immutable.

States: The heart of every React component is its “state”, an object that determines how that component renders & behaves. In other words, “state” is what allows you to create components that are dynamic and interactive. The state starts with a default value when a Component mounts and then suffers from mutations in time (mostly generated from user events).
The **getInitialState** method enables to set the initial state value, that is accessible inside the component via this.state.
State changes will trigger a number of methods to hook into:
1) shouldComponentUpdate
2) componentWillUpdate
3) render
4) componentDidUpdate

Props: props (short for properties) are a Component's configuration. A Component cannot change its props, but it is responsible for putting together the props of its child Components. **getDefaultProps** can be used to define any default props which can be accessed via this.props.
Prop changes will trigger a number of methods to hook into:
1) componentWillReceiveProps
2) shouldComponentUpdate
3) componentWillUpdate
4) render
5) componentDidUpdate

Props and state are related. The state of one component will often become the props of a child component. Props are passed to the child within the render method of the parent as:
<MyChild name={this.state.childsName} />

The parent's state value of childsName becomes the child's this.props.name. From the child's perspective, the name prop is immutable. If it needs to be changed, the parent should just change its internal state:
this.setState({ childsName: 'New name' }); and React will propagate it to the child.

 ### what if the child needs to change its name prop?

This is usually done through child events and parent callbacks. The child might expose an event called, for example, onNameChanged. The parent would then subscribe to the event by passing a callback handler.
 
\<MyChild name={this.state.childsName} onNameChanged={this.handleName} />

The child would pass its requested new name as an argument to the event callback by calling, e.g., this.props.onNameChanged('New name'), and the parent would use the name in the event handler to update its state.

handleName: function(newName) {
   this.setState({ childsName: newName });
}

## Life cycle of Components

1) **componentWillMount** is executed before rendering, on both server and client side.
2) **componentDidMount** is executed after first render only on the client side. This is where AJAX requests and DOM or state updates should occur. This method is also used for integration with other JavaScript frameworks and any functions with delayed execution like setTimeout or setInterval. We are using it to update the state so we can trigger the other lifecycle methods.
3) **componentWillReceiveProps** is invoked as soon as the props are updated before another render is called. We triggered it from setNewNumber when we updated the state.
4) **shouldComponentUpdate** should return true or false value. This will determine if component will be updated or not. This is set to true by default. If you are sure that component doesn't need to render after state or props are updated, you can return false value.
5) **componentWillUpdate** is called just before rendering.
6) **componentDidUpdate** is called just after rendering.
7) **componentWillUnmount** is called after the component is unmounted from the dom.

### Should Components have state?

state is optional. Since state increases complexity and reduces predictability, a Component without state is preferable. Even though you clearly can't do without state in an interactive app, you should avoid having too many Stateful Components.

Component types

Stateless Component — Only props, no state. There's not much going on besides the render() function and all their logic revolves around the props they receive. This makes them very easy to follow.

Stateful Component — Both props and state. We also call these state managers. They are in charge of client-server communication (XHR, web sockets, etc.), processing data and responding to user events. These sort of logistics should be encapsulated in a moderate number of Stateful Components, while all visualization and formatting logic should move downstream into as many Stateless Components as possible.

## React best practices, methods and techniques which will help to stay consistency during development.

STATE − The state should be avoided as much as possible. It is good practice to centralize the state and pass it down the component tree as props. Whenever you have group of components that needs the same data, you should set container element around them that will hold the state.

PROP TYPES − The propTypes should always be defined. This will help you track all props in your app and it will also be useful to any developers working on the same project.

RENDER − Most of the app's logic should be moved inside render method. You should try to minimize logic in component lifecycle methods and move that logic in render method. The less state and props you are using, the cleaner your code will be. You should always make your state as simple as possible. If you need to calculate something from state or props you can do it inside render method.

COMPOSITION − React team suggests to use single responsibility principle. This means that one component should only be responsible for one functionality. If some of your components have with more than one functionality, you should refactor and create new component for every functionality.