## React:
 is a JavaScript library for building user interfaces. React is used to build single-page applications. React allows us to create reusable UI components

JSX looks like markup, but it’s actually Javascript. If you had to code it out, you wouldn’t

import React from 'react'
import ReactDOM from 'react-dom'
class Hello extends React.Component {
  render () {
    return <div className='message-box'>
      Hello {this.props.name}
    </div>
  }
}