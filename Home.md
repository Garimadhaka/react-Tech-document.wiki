Welcome to the react-Tech-document wiki!

# REACT: WHAT, WHY ?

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

Props: props (short for properties) are a Component's configuration. A Component cannot change its props, but it is responsible for putting together the props of its child Components.