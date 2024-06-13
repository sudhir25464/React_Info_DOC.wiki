**In React, a component is a building block of a React application. It is a self-contained module that can manage its own state and render UI elements based on that state. Components can be reused throughout an application****

### There are two main types of components in React:

**1.Functional Components: These are just functions that return JSX (JavaScript XML) code.**

`function Greeting(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`


**2.Class Components: These are ES6 classes that extend React.Component and have a render method.**

`class Greeting extends React.Component {`
  `render() {`
    `return <h1>Hello, {this.props.name}</h1>;`
  `}`
`}`

## Key Features of Components:

### Props:

**Props are inputs to a component. They are passed from parent to child components and are read-onl**

`function Welcome(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`

`// Usage`
`<Welcome name="Sara" />`


### State:

**State is a way to store and manage data within a component. It allows components to create dynamic and interactive UIs.**

`import React, { useState } from 'react';`

`function Counter() {`
  `const [count, setCount] = useState(0);`

  `return (`
    `<div>`
      `<p>You clicked {count} times</p>`
      `<button onClick={() => setCount(count + 1)}>Click me</button>`
    `</div>`
  `);`
`}`

**Lifecycle Methods (Class Components):**

**Methods that get called at different stages of a component's lifecycle, such as componentDidMount, componentDidUpdate, and componentWillUnmount.**