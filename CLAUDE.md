# CLAUDE.md - AI Assistant Development Guide

This document provides comprehensive guidance for AI assistants working on the RentStreak project.

## Project Overview

**Project Name:** RentStreak
**Project Type:** Cross-Platform Mobile Application
**Current Status:** Early Development / Initial Setup
**Primary Platforms:** iOS and Android

### Project Purpose
RentStreak is a mobile application designed to help users track rental-related activities and maintain consistency in their rental journey.

## Repository Structure

### Current State
This repository is in its initial setup phase with minimal files:

```
rentstreak/
├── .git/                 # Git version control
├── .gitignore           # Ignore patterns for iOS/Android/IDE files
├── README.md            # Project title and description
└── CLAUDE.md            # This file - AI assistant guidance
```

### Expected Future Structure

As the project develops, the following structure is anticipated:

```
rentstreak/
├── android/             # Android-specific code and configuration
│   ├── app/
│   ├── build.gradle
│   └── gradle/
├── ios/                 # iOS-specific code and configuration
│   ├── RentStreak/
│   ├── RentStreak.xcodeproj/
│   └── Podfile
├── src/ or lib/         # Shared application code
│   ├── components/      # Reusable UI components
│   ├── screens/         # Screen/page components
│   ├── services/        # Business logic and API calls
│   ├── models/          # Data models and types
│   ├── utils/           # Utility functions
│   └── config/          # Configuration files
├── assets/              # Images, fonts, and other static resources
├── tests/               # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                # Additional documentation
├── .github/             # GitHub Actions workflows (CI/CD)
├── package.json         # Dependencies (if React Native/web-based)
└── README.md            # User-facing documentation
```

## Technology Stack Identification

### Current Evidence
Based on `.gitignore` patterns, the project is configured for:

- **iOS Development**: Xcode, CocoaPods, iOS build artifacts
- **Android Development**: Gradle, Android Studio, Android build artifacts
- **IDEs**: IntelliJ IDEA / Android Studio support

### Likely Technology Choices
When technology decisions are made, they will likely include one of:

1. **React Native** - Cross-platform JavaScript/TypeScript framework
2. **Flutter** - Cross-platform Dart framework
3. **Native** - Separate Swift (iOS) and Kotlin/Java (Android) codebases
4. **Ionic** - Web-based cross-platform framework

## Development Workflows

### Branch Strategy

- **Main Branch**: `main` or `master` - production-ready code
- **Development Branch**: `develop` - integration branch for features
- **Feature Branches**: `feature/description` or `claude/session-id` for AI-assisted development
- **Bugfix Branches**: `bugfix/description`
- **Hotfix Branches**: `hotfix/description`

### Git Commit Conventions

Follow conventional commit format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependencies, build config
- `perf`: Performance improvements

**Examples:**
- `feat(auth): add user login functionality`
- `fix(profile): resolve crash on image upload`
- `docs: update README with setup instructions`
- `chore(deps): update react-native to v0.72`

### Pull Request Guidelines

1. **Title**: Clear, descriptive title following commit convention
2. **Description**: Include:
   - Summary of changes
   - Motivation and context
   - Screenshots/recordings for UI changes
   - Testing performed
   - Related issues/tickets
3. **Review**: Request review from appropriate team members
4. **Testing**: Ensure all tests pass before merging
5. **CI/CD**: Wait for all automated checks to complete

## Code Conventions

### File Naming

- **Components**: PascalCase - `UserProfile.tsx`, `LoginScreen.swift`
- **Utilities**: camelCase - `dateFormatter.ts`, `apiClient.js`
- **Tests**: Match source file with `.test` or `.spec` suffix - `UserProfile.test.tsx`
- **Constants**: UPPER_SNAKE_CASE - `API_ENDPOINTS.ts`

### Code Style

- **Indentation**: 2 or 4 spaces (to be determined by project setup)
- **Line Length**: Maximum 80-100 characters
- **Semicolons**: Consistent usage (project-specific)
- **Quotes**: Single or double quotes consistently
- **Formatting**: Use project's linter/formatter (ESLint, Prettier, SwiftLint, ktlint)

