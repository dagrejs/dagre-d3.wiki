Dagre-d3 is a [D3](http://d3js.org)-based renderer for [dagre](https://github.com/cpettitt/dagre).

# Table of Contents

* [Demos](#demos)
* [Installing](#installing)
    * [NPM Install](#npm-install)
    * [Bower Install](#bower-install)
    * [Browser Scripts](#browser-scripts)
    * [Source Build](#source-build)
* [Bug Tracking](/cpettitt/dagre/issues)
* [[Contributing]]
* [License](#license)

## Demos

Try our [interactive demo](http://cpettitt.github.com/project/dagre-d3/latest/demo/interactive-demo.html)!

Or some of our other examples:

* [Sentence Tokenization](http://cpettitt.github.com/project/dagre-d3/latest/demo/sentence-tokenization.html)
* [TCP State Diagram](http://cpettitt.github.com/project/dagre-d3/latest/demo/tcp-state-diagram.html)
* [ETL Visualization](http://cpettitt.github.io/project/dagre-d3/latest/demo/etl-status.html)
* [Style Attributes](http://cpettitt.github.io/project/dagre-d3/latest/demo/style-attrs.html)
* [Built-in Shapes](http://cpettitt.github.io/project/dagre-d3/latest/demo/shapes)
* [Built-in Arrows](http://cpettitt.github.io/project/dagre-d3/latest/demo/arrows.html)
* [User-defined Shapes and Arrows](http://cpettitt.github.io/project/dagre-d3/latest/demo/user-defined.html)
* [Tooltip on Hover](http://cpettitt.github.io/project/dagre-d3/latest/demo/hover.html)
* [Graph Story Board](http://cpettitt.github.io/project/dagre-d3/latest/demo/graph-story-board.html)
* [Clusters](http://cpettitt.github.io/project/dagre-d3/latest/demo/clusters.html) _experimental_

These demos and more can be found in the `demo` folder of the project. Simply
open them in your browser - there is no need to start a web server.

## Installing 

### NPM Install

Before installing this library you need to install the [npm package manager](http://npmjs.org/).

To get dagre-d3 from npm, use:

    $ npm install dagre-d3

### Bower Install

You can install dagre-d3 with bower using the following command:

    $ bower install dagre-d3

then, include the dependencies in the correct order in your HTML file: 

    <script src="bower_components/lodash/dist/lodash.js"></script>
    <script src="bower_components/graphlib/dist/graphlib.core.js"></script>
    <script src="bower_components/dagre/dist/dagre.core.js"></script>
    <script src="bower_components/dagre-d3/dist/dagre-d3.core.js"></script>

### Browser Scripts

You can get the latest browser-ready scripts:

* [dagre-d3.js](http://cpettitt.github.io/project/dagre-d3/latest/dagre-d3.js)
* [dagre-d3.min.js](http://cpettitt.github.io/project/dagre-d3/latest/dagre-d3.min.js)

You can also get the scripts for a particular version. For example, to get v0.3.0:

* [dagre-d3.js](http://cpettitt.github.io/project/dagre-d3/v0.3.0/dagre-d3.js)
* [dagre-d3.min.js](http://cpettitt.github.io/project/dagre-d3/v0.3.0/dagre-d3.min.js)


Look at the [releases page](https://github.com/cpettitt/dagre-d3/releases) to find a list of versions.

### Source Build

Before building this library you need to install the [npm package manager](http://npmjs.org/).

Check out this project and run this command from the root of the project:

    $ make dist

This will generate `dagre-d3.js` and `dagre-d3.min.js` in the `dist` directory
of the project.

## License

Dagre is licensed under the terms of the MIT License. See [LICENSE](/cpettitt/dagre/blob/master/LICENSE) for details.