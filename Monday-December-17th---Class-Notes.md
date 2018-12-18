# Monday - December 17th:

## environments
node - runtime environment
* engine = V8
* code is run in an environment using V8 to make it happen

* vim: to exit = :q!
* in terminal: when you type 'which _____' it will show you where the file is that you specify
* when you type 'node' in terminal, it is accessing a node file
* node creates an environment for your your code to run, complies it, and spits it back out
* terminal shell is also an environment
  * if you type 'env' in terminal, you get all the environmental variables that exist in the shell
* node is an environment running inside our shell environment

##TDD
Test Driven Development
* write tests first ideally
  * write as little code as possible
* Quokka - shows you in line what is going to happen in VS Code
* Test for EDGE CASES
* TYPE CHECK:
  * use an if statement...etc... to check that something will work
  * arguments.length will check to see if you have the right number of arguments
  * put in default values for parameters
* npm init - prepares an environment
   * 'scripts': 'test': 'jest --verbose --coverage'
* npm i jest == put it in the environment that you are going to use it in
  * 'dependencies': 'jest': '23.6' == could also go in 'dev dependances
* cat package.json => will tell you what is in package.json
* in __test folder => addTest.js -- 12:05pm 
* in package.json
  scripts{'test-watch': 'jest --watchAll -- verbose --coverage"}
///////////////////////
_'addTest.js'_
'use strict';
const adder = require('../add.js'); _//this is the file that you are going to test and the file path to that file. We can access this because we exported it below_
describe('adder module', () => {

  it('requires numeric input', () => {
    let expected = null;
    let sum = adder.add('word', 3);
    expect(sum).toEqual(expected);
  });

  it('defaults input to zero', () => {
    let expected = 1;
    let sum = adder.add(1);
    expect(sum).toEqual(expected);
  }

  it('defaults input to zero when no numbers are sent', () => {
    let expected = 0;
    let sum = adder.add();
    expect(sum).toEqual(expected);
  }

  //HAPPY PATH - given perfect data, this is what I want
  it('can add 2 numbers', () => {
    let expected = 2;
    let sum = adder.add(1,1);
    expect(sum).toEqual(expected);
  });
});

//////////
_'add.js'_
'use strict'

module.exports = exports = {}; //module is the same as window on the backend. This exports this function

exports.add = (a=0, b=0) => {
  if(typeof a !== 'number' || typeof b !== 'number'){
    return null;
  }
  return a+b;
}

//////////////////////////////
Steps to deploy labs
1) go to class lab repo
2) fork the lab
3) clone it
4) git clone in a directory
5) go into that directory
6) npm i
7) run: node index.js
8) http http://localhost:3000
9) export PORT=3000
*** confirm that tests pass***
10) copy .travis.yml in express apps and paste into this lab
* in package.json: scripts: 'lint': 'eslint **/*.js'
11) npm run lint
12) A/C/P
13) go to travisci.com
14) in travisci - go to 'build status' and copy link to put in read me
15) go to heroku
16) in terminal: heroku create 00-lab-eivy
17) git push heroku master
18) go to heroku live page
19) copy url
20) put in Read Me
