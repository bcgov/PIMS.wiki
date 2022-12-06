### What is Cypress?
[Cypress](https://www.cypress.io/) is a testing framework that we are using for End to End testing.

### Before Creating Tests
Please read up on [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices) before creating a test.  
One of the key points here, is that we want to clean up tests before the tests happen.  
For an example, look at `frontend/cypress/e2e/DisposalProjects/createDraft.cy.ts`

### Running Tests
Run `npm run cypress:open` in frontend to open the cypress application window.  

Select E2E Testing:

<img src="https://user-images.githubusercontent.com/16313579/203846600-c154c177-3680-44d6-8f42-bb0a70365557.PNG" width="750">

Select the browser to test on:

<img src="https://user-images.githubusercontent.com/16313579/203846650-7e10ae5a-2aaa-40cf-ab4f-181b02222fbd.PNG" width="750">

Select the test you want to run:

<img src="https://user-images.githubusercontent.com/16313579/203846697-f5c1474d-7c04-4f86-afb1-6d6436adf4d8.PNG" width="750">


