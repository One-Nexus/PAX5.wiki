[![Inline docs](http://inch-ci.org/github/One-Nexus/Polymorph.svg?branch=master)](http://inch-ci.org/github/One-Nexus/Polymorph)
[![Build Status](https://travis-ci.com/One-Nexus/Polymorph.svg?branch=master)](https://travis-ci.com/One-Nexus/Polymorph)
[![codecov](https://codecov.io/gh/One-Nexus/Polymorph/branch/master/graph/badge.svg)](https://codecov.io/gh/One-Nexus/Polymorph)

> PAX5 is a UI grid-system for JSX applications, styled with Polymorph

<img height="56px" src="http://www.onenexus.io/pax5/images/pax5-logo.png" />

* [Overview](#overview)
* [Installation & Setup](#installation--setup)
* [\<PAX5\>](#pax5)
* [API](#api)

## Overview

###### Features

* Uses Flex
* Styled with Polymorph (all-in-one module with JSS styles)
* Fully responsive
* Fully customizable
* Built using [Synergy](#TODO)

> [Learn how to integrate with React](#TODO)

```jsx
import PAX5 from 'pax5';

const App = () => (
    <PAX5.row>
        <PAX5.column>My first column</PAX5.column>
        <PAX5.column>My second column</PAX5.column>
        <PAX5.column>my third column</PAX5.column>
    </PAX5.row>
);

export default App;
```

## Installation & Setup

## PAX5

## API

* [<PAX5.row>](#TODO)
* [<PAX5.column>](#TODO)
* [Configuration](#configuration)

### <PAX5.row>

```jsx
<PAX5.row { name, config, no-gutter }>
```

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Default</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>name</code></td>
            <td><code>String</code></td>
            <td><code>PAX5</code></td>
            <td>The namespace to use for the rendered DOM element</td>
        </tr>
        <tr>
            <td><code>no-gutter</code></td>
            <td><code>Boolean</code></td>
            <td><code>false</code></td>
            <td>Enable to render columns with no separating gutter/margin</td>
        </tr>
        <tr>
            <td><code><a href="#configuration">[config]</a></code></td>
            <td><code>Object</code></td>
            <td><code><a href="#configuration">{...}</a></code></td>
            <td>Custom configuration to use when rendering the Row</td>
        </tr>
    </tbody>
</table>

### <PAX5.column>

```jsx
<PAX5.column { name, width, push, pull, breakpoint-[x], config }>
```

> If the `width` property is not set then columns will be equal width

<table class="table">
    <thead>
        <tr>
            <th>Param</th>
            <th>Type</th>
            <th>Default</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>name</code></td>
            <td><code>String</code></td>
            <td><code>column</code></td>
            <td>The namespace to use for the rendered DOM element</td>
        </tr>
        <tr>
            <td><code><a href="#width">[width]</a></code></td>
            <td><code>(String|Object)</code></td>
            <td><code>undefined</code></td>
            <td>The width of the column</td>
        </tr>
        <tr>
            <td><code><a href="#pushpull-columns">[push]</a></code></td>
            <td><code>Number</code></td>
            <td><code>undefined</code></td>
            <td>Push column by X amount of column spans</td>
        </tr>
        <tr>
            <td><code><a href="#pushpull-columns">[pull]</a></code></td>
            <td><code>Number</code></td>
            <td><code>undefined</code></td>
            <td>Pull column by X amount of column spans</td>
        </tr>
        <tr>
            <td><code><a href="#breakpoint-x">[breakpoint-[x]]</a></code></td>
            <td><code>Array</code></td>
            <td><code>undefined</code></td>
            <td>Width to use at specified breakpoint</td>
        </tr>
        <tr>
            <td><code><a href="#configuration">[config]</a></code></td>
            <td><code>Object</code></td>
            <td><code><a href="#configuration">{...}</a></code></td>
            <td>Custom configuration to use when rendering the Row</td>
        </tr>
    </tbody>
</table>

#### `width`

##### Basic Usage

```jsx
<PAX5.row>
    <PAX5.column width='4'>My first column</PAX5.column>
    <PAX5.column width='6'>My first column</PAX5.column>
    <PAX5.column width='2'>My first column</PAX5.column>
</PAX5.row>
```

###### Alternatively

```jsx
<PAX5.row>
    <PAX5.column width={4}>My first column</PAX5.column>
    <PAX5.column width={6}>My first column</PAX5.column>
    <PAX5.column width={2}>My first column</PAX5.column>
</PAX5.row>
```

##### Responsive Breakpoints

```jsx
<PAX5.row>
    <PAX5.column width={{
        'breakpoint-1': [1,2], 
        'breakpoint-2': [1,3], 
        'breakpoint-3': [1,4]
    }}>Column</PAX5.column>

    <PAX5.column width={{
        'breakpoint-1': [1,2], 
        'breakpoint-2': [1,3], 
        'breakpoint-3': [1,4]
    }}>Column</PAX5.column>

    <PAX5.column width={{
        'breakpoint-1': [1,2], 
        'breakpoint-2': [1,3], 
        'breakpoint-3': [1,4]
    }}>Column</PAX5.column>

    <PAX5.column width={{
        'breakpoint-1': [1,2], 
        'breakpoint-2': [1,3], 
        'breakpoint-3': [1,4]
    }}>Column</PAX5.column>
</PAX5.row>
```

###### Alternatively

```jsx
<PAX5.row>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
</PAX5.row>
```
#### Push/Pull Columns

```jsx
<PAX5.row>
    <PAX5.column width={6} push={6}>Column 1</PAX5.column>
    <PAX5.column width={6} pull={6}>Column 2</PAX5.column>
</PAX5.row>
```

```jsx
<PAX5.row>
    <PAX5.column width={2}>Column 1</PAX5.column>
    <PAX5.column width={4}>Column 2</PAX5.column>
    <PAX5.column width={3} pull={3}>Column 3</PAX5.column>
</PAX5.row>
```

#### `breakpoint-[x]`

> Render columns at different widths depending on the window width

```jsx
<PAX5.row>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
    <PAX5.column breakpoint-1={[1,2]} breakpoint-2={[1,3]} breakpoint-3={[1,4]}>Column 1</PAX5.column>
</PAX5.row>
```

### Configuration

```js
{
    'columns': 12,
    'gutter': '3%',
    'default-stack': '720px',
    'breakpoints' : {
        'breakpoint-0': '0px',
        'breakpoint-1': '460px',
        'breakpoint-2': '720px',
        'breakpoint-3': '940px',
        'breakpoint-4': '1200px'
    }
}
```