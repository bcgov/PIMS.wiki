### What is Cypress?
[Cypress](https://www.cypress.io/) is a testing framework that we are using for End to End testing.

### Writing Tests
Read up on [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices) before creating a test.  
One of the key points here, is that we want to clean up tests before the tests happen.  
For an example, look at `frontend/cypress/e2e/DisposalProjects/createDraft.cy.ts`

Read our [Commenting Standards](https://github.com/bcgov/PIMS/wiki/Commenting-Standards#cypress) for Cypress Tests.

**Selecting Elements:**  
Every test you write will include selectors for elements. To save yourself a lot of headaches, you should write selectors that are resilient to changes.

``` diff
+ Use data-* attributes to provide context to your selectors and isolate them from CSS or JS changes.
```

<table>
<tr> <td> Selector </td> <td> Recommended </td> <td> Notes </td> </tr>
<tr> <td>

`cy.get('button').click()`

</td> <td> 🚩 Never </td> <td> Worst - too generic, no context. </td> </tr>
<tr> <td> 

`cy.get('.btn.btn-large').click()` 

</td> <td> 🚩 Never </td> <td> Bad. Coupled to styling. Highly subject to change. </td> </tr>
<tr> <td> 

`cy.get('#main').click()` 

</td> <td> ⚠️ Sparingly </td> <td> Better. But still coupled to styling or JS event listeners. </td> </tr>
<tr> <td> 

`cy.get('[name="submission"]').click()`

</td> <td> ⚠️ Sparingly </td> <td> Coupled to the name attribute which has HTML semantics. </td> </tr>
<tr> <td> 

`cy.contains('Submit').click()`

</td> <td> ✅ Depends </td> <td> Much better. But still coupled to text content that may change. </td> </tr>
<tr> <td> 

`cy.get('[data-testid="submit"]').click()` 

</td> <td> ✅ Always </td> <td> Best. Isolated from all changes. </td> </tr>
</table>

### Running Tests
Run `npm run cypress:open` in frontend to open the cypress application window.  
Run `npm run cypress:e2e` in frontend to run the end to end tests in CLI.  

Select E2E Testing:

<img src="https://user-images.githubusercontent.com/16313579/203846600-c154c177-3680-44d6-8f42-bb0a70365557.PNG" width="750">

Select the browser to test on:

<img src="https://user-images.githubusercontent.com/16313579/203846650-7e10ae5a-2aaa-40cf-ab4f-181b02222fbd.PNG" width="750">

Select the test you want to run:

<img src="https://user-images.githubusercontent.com/16313579/203846697-f5c1474d-7c04-4f86-afb1-6d6436adf4d8.PNG" width="750">


