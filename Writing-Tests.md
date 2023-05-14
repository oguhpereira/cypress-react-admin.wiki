## Using Lib

This section provides examples of how to write tests using Cypress React Admin's custom commands. The examples below assume that you have two example test files in your project.

### `invoices.spec.js`

```javascript
/// <reference types="cypress" />
/// <reference types="../../" />

describe('Invoices', () => {
    beforeEach(() => {
        window.localStorage.setItem('username', 'demo')
        cy.visit(`${Cypress.env('baseUrl')}invoices`)
    })

    it('Should be possible to expand the listing items', () => {
        cy.expandAllDatagrid()
    })

    it('Should be possible to expand the third and first listing items', () => {
        cy.expandDatagridRow(1)
        cy.expandDatagridRow(3)
    })

    it('Should be possible to select a column passing the source', () => {
        cy.getColumnBySource('customer_id', 'head').contains('Address')
        cy.getColumnBySource('id', 'body').eq(0).should('be.visible')
    })

    it('Should be possible to get filter by source', () => {
        cy.getFilterBySource('date_lte').click()
    })
})

### `users.spec.js`

```javascript
/// <reference types="cypress" />
/// <reference types="../../" />

describe('Users', () => {
    beforeEach(() => {
        window.localStorage.setItem('username', 'admin')
        cy.visit(`${Cypress.env('baseUrl')}users`)
    })

    it('Should be possible to select a column passing the source', () => {
        cy.getColumnBySource('name', 'head').contains('Name')
        cy.getColumnBySource('email', 'body').eq(0).should('be.visible')
    })

    it('Should be possible to get filter by source', () => {
        cy.getFilterBySource('role_eq').click()
    })
})
```

Please note that the above tests are just examples and you should adapt them to match your specific test scenarios. You can use the provided custom commands to interact with the React Admin application and perform assertions.

To run the tests, use the Cypress test runner and execute the desired test file.

For more information on writing tests with Cypress, refer to the [Cypress documentation](https://docs.cypress.io/guides/overview/why-cypress.html).
