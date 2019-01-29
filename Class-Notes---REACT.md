# Testing: https://my07nwxvmy.codesandbox.io/
* enzyme: dependencies - enzyme and "enzyme-adapter-react-16"

.gitignore - node_module, .env, build
npm install node-sass

shallow mounting: enzyme renders just the one component
- cheerio is like a jquery clone

snapshot testing - compares a before state and an after state

## Deploying AWS
npm run build
cd build
- takes all of react and css and crates files in a folder
- creates a static website for us
- can deploy to AWS

steps: 
* go to aws -> s3
- bucket -aka files
* create bucket
* name=lenas-thing-app
* region = oregon
* accept defaults expect: block public access to bottom of page
* create bucket
* click into the bucket - lenas-thing-app
* upload into bucket
* drag files - everything from build folder
* access control => public access = everyone
* properties
* static website hosting
* use this to building a website
* click on link
* actions: make public

* github - settings - developer settings - personal access tokens -> read access to repo

* services
* cloud formation
* create a new stack
* upload template -> upload it
