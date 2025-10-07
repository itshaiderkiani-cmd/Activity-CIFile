# Simple Node.js Application

This is a simple Node.js application that demonstrates how to create a basic function and test it using Jest.

## Project Structure

```
simple-nodejs-app
├── src
│   └── sum.js          # Contains the sum function
├── tests
│   └── sum.test.js     # Contains tests for the sum function
├── .github
│   └── workflows
│       └── ci.yml      # CI configuration for GitHub Actions
├── package.json         # Project metadata and dependencies
└── README.md            # Project documentation
```

## Getting Started

To get started with this project, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd simple-nodejs-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the application:**
   You can run the application by executing the relevant script (if any).

4. **Run tests:**
   To run the tests, use the following command:
   ```bash
   npm test
   ```

## CI/CD

This project includes a Continuous Integration pipeline configured with GitHub Actions. The tests will automatically run whenever code is pushed to the repository. You can find the CI configuration in the `.github/workflows/ci.yml` file. 

## License

This project is licensed under the MIT License.