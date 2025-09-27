# Contributing to Ecommerce App

Thank you for your interest in contributing to the Ecommerce App! This document provides guidelines and information for contributors.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How to Contribute

### Reporting Bugs

Before creating bug reports, please check the existing issues as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

- Use a clear and descriptive title
- Describe the exact steps to reproduce the problem
- Provide specific examples to demonstrate the steps
- Describe the behavior you observed after following the steps
- Explain which behavior you expected to see instead and why
- Include screenshots and animated GIFs if possible

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

- Use a clear and descriptive title
- Provide a step-by-step description of the suggested enhancement
- Provide specific examples to demonstrate the steps
- Describe the current behavior and explain which behavior you expected to see instead
- Explain why this enhancement would be useful

### Pull Requests

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Development Setup

### Prerequisites

- Node.js (version 18 or higher)
- npm or yarn
- Ionic CLI
- Android Studio (for Android development)
- Xcode (for iOS development)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/ecommerce-app.git
   cd ecommerce-app
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Install Ionic CLI globally
   ```bash
   npm install -g @ionic/cli
   ```

4. Add platforms
   ```bash
   ionic capacitor add android
   ionic capacitor add ios
   ```

### Running the App

1. **Browser**
   ```bash
   ionic serve
   ```

2. **Android**
   ```bash
   ionic capacitor run android
   ```

3. **iOS**
   ```bash
   ionic capacitor run ios
   ```

## Coding Standards

### TypeScript

- Use TypeScript for all new code
- Follow Angular style guide
- Use meaningful variable and function names
- Add proper type annotations
- Use interfaces for data models

### Ionic Components

- Use Ionic components when possible
- Follow Ionic design guidelines
- Ensure responsive design
- Test on multiple screen sizes

### Code Style

- Use 2 spaces for indentation
- Use single quotes for strings
- Add semicolons at the end of statements
- Use meaningful commit messages
- Add comments for complex logic

## Testing

### Running Tests

```bash
npm run test
```

### Writing Tests

- Write unit tests for services
- Write integration tests for components
- Test both success and error scenarios
- Aim for high test coverage

## Documentation

### Code Documentation

- Add JSDoc comments for functions and classes
- Document complex algorithms
- Keep README.md updated
- Update API documentation when needed

### Commit Messages

Use clear and descriptive commit messages:

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally

## Release Process

1. Update version numbers
2. Update CHANGELOG.md
3. Create a release tag
4. Build and test the application
5. Deploy to app stores

## Questions?

If you have any questions about contributing, please:

- Open an issue
- Contact the maintainers
- Join our community discussions

Thank you for contributing to Ecommerce App!
