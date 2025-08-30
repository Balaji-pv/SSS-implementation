# Shamir's Secret Sharing

This project implements Shamir's Secret Sharing algorithm, which allows a secret to be divided into multiple shares, such that only a specific number of shares are needed to reconstruct the secret. This method is useful for secure sharing of sensitive information.

## Project Structure

- **src/shamir.ts**: Implements the Shamir's Secret Sharing algorithm, including functions to create shares, reconstruct the secret, and identify incorrect keys based on provided test cases.
- **src/testCases.json**: Contains JSON test cases for the algorithm, specifying the number of shares (n), the threshold (k), and base-value pairs for each test case.
- **src/utils/index.ts**: Exports utility functions for mathematical operations required by the algorithm, such as polynomial evaluation and modular arithmetic.
- **tsconfig.json**: TypeScript configuration file specifying compiler options and files to include in the compilation.
- **package.json**: npm configuration file listing dependencies and scripts for the project.

## Getting Started

To run the Shamir's Secret Sharing algorithm, follow these steps:

1. Clone the repository:
   ```
   git clone <repository-url>
   cd shamir-secret-sharing
   ```

2. Install the dependencies:
   ```
   npm install
   ```

3. Compile the TypeScript files:
   ```
   npm run build
   ```

4. Run the algorithm:
   ```
   npm start
   ```

## Test Cases

The project includes a set of predefined test cases located in `src/testCases.json`. These test cases can be used to verify the correctness of the implementation. Each test case specifies the number of shares, the threshold, and the expected results.

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue for any suggestions or improvements.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.