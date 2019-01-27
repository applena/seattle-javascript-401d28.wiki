# Shallow Rendering API
https://airbnb.io/enzyme/docs/api/shallow.html

* useful for constrain yourself to testing a component as a unit

```shallow(node[, options]) => ShallowWrapper```

* arguments
1) node: the node to render
2) options: optional
- options.context: context to be passed into the component
- options.disableLisfecycleMethods: boolean: if true, domponentDidMount is not called on the component and componentDidUpdate is not on the setProps and setContext. 

* returns: 
- ShallowWrapper: the wrapper instance around the rendered output

# Full Rendering API (mount(...))
https://airbnb.io/enzyme/docs/api/mount.html

* full DOM rendering
* useful when you have components that interact with DOM APIs or need to test components wrapped in higher order components

* requires a full DOM API be available at the global scope
- must be run in a browser like env

* full rendering actually mounts the component in teh DOM which means that tests can affect each other
- use .unmount() to cleanup

``` mount(node[, options]) => ReactWrapper```

## arguments
1) node (ReactElement): The node to render
2) options (Object [optional]):
3) options.context: (Object [optional]): Context to be passed into the component
4) options.attachTo: (DOMElement [optional]): DOM Element to attach the component to.
5) options.childContextTypes: (Object [optional]): Merged contextTypes for all children of the wrapper.

## returns
* reactWrapper: the wrapper instance around the rendered output

# Static rendering API
https://airbnb.io/enzyme/docs/api/render.html

* enzyme's render function is used to render react components to static HTML and analyze the resulting HTML structure

* render returns a wrapper

* uses a third party: Cheerio

#Snapshot Testing
https://jestjs.io/docs/en/snapshot-testing

* useful for when you want to ensure your UL does not change unexpectedly

* renders an app - takes a snapshot - compares it to a referenc snapshot file stored alongside the test
- test will fail if they don't match

# React Continuous deployments with AWS code pipeline
https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e

## setting up your react app
1) install it
```
$ npm install -g create-react-app
$ create-react-app my-shiny-app
```

* npm start on local host

2) create a get repo for the code
```
$ git init
$ git add .
$ git commit -m "Initial commit"
$ git remote add origin git@github.com:qswitcher/my-shiny-app.git
$ git push -u origin master
```

# How to continuously deploy a static website in style using GitHub and AWS
https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c


