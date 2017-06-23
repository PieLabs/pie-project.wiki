# PIE Framework: ‘Open Source PIEs’ Architecture

This document discusses architecture recommendations for the suite of Open Source PIEs that would be made available within for use with the PIE Framework. The PIE framework itself has a very limited API and specification for creating PIEs and does not require that any individual one follow this architecture. This architecture is more about consistency of implementation and code re-use among a suite of PIE question types and tools that will be made available for general use.

## Goals and Considerations

### Consistent User Experience
The PIE framework itself does not mandate requirements for UX design, however the Open Source PIEs Suite may contain more than 15 or 20 question types and tools, including the authoring user interface to configure them.  As such there is a significant amount of UI that will be presented to authors and students and we would like quality and consistency of this experience across interactions to be high. 

We also would also like to encourage contributions to this catalog of PIEs from the broader development community. To maintain the desired consistency and quality in contributions, we should have clear and simple guidelines for developers to follow.

### Performance and Compatibility 

A benefit of PIE is that it allows individual interactions and tools to be developed independently and packaged as separate NPM packages. This componentization is key to making PIE a framework that provides general interoperability and simplicity of development. In practice however, the flexibility of individual software components to define their own dependency tree could result in unnecessary download sizes if loading several different PIEs in one item. As such the PIE Open Source collection should set some standard recommended approaches so the minimum amount of different libraries are required and that re-use of code is optimized. Developers of third-party Open Source PIEs, or proprietary PIEs would not be forced to follow these recommendations and conventions, but would be free to use the same libs we use in the Open Source PIEs collection.

### Future-friendly
As w3c and browsers gradually push more functionality toward native-browser support, the PIE Open Source Collection architecture should be compatible with this. The general trajectory is towards greater support for true componentization and encapsulation. Web Components standards have brought us closer toward this goal, but It is still not quite a reality.  In the long term, we can anticipate a full implementation and availability of Web Components, browser-based ES6 module loading, and HTTP2. The PIE framework will adapt to these changes without requiring developers to re-write their code, PIE Open Source Collection Interactions and Tools should be developed in a way that is compatible with this. 

## Architecture & Structural Recommendations

#### Develop using ES6 Javascript

Browsers are already starting to implement support for loading ES6(ES2015) modules.  As discussed, in the long term this capability along with HTTP2 support may mean that less (or even no) pre-packaging is required by the PIE CLI. We will need to monitor how this evolves, but should use ES6 so that this path may be available in the future.

#### Consistent Code Structure, Releases and Dependencies

For the Open Source PIEs, we should have a consistent code management and release strategy and an optimization of code re-use.

##### Structure Code in Monorepo Managed by lerna.js

The Open Source PIEs are closely related, and we want to maintain consistent code and dependency re-use patterns across all of them. The monorepo code repository strategy is compatible with this use case, and Lerna.js provides some support for managing code organized in this way.

