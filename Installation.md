# Cypress React Admin - Installation

This page provides instructions on how to install Cypress React Admin in your project.

## Prerequisites

Before installing Cypress React Admin, make sure you have the following prerequisites:

- [Cypress](https://www.cypress.io/) is installed in your project.

## Installation Steps

To install Cypress React Admin, follow these steps:

1. Open your project's terminal or command prompt.

2. Run the following command to install Cypress React Admin as a dev dependency:

```bash
npm install cypress-react-admin --save-dev
```

3. After the installation is complete, Cypress React Admin will be added to your project's `package.json` file.

## Configuration Steps

To configure custom commands in Cypress React Admin, follow these steps:

1. Open your project's `cypress/support/commands.js` file.

2. Import the necessary commands from Cypress React Admin. For example:

```javascript
import 'cypress-react-admin/dist/support';
```

3. Optionally, you can also import any additional custom commands specific to your project.

4. Save the `commands.js` file.

That's it! After configuring the custom commands, you can start using them in your Cypress tests to enhance your interactions and testing capabilities with your React Admin application.

## Next Steps

After completing the installation and configuration steps, you are ready to start writing tests using Cypress React Admin. Refer to the [Writing Tests](https://github.com/oguhpereira/cypress-react-admin/wiki/Writing-Tests) page for more information on how to write tests with Cypress React Admin.


## License

Cypress React Admin is licensed under the [MIT License](https://github.com/oguhpereira/cypress-react-admin/blob/main/LICENSE).