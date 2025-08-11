# Development Rules and Guidelines

## Core Principles
- Only env file is `.env` - never commit this file
- Never use any emojis in code, comments, or documentation
- Always think thoroughly before executing any command or code
- Focus only on the problem at hand - no hallucinations or assumptions

## React Native Development Guidelines

### Project Setup and Structure
- Use Expo for React Native development unless bare workflow is specifically required
- Follow React Native best practices for folder structure (components/, screens/, navigation/, services/, etc.)
- Keep platform-specific code in `.ios.js` and `.android.js` files when needed
- Use TypeScript for type safety throughout the application

### Convex Integration Rules
- Store Convex deployment URL in `.env` as `EXPO_PUBLIC_CONVEX_URL`
- Never hardcode Convex URLs or API keys in the codebase
- Use ConvexProvider at the root of the app component tree
- Implement proper error handling for all Convex queries and mutations
- Use optimistic updates for better UX when appropriate
- Cache Convex client properly to avoid unnecessary re-connections

### Authentication with Convex
- Implement auth flow using Convex's built-in authentication system
- Store auth tokens securely using expo-secure-store or React Native Keychain
- Never store sensitive auth data in AsyncStorage
- Implement proper session management and token refresh logic
- Handle auth state changes gracefully throughout the app
- Use protected routes/screens that require authentication
- Implement proper logout that clears all session data

### State Management
- Use Convex's reactive queries for real-time data synchronization
- Avoid redundant state management libraries when Convex handles the data
- Keep local state minimal - prefer Convex as single source of truth
- Use React Context for non-Convex app-wide state if needed

### Performance Optimization
- Implement proper loading states for all Convex operations
- Use React.memo and useMemo for expensive computations
- Lazy load screens and components where appropriate
- Optimize images with proper sizing and caching
- Minimize bundle size by avoiding unnecessary dependencies

### Error Handling
- Implement comprehensive error boundaries
- Provide user-friendly error messages
- Log errors appropriately for debugging (but never log sensitive data)
- Handle network connectivity issues gracefully
- Implement retry logic for failed Convex operations

### Security Best Practices
- Validate all user inputs on both client and Convex backend
- Implement proper role-based access control in Convex functions
- Never expose sensitive operations directly to the client
- Use Convex schema validation for data integrity
- Sanitize data before displaying to prevent XSS attacks
- Enable certificate pinning for production apps

### Testing Requirements
- Write unit tests for utility functions and business logic
- Test Convex functions independently
- Implement integration tests for auth flows
- Test on both iOS and Android platforms
- Test offline scenarios and error states
- Use Detox or similar for E2E testing

### Code Quality Standards
- Follow ESLint and Prettier configurations consistently
- Use meaningful variable and function names
- Keep components small and focused (single responsibility)
- Document complex logic with clear comments
- Avoid magic numbers - use constants
- Handle all promise rejections
- Use proper TypeScript types - avoid 'any'

### Development Workflow
- Test on real devices, not just simulators
- Check for memory leaks regularly
- Monitor bundle size and app performance
- Use feature flags for gradual rollouts
- Implement proper CI/CD pipeline
- Version the app properly following semantic versioning

### Convex-Specific Best Practices
- Design schema with proper indexes for query performance
- Use Convex transactions for atomic operations
- Implement proper pagination for large datasets
- Use Convex scheduled functions for background tasks
- Leverage Convex's file storage for media handling
- Monitor Convex function execution times
- Implement proper rate limiting where needed