### Code Organization Principles

1. **Separation of Concerns**: Keep UI, business logic, and data layers separate
2. **DRY (Don't Repeat Yourself)**: Extract reusable code into utilities/components
3. **SOLID Principles**: Follow for maintainable, scalable code
4. **Component Size**: Keep components small and focused (< 250 lines)
5. **Function Length**: Functions should be concise (< 50 lines ideally)

## Testing Guidelines

### Test Types

1. **Unit Tests**: Test individual functions and components in isolation
2. **Integration Tests**: Test interactions between modules
3. **E2E Tests**: Test complete user flows
4. **Snapshot Tests**: Test UI component rendering

### Test Coverage Goals

- **Minimum**: 70% code coverage
- **Target**: 80%+ code coverage
- **Critical Paths**: 100% coverage for authentication, payments, data persistence

### Running Tests

```bash
# Unit tests
npm test                    # React Native/JavaScript
./gradlew test             # Android
xcodebuild test            # iOS

# E2E tests
npm run test:e2e           # Common pattern
```

## Dependencies and Package Management

### Adding Dependencies

1. **Check License**: Ensure compatible license (MIT, Apache 2.0, BSD)
2. **Check Maintenance**: Prefer actively maintained packages
3. **Check Size**: Consider bundle size impact
4. **Security**: Check for known vulnerabilities
5. **Document**: Add rationale in commit message or PR description

### Dependency Updates

- **Regular Updates**: Review and update dependencies monthly
- **Security Patches**: Apply immediately
- **Major Versions**: Test thoroughly before upgrading

## Security Best Practices

### Code Security

- **No Hardcoded Secrets**: Use environment variables or secure key storage
- **Input Validation**: Validate all user inputs
- **API Security**: Use proper authentication and authorization
- **Data Encryption**: Encrypt sensitive data at rest and in transit
- **Dependency Scanning**: Regularly scan for vulnerable dependencies

### Mobile-Specific Security

- **iOS**: Use Keychain for sensitive data storage
- **Android**: Use EncryptedSharedPreferences or Keystore
- **SSL Pinning**: Implement for API communications
- **Code Obfuscation**: Enable ProGuard/R8 (Android) and code optimization (iOS)

## Performance Guidelines

### Mobile Performance

- **App Size**: Keep app bundle size minimal
- **Launch Time**: Optimize cold start time (< 2 seconds target)
- **Memory Usage**: Monitor and optimize memory consumption
- **Battery Usage**: Minimize background processing and network calls
- **Smooth UI**: Maintain 60fps (or 120fps on supported devices)

### Code Performance

- **Lazy Loading**: Load resources and components on demand
- **Memoization**: Cache expensive computations
- **Virtualized Lists**: Use for long scrollable lists
- **Image Optimization**: Compress and properly size images
- **Network Optimization**: Batch requests, implement caching

## Accessibility (a11y)

### Requirements

- **Screen Reader Support**: All UI elements properly labeled
- **Color Contrast**: WCAG AA compliance minimum
- **Touch Targets**: Minimum 44x44 points (iOS) / 48x48 dp (Android)
- **Text Scaling**: Support dynamic text sizes
- **Keyboard Navigation**: Ensure keyboard accessibility where applicable

## Error Handling

### Error Handling Strategy

1. **Graceful Degradation**: App should never crash unexpectedly
2. **User-Friendly Messages**: Clear, actionable error messages
3. **Logging**: Log errors for debugging (without exposing sensitive data)
4. **Retry Mechanisms**: Implement for network failures
5. **Offline Support**: Handle offline scenarios gracefully

### Error Logging

```javascript
// Example pattern
try {
  // Risky operation
} catch (error) {
  logger.error('Operation failed', {
    operation: 'operationName',
    error: error.message,
    userId: user.id // If relevant
  });
  showUserFriendlyError();
}
```

## AI Assistant Specific Guidelines

### When Making Changes

1. **Understand Context**: Read relevant files before making changes
2. **Follow Patterns**: Match existing code style and patterns
3. **Test Changes**: Verify changes don't break existing functionality
4. **Document Decisions**: Explain non-obvious choices in comments or commit messages
5. **Ask When Uncertain**: Request clarification on ambiguous requirements

### Code Review Checklist

Before committing changes, verify:

- [ ] Code follows project conventions and style
- [ ] No console.log or debug statements in production code
- [ ] No commented-out code blocks
- [ ] Proper error handling implemented
- [ ] Edge cases considered
- [ ] No security vulnerabilities introduced
- [ ] Performance impact considered
- [ ] Accessibility requirements met
- [ ] Tests added or updated
- [ ] Documentation updated if needed

### Common Pitfalls to Avoid

1. **Over-Engineering**: Don't add unnecessary complexity
2. **Premature Optimization**: Optimize based on actual bottlenecks
3. **Breaking Changes**: Be cautious with API changes
4. **Scope Creep**: Stay focused on the task at hand
5. **Ignoring Edge Cases**: Consider null/undefined, empty arrays, network failures
6. **Platform Differences**: Account for iOS vs Android differences

## Documentation Standards

### Code Documentation

- **Complex Logic**: Add inline comments explaining "why" not "what"
- **Public APIs**: Document parameters, return values, and behavior
- **TODOs**: Use `TODO:` comments with context and priority
- **FIXMEs**: Use `FIXME:` for known issues requiring attention

### Documentation Files

- **README.md**: User-facing, setup instructions, project overview
- **CLAUDE.md**: This file - AI assistant guidance (keep updated)
- **API.md**: API documentation (if backend/API layer exists)
- **CHANGELOG.md**: Track notable changes per release
- **CONTRIBUTING.md**: Contribution guidelines (if open source)

## Build and Deployment

### Build Configurations

- **Development**: Debug builds with logging, dev API endpoints
- **Staging**: Release builds pointing to staging environment
- **Production**: Optimized release builds for app stores

### CI/CD Pipeline (Future)

Expected automated checks:
1. Linting and code style validation
2. Unit and integration tests
3. Build verification (iOS and Android)
4. Security scanning
5. Test coverage reporting
6. Automated deployment to TestFlight/Play Store Beta

## Environment Variables

### Configuration Pattern

Store environment-specific values in configuration files:

```
# .env.development
API_URL=https://dev-api.rentstreak.com
LOG_LEVEL=debug

# .env.production
API_URL=https://api.rentstreak.com
LOG_LEVEL=error
```

**Never commit**:
- API keys
- Secrets or passwords
- Private certificates
- Environment files with sensitive data

## Useful Commands Reference

### Git Commands

```bash
# Check status
git status

# Create feature branch
git checkout -b feature/description

# Stage changes
git add .

# Commit with message
git commit -m "feat(scope): description"

# Push to remote
git push -u origin branch-name

# Sync with main
git fetch origin
git rebase origin/main
```

### Development Commands (Examples - Update When Known)

```bash
# Install dependencies
npm install          # React Native
pod install          # iOS CocoaPods
./gradlew build      # Android

# Start development
npm start            # React Native
npm run ios          # iOS simulator
npm run android      # Android emulator

# Testing
npm test             # Run tests
npm run lint         # Run linter
npm run format       # Format code

# Build
npm run build        # Create production build
```

## Resources and Links

### Documentation
- [README.md](./README.md) - Project overview
- [.gitignore](./.gitignore) - Ignored files configuration

### External Resources (To Be Added)
- Design system / style guide
- API documentation
- Project management board
- Team communication channels

## Changelog

### 2025-11-17
- Initial CLAUDE.md created
- Repository analyzed and documented
- Development guidelines established

---

## Notes for Future Updates

As the project evolves, keep this document updated with:
- Actual technology stack once determined
- Specific setup instructions
- Team-specific conventions and decisions
- Links to design resources and documentation
- Deployment procedures
- Troubleshooting guides

**Last Updated**: 2025-11-17
**Document Version**: 1.0.0
