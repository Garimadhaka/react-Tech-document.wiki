Welcome to the react-Tech-document wiki!

 ## REACT: WHAT, WHY ?

React is a JavaScript library for building user interfaces. It is maintained by Facebook, Instagram and a community of individual developers and corporations.
It's used for handling view layer for web and mobile apps. ReactJS allows us to create reusable UI components.
React uses virtual DOM which is JavaScript object. This will improve apps performance since JavaScript virtual DOM is faster than the regular DOM.
React can be used with other frameworks.

## Features of react:
JSX, Unidirectional data flow: Implements only one way data flow, Components approach,Parts of components should be encapsulated in div while returning from render function, To wrap java script component in jsx use {},If else cannot be used inside jsx, ternary opartor is used, React recommends to use inline styling,Write comments in{/* your comment here...*/}, this.props used in render method to render dynamic data, Compatible with JQuery, use camelcase for events onClick instead of onclick.

## Virtual DOM in React

Like the actual DOM, the Virtual DOM is a node tree that lists elements and their attributes and content as objects and properties. React’s render() method creates a node tree from React components and updates this tree in response to mutations in the data model, caused by actions.

Each time the underlying data changes in a React app, a new Virtual DOM representation of the user interface is created.

Whenever anything may have changed, it runs diff algorithm(to find out the difference between fake and actual DOM) and rather than building the actual DOM from scratch, it updates the actual DOM with the result of diff.

# States and Props of Components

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

### Should Components have state?

state is optional. Since state increases complexity and reduces predictability, a Component without state is preferable. Even though you clearly can't do without state in an interactive app, you should avoid having too many Stateful Components.

Component types

Stateless Component — Only props, no state. There's not much going on besides the render() function and all their logic revolves around the props they receive. This makes them very easy to follow.

Stateful Component — Both props and state. We also call these state managers. They are in charge of client-server communication (XHR, web sockets, etc.), processing data and responding to user events. These sort of logistics should be encapsulated in a moderate number of Stateful Components, while all visualization and formatting logic should move downstream into as many Stateless Components as possible.