To quote the [Lerna JS website](https://lernajs.io/):

> Splitting up large codebases into separate independently versioned packages is extremely useful for code sharing. However, making changes across many repositories is messy and difficult to track, and testing across repositories gets complicated really fast.

> To solve these (and many other) problems, some projects will organize their codebases into multi-package repositories. Projects like Babel, React, Angular, Ember, Meteor, Jest, and many others develop all of their packages within a single repository.

##### Releases with Semantic Release

Semver versioning of PIEs is very useful for consumers of this functionality, as they can for-example automatically opt-in to any patch fixes.

Maintaining a consistent and predictable approach to versioning of the Open Source PIEs will help ensure users can rely on the releases.

Semantic Release is a library that simplifies and automates the rules around how release versions are created. It creates and pushes patch, feature, and major npm releases based on automated analysis of commitizen (angular convention) style commit messages. It is designed to help support more strict adherence to Semver versioning patterns. It can also be integrated with Lerna for monorepo repositories.

Links: 
[GitHub - semantic-release/semantic-release: fully automated package publishing](https://github.com/semantic-release/semantic-release)
[Lerna Semantic Release](https://github.com/atlassian/lerna-semantic-release)

##### Minimize and Standardize Common Dependencies

In each case where we decide to use an external dependency for the Open Source PIEs, we would:

* Validate that it is useful enough to be worth any extra bundled asset size
* If used in multiple Open Source Pies, standardize version used across those PIEs 
* Make sure that it is used optimally, e.g. correct import statements to support tree-shaking

##### Maintain Shared Libs (in the main Monorepo)

Code re-use should be encouraged my making re-usable packages as part of the Open Source PIEs repository package collection.

This will support consistency of design and implementation and  make consistent external contributions easier.


#### Use React Framework

While at it’s core PIE user interface is loaded as aa Custom Element in the browser and the code to build out it’s features could be done in vanilla js. In practice it would be useful to use a well-known component-oriented framework to aid with utility and developer productivity.  Good choices in for this would be one of the several component-oriented libraries (libs that don’t inherently include much beyond the component-level code support):

* React
* Vue.js
* Inferno
* Riot
* Preact
* React-Lite

For our purposes there’s not a whole lot between these choices (apart from library size) 

React seems like a good general choice for the Open Source PIEs:

* Very well-known, with much documentation and training available
* Very good developer tooling and utility libraries 
* Performant  - Considerable development effort is being invested in optimization for react 16 - with potentially significant library size reduction as well.
* It wins the ‘popularity contest’. This is not a great reason to choose a framework, but this is why there is so much domain knowledge and support available, and if we chose a less popular option we would need to make a good technical case for why that choice is better.

Note that ReactJS (currently at approx 40k minified and gzipped) is larger in size than the other component-oriented frameworks mentioned, for example Riot is 9k, Vue is 23k. 

The trade-off is that this we get a mature framework with lots of domain knowledge, code reuse opportunities and tooling, but 40k (or whatever size will be for React 16 - apparently it is smaller) will be bundled with encapsulated, packaged items. (Browser caching strategies would mean that this is unlikely to be the case for every load of a PIE item for a student.)

> note: step to ensure safe loading of react as a widget on pages: [Running two copies of React on a page can give errors because both use ID ‘.0’ · Issue #1939 · facebook/react · GitHub](https://github.com/facebook/react/issues/1939) 

##### Alternative - Vanilla ES6 Javascript

If we wish to optimize highly for library size,  we could opt to eschew frameworks like React and use plain ES6 Javascript and Custom Elements. 

This would provide a highly-optimized experience in terms of library size, at the expense of more development effort to implement the core set of PIEs and their libraries.

Not all PIEs will benefit higher-level framework support, so there may be cases where we opt to use vanilla JS where we don't get much gain from using the framework.


#### UI Style Guide: Material Design 

Material Design is Google’s comprehensive style guide for UI development. It has many utilities and libraries that have been developed which assist in building UIs with this framework.

As PIE is an Open Source project, an investment of the size the Google have made in such a thorough style guide could represent an unnecessary re-invention of the wheel. That said, for student-facing components we may desire to extend/modify certain aspects of the material design behavior to optimize them for assessment use. Any such modifications could be made available in a reusable form by us for any PIE developer to use when developing PIEs.

A large number of the UI components would be present in authoring UIs, adopting Material Design as the standard would make the experience consistent for users working with PIE authoring components from multiple sources.

There are several options for using Material UI in framework contexts, a determination still needs to be made on the best path. Development efficiency and optimization for end user should be the criteria to judge these on:

[Official Google Material Design UI components for the web (MDC Web)](https://github.com/material-components/material-components-web)
[React Bindings for MDC Web](https://github.com/kripod/material-components-react)
[React Toolbox (2.x) CSS-Modules based implementation for react](https://github.com/react-toolbox/react-toolbox)
[Material UI (next release) Roadmap. A JSS based react implementation](https://github.com/callemall/material-ui/blob/master/ROADMAP.md)





