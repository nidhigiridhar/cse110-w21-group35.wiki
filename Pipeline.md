## Linting and code style enforcement

### ESLint

Install the extension [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) in VSCode to check for suspicious code.

## Code quality via tool

### Codeclimate (Sydney)

### Codacy (Sydney)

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







