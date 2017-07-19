Welcome to the react-Tech-document wiki!

# REACT: WHAT, WHY ?

React is a JavaScript library for building user interfaces. It is maintained by Facebook, Instagram and a community of individual developers and corporations.
It's used for handling view layer for web and mobile apps. ReactJS allows us to create reusable UI components.
React uses virtual DOM which is JavaScript object. This will improve apps performance since JavaScript virtual DOM is faster than the regular DOM.
React can be used with other frameworks.

## Features of react:
1> JSX
2> Unidirectional data flow: Implements only one way data flow
3> Components approach.
4> Parts of components should be encapsulated in div
5> To wrap java script component in jsx use {}.
6> If else cannot be used inside jsx, ternary opartor is used.
7> React recommends to use inline styling.
8> Write comments in{/* your comment here...*/}
9> this.props used in render method to render dynamic data
10> Compatible with JQuery

## Virtual DOM in React

Like the actual DOM, the Virtual DOM is a node tree that lists elements and their attributes and content as objects and properties. React’s render() method creates a node tree from React components and updates this tree in response to mutations in the data model, caused by actions.

Each time the underlying data changes in a React app, a new Virtual DOM representation of the user interface is created.

Whenever anything may have changed, it runs diff algorithm(to find out the difference between fake and actual DOM) and rather than building the actual DOM from scratch, it updates the actual DOM with the result of diff.


STATE − The state should be avoided as much as possible. It is good practice to centralize the state and pass it down the component tree as props. Whenever you have group of components that needs the same data, you should set container element around them that will hold the state. Flux pattern is a nice way of handling the state in React apps.