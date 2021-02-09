## Linting and code style enforcement

### ESLint

Install the extension [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) in VSCode to check for suspicious code.

## Code quality via tool

### Codeclimate (Sydney)

### [Codacy](https://www.codacy.com/) (Sydney)

Codacy can be added to a public GitHub repositories and automatically identifies issues in code and on pull requests.

1. Push to a development (non-master) branch
2. Open a pull request
3. Codacy Static Code Analysis will automatically comment about any found issues on the pull request 

We tried Codacy on a public repository, and we liked its functionality. However, Codacy only works on public repositories, so we are awaiting a response on whether we can receive a student account as a work-around.

We also create a GitHub Action workflow with Codacy Coverage Reporter, but this does not currently work since we cannot currently integrate Codacy with our private repository.

## Code quality via human review

### Pull requests (Sydney)

## Unit tests via automation

### [Jest](https://medium.com/@trevorjperez1/add-jest-to-your-ci-cd-pipeline-with-github-actions-b369c0079173) (Jasmine)

1. Create file.js and file.test.js
2. Go to package.json file and add

    `"scripts": {`
        `"test": "jest"`
    `}`

3. Run `npm run test`

I tried it with the test files given in the linked webpage and create a Github Action workflow with it and it worked well.

### [Tape](https://github.com/dwyl/learn-tape) (Jasmine)

### Ava (Jasmine)

### Cypress (Ian)

### Mocha/Chai (Ian)

## Documentation generation via automation

### JSDocs (Ian)







