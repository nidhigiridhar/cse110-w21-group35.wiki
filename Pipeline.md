## [Diagram](https://miro.com/app/board/o9J_lVXXRg0=/)
## [video](https://user-images.githubusercontent.com/60708439/107452128-87a5eb00-6afd-11eb-9b00-9190727595e1.mp4)
## Linting and code style enforcement

### ESLint

Install the extension [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) in VSCode to check for suspicious code.

## Code quality via tool

### Code Climate (Sydney)

1. Integrate Codacy with the GitHub account and organization
2. Open a pull request on a development (non-master) branch
3. Codacy will automatically run and comment found issues on the pull request

Code Climate only works with GitHub organizations, so we cannot use this tool to comment on pull requests. We already contacted Code Climate customer service who told us they cannot offer Code Climate on private repositories. However, we can use Code Cimate locally since it is open source. Download the CLI [here](https://github.com/codeclimate/codeclimate).

### [Codacy](https://www.codacy.com/) (Sydney)

1. Integrate Codacy with the GitHub account and repository
2. Open a pull request on a development (non-master) branch
3. Codacy will automatically run and comment found issues on the pull request

We tried Codacy on a public repository and liked its functionality. However, Codacy is not available on private repositories. We are awaiting news if we can receive a student privileges to use Codacy on a private repository.

We also created a GitHub Action workflow for Codacy Coverage Report, but the action does not currently work since we cannot use Codacy on a public repository.

## Code quality via human review

### Pull requests (Sydney)

1. Push onto development branch
2. Open a pull request with the appropriate description
3. Add at least one reviewer to the pull request
4. Attach the appropriate issue to the pull request
5. Merge with the master branch when conflicts (if any) have been resolved and the code has been reviewed

We will most likely use this manual method of code quality control on pull requests unless we are able student privileges through 3rd party resources.

## Unit tests via automation

### [Jest](https://medium.com/@trevorjperez1/add-jest-to-your-ci-cd-pipeline-with-github-actions-b369c0079173) (Jasmine)
`npm init -y`
`npm install --save-dev jest` 
to install Jest

1. Create file.js and file.test.js
2. Go to package.json file and add

    `"scripts": {`
        `"test": "jest"`
    `}`

3. Run `npm run test`

I tried it with the test files given in the linked webpage and create a Github Action workflow with it and it worked well. Needed to install Jest which comes with a lot of node_modules.
[Why Jest is the most popular unit testing framework](https://www.testim.io/blog/best-unit-testing-framework-for-javascript/)

### [Tape](https://github.com/dwyl/learn-tape) (Jasmine)
`npm install tape --save-dev` to install

1. Create test directory
    `mkdir test`

2. Go into test directory and create file.test.js file

3. Go to package.json file and add

    `"scripts": {`
        `"test": "tape"`
    `}`

4. Run test
    `node test/file.test.js`

Needed to install Tape which comes with a lot of node_modules. Can run tests in terminal or browser. Need to install browserify to use in browser.
[Tape for frontend testing](https://github.com/dwyl/learn-tape/blob/master/front-end-with-tape.md)

### [Ava](https://github.com/avajs/ava) (Jasmine)
`npm init ava` to install

1. Create test.js in root directory
2. Go to package.json file and add

    `"scripts": {`
        `"test": "ava"`
    `}`

Needed to install Ava which comes with a lot of node_modules.

### [Cypress](https://docs.cypress.io/guides/component-testing/introduction.html#What-is-Cypress-Component-Testing) (Ian)
* Use: unit testing with user functionality ie .click() and .type() functions
* current support: Vue and React
* strong points: good for end to end testing, built in user functions
 
### [Mocha](https://dev.to/wakeupmh/debugging-mocha-tests-in-vscode-468a) (Ian)
* Use: unit testing 
* Current support: VScode, node.js, npm and browser 
* strong points: seamless VScode integration, feature rich, simple 



### [Chai](https://www.chaijs.com/) (Ian)
* Use: unit testing 
* Current support: node.js and npm
* strong points:  ... works side by side with mocha

## Documentation generation via automation

### JSDocs (Ian)
* Use: general commenting style guidelines and API to format comments into HTML 
* Current support: most IDES
* Strong points: forces clean commenting and populates HTML files for easy to read summary.  
* [wiki](https://en.wikipedia.org/wiki/JSDoc) for general info
* [jsdoc.app](https://jsdoc.app/about-getting-started.html) more detailed reference  



### [guidesmiths](https://medium.com/guidesmiths-dev/how-to-configure-visual-studio-code-for-test-debugging-39d0d7f24d79)
* notes on using mocha cypress jest and Node.js in VScode

### [codeburst](https://codeburst.io/javascript-unit-testing-using-mocha-and-chai-1d97d9f18e71) 
* instructions for install and general use for mocha and chai 


