# Repository guidance

## Work modes

- Default to exploration for design iterations, prototypes, and small changes. Make focused edits directly; do not require a formal spec, separate plan, worktree, or TDD.
- Apply production rigor when the user explicitly asks to ship, harden, prepare a release, or use strict TDD. Match verification to risk and obey any stronger test requirements below.
- Ask before deployments, production-data changes, live service mutations, schema migrations, or security-rule changes.

## Project Overview

This is a comprehensive iMessage prototype built with React Native and Expo, featuring both inbox list view and individual chat functionality. The app replicates the authentic iOS Messages experience with pixel-perfect design, smooth animations, and proper state management. Built with TypeScript throughout and follows modern React Native best practices.

## Development Commands

### Starting Development

```bash
nvm use              # Select the pinned Node 26 toolchain
npm install          # Install dependencies
npm start           # Start Expo development server
npm run ios         # Run on iOS simulator
```

### Code Quality

```bash
npm run verify      # Run hygiene and CI checks, including iOS prebuild/export
npm run lint        # Run ESLint with modern flat config
npm run lint:fix    # Auto-fix ESLint issues
npm run typecheck   # Type check with TypeScript 7
npm run format      # Format code with Prettier
npm run format:check # Check code formatting
```

The `typescript7` package is TypeScript 7, which does the type check. `typescript` stays on 6, the version Expo SDK 57 expects and typescript-eslint needs. Use `npm run typecheck`, because both packages install a `tsc` command.

Install `actionlint` and `zizmor` on your PATH before running `npm run verify`.

`npm run verify` regenerates ignored native iOS files and writes the export to `dist/`. `npm run doctor` runs Expo Doctor offline; it currently reports existing configuration issues and isn't part of `verify` or CI.

### Testing

```bash
npm test              # Run test suite
npm run test:watch    # Run tests in watch mode
npm run test:coverage # Run tests with coverage report
npm run test:ci       # Run tests in CI mode
```

### Git Hooks

```bash
npm run setup-hooks  # Setup pre-commit and pre-push hooks
```

Pre-commit runs: Prettier, ESLint, TypeScript, Expo checks, Gitleaks (if installed)
Pre-push runs: Full test suite

### Building

```bash
npx expo export --platform ios   # Production iOS export
```

## Architecture

### Component Structure

- `App.tsx` - Root component with navigation setup
- `screens/ChatScreen.tsx` - Main chat interface with message state management
- `screens/InboxScreen.tsx` - Inbox list view with conversations
- `components/bubbles/` - Message bubble components with reactions
- `components/chat/` - Chat-related UI components (input bar, typing indicator)
- `components/inbox/` - Inbox UI components (chat items, search)
- `components/navigation/` - Navigation bar components
- `components/avatars/` - Profile photo components

### Key Features

- Message state managed in ChatScreen component with Message interface
- Auto-scrolling to new messages with useEffect and ScrollView ref
- Keyboard avoidance using KeyboardAvoidingView
- Message reactions (heart, thumbsUp, haha, doubleExclamation)
- Timestamp grouping logic (shows timestamps 15+ minutes apart)
- iOS-specific styling matching native iMessage design

### Message Data Structure

```typescript
interface Message {
  id: string;
  text: string;
  isSender: boolean;
  timestamp: string;
  hasReaction?: boolean;
  reactionType?: 'heart' | 'thumbsUp' | 'haha' | 'doubleExclamation';
}
```

### Development Notes

- Uses Expo SDK 57 with React Native 0.86.3
- TypeScript strict mode enabled
- iOS-only platform target with new architecture enabled
- SafeAreaView used for proper iPhone notch/home indicator handling
- StyleSheet-based styling with iOS design system colors (#0078ff blue, #e9e9eb gray)
- Jest + React Native Testing Library for testing
- Comprehensive CI/CD pipeline with GitHub Actions
- Automated semantic versioning and releases

### AI Integration

- Supports both Anthropic Claude and OpenAI GPT models
- Mobile service layer calls a loopback proxy from `services/ai/`
- Provider SDKs and private credentials stay under `server/ai-proxy/`
- The app reads only the non-secret `EXPO_PUBLIC_AI_PROXY_URL`
- Run `npm run ai-proxy` alongside the iOS Simulator during local development
- Typing indicator shown during AI response generation
- Contextual responses based on last 10 messages
- Fallback to preset responses if API unavailable
- Music detection and Apple Music integration for music-related queries
- See `docs/AI_FLOW.md` for detailed AI response flow and decision logic

## Testing

### Test Framework

- **Jest** with `jest-expo` preset for React Native compatibility
- **React Native Testing Library** for component testing
- Test files located in `__tests__` directories alongside components
- Coverage tracking with Codecov integration

### Testing Patterns

- Component tests focus on behavior, not implementation details
- Mock external dependencies (expo-blur, expo-symbols, AI services)
- Use `fireEvent` for simulating user interactions
- Test both happy paths and edge cases
- Include tests for accessibility and error states

### Running Tests

Tests run automatically in:

- **Pre-push hook**: Full test suite must pass before pushing
- **CI/CD pipeline**: Tests run on every push and PR
- **Local development**: Use watch mode for TDD workflow

## CI/CD Pipeline

### Overview

Comprehensive GitHub Actions pipeline with 4 main jobs:

1. **Code Quality** - ESLint, Prettier, TypeScript checks
2. **Unit Tests** - Jest suite + coverage reporting
3. **Build Validation** - Expo checks, iOS prebuild, bundle analysis
4. **Automated Releases** - Semantic versioning + CHANGELOG generation

Security scanning is handled by GitHub's native features: secret scanning + push protection (repo settings), CodeQL (separate workflow), and Dependabot (config). The local pre-commit hook also runs Gitleaks before commits land.

### Branch Protection

Main branch requires:

- All CI checks passing
- No merge conflicts
- Up-to-date with base branch

### Semantic Versioning

- Uses conventional commits (feat:, fix:, chore:, etc.)
- Automatic version bumping on merge to main
- Auto-generated CHANGELOG.md
- GitHub releases with release notes

See `docs/CI_CD_SETUP.md` for detailed pipeline documentation.

## Code Review Rules

- Flag provider SDKs or private AI credentials in the mobile bundle, any secret using an
  `EXPO_PUBLIC_*` name, or proxy routes that accept unvalidated provider/model/input data.
- Flag conversation content, provider credentials, or raw model responses in logs,
  fixtures, analytics, crash reports, or user-visible error details.
- Flag message-state or async-response changes that can apply a stale response to a
  different conversation or continue updating state after cancellation/unmount.
