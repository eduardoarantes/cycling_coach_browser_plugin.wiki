# TrainingPeaks Browser Plugin - Implementation Plan

**Parent Issue**: [#1 - Create TrainingPeaks browser plugin for workout library access](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/1)
**Architecture Document**: [Issue-1-TrainingPeaks-Plugin-Architecture](Issue-1-TrainingPeaks-Plugin-Architecture)
**Version**: 1.0
**Date**: 2026-02-20
**Status**: Ready for Implementation

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Implementation Scope](#implementation-scope)
- [Project Analysis](#project-analysis)
- [Implementation Strategy](#implementation-strategy)
- [Sub-Task Breakdown](#sub-task-breakdown)
- [Risk Mitigation Plan](#risk-mitigation-plan)
- [Testing Strategy](#testing-strategy)
- [Success Criteria](#success-criteria)
- [Implementation Timeline](#implementation-timeline)

---

## Executive Summary

This implementation plan breaks down Issue #1 (TrainingPeaks Browser Plugin) into actionable sub-tasks following clean code principles and Test-Driven Development (TDD) methodology. The plan is designed to deliver a production-ready Chrome extension that enables users to access TrainingPeaks workout libraries through their authenticated browser session.

### Key Implementation Highlights

- **Approach**: Incremental development with continuous integration
- **Methodology**: TDD with comprehensive test coverage (>80%)
- **Architecture Pattern**: Layered architecture (UI → Services → Background → API)
- **State Management**: Zustand (client) + React Query (server)
- **Validation**: Zod schemas for runtime type safety
- **Distribution**: Chrome Web Store (unlisted listing)

### Current Project State

- Git diff shows no existing implementation (clean slate)
- Architecture documentation completed and approved
- API reference data available (user.json, library_list.json, library_data.json)
- Project specification documented
- No existing codebase to migrate or refactor

---

## Implementation Scope

### In Scope (Milestone 1)

1. **Project Initialization**
   - Vite + TypeScript + React project setup
   - @crxjs/vite-plugin configuration
   - Chrome Extension Manifest V3 setup
   - Development environment configuration

2. **Authentication System**
   - Content script for token interception
   - Bearer token extraction from XHR/fetch requests
   - Secure token storage using chrome.storage.local
   - Authentication state management

3. **API Integration**
   - Service layer for 3 TrainingPeaks endpoints
   - TypeScript interfaces and Zod schemas
   - React Query configuration
   - Error handling and retry logic

4. **User Interface**
   - Library list display component
   - Authentication status indicator
   - Loading and error states
   - Responsive design with Tailwind CSS

5. **Testing Infrastructure**
   - Vitest unit and component tests
   - Playwright E2E tests in authenticated context
   - CI/CD pipeline (GitHub Actions)
   - Code coverage reporting

6. **Distribution**
   - Production build configuration
   - Chrome Web Store listing (unlisted)
   - Installation documentation
   - User guide

### Out of Scope (Future Enhancements)

- Library search/filter functionality
- Workout details view
- Favorite libraries
- Offline mode
- Workout export features
- Calendar integration
- Multi-account support

---

## Project Analysis

### Architecture Overview

The implementation follows a clean, layered architecture:

```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[React Components]
        Hooks[Custom Hooks]
    end

    subgraph "State Management Layer"
        Zustand[Zustand Store<br/>Client State]
        ReactQuery[React Query<br/>Server State]
    end

    subgraph "Service Layer"
        API[API Service]
        Auth[Auth Service]
        Storage[Storage Service]
    end

    subgraph "Extension Layer"
        BG[Background Worker]
        CS[Content Script]
    end

    subgraph "External"
        TP[TrainingPeaks API]
    end

    UI --> Hooks
    Hooks --> Zustand
    Hooks --> ReactQuery
    ReactQuery --> API
    Zustand --> Auth
    API --> BG
    Auth --> Storage
    BG --> TP
    CS --> BG
```

### Technology Stack Rationale

Following Uncle Bob's principle of "Defer decisions as long as possible, but when you decide, decide wisely":

**Build Tool: Vite 7.3.1**
- Fastest HMR in the industry (<50ms)
- Native ESM support
- Battle-tested with Chrome extensions
- Excellent TypeScript integration

**Language: TypeScript 5.9**
- Type safety prevents entire classes of bugs
- Self-documenting code
- Refactoring confidence
- IDE autocomplete and intellisense

**UI Framework: React 19.2.4**
- Component-based architecture (SOLID principles)
- Large ecosystem
- Well-tested in extension context
- Concurrent features for better UX

**State Management**
- Zustand 5.0.11: Minimal client state (1KB bundle)
- React Query 5.90.21: Server state with intelligent caching

**Validation: Zod 4.3.6**
- Runtime validation prevents API breaking changes
- TypeScript inference (DRY principle)
- 14x faster string parsing vs Zod 3

**Styling: Tailwind CSS 4.1**
- Rapid development
- Consistent design system
- Small bundle with purging
- 5x faster builds vs Tailwind 3

### Clean Code Principles Applied

**Single Responsibility Principle (SRP)**
- Each service handles one concern
- Components focus on presentation
- Hooks encapsulate data fetching logic
- Clear separation of UI, business logic, and data access

**Open/Closed Principle (OCP)**
- API service extensible for new endpoints
- Component composition over inheritance
- Schema validation allows API evolution

**Dependency Inversion Principle (DIP)**
- UI depends on abstractions (hooks)
- Services inject dependencies
- Testable architecture

**DRY (Don't Repeat Yourself)**
- Shared TypeScript types
- Reusable components
- Common utilities

**KISS (Keep It Simple, Stupid)**
- Minimal dependencies
- Straightforward data flow
- No over-engineering

**YAGNI (You Aren't Gonna Need It)**
- Only implement Milestone 1 features
- Defer advanced features
- Start simple, iterate based on feedback

---

## Implementation Strategy

### Development Approach

**Phase-Based Implementation**: Each phase delivers working functionality

```mermaid
graph LR
    A[Phase 1:<br/>Foundation] --> B[Phase 2:<br/>Authentication]
    B --> C[Phase 3:<br/>API Layer]
    C --> D[Phase 4:<br/>UI Development]
    D --> E[Phase 5:<br/>Testing]
    E --> F[Phase 6:<br/>Distribution]
```

**Test-Driven Development (TDD)**
1. Write failing test
2. Write minimum code to pass
3. Refactor for clean code
4. Repeat

**Continuous Integration**
- All tests run on every commit
- Automatic linting and type checking
- Code coverage reports
- Build verification

### Integration Points

**TrainingPeaks API Integration**
```mermaid
sequenceDiagram
    participant User
    participant Extension
    participant ContentScript
    participant Background
    participant TP_API as TrainingPeaks API

    User->>Extension: Opens popup
    Extension->>Background: Request auth status
    Background->>Background: Check stored token

    alt No token available
        Background->>ContentScript: Request token
        ContentScript->>ContentScript: Intercept TP requests
        ContentScript->>Background: Send bearer token
        Background->>Background: Store token
    end

    Background->>TP_API: GET /users/v3/user
    TP_API-->>Background: User data
    Background->>TP_API: GET /exerciselibrary/v2/libraries
    TP_API-->>Background: Libraries list
    Background-->>Extension: Return data
    Extension->>User: Display libraries
```

### File Organization Strategy

Following the architecture document's project structure, with emphasis on:
- Feature-based organization where appropriate
- Clear separation of concerns
- Easy navigation and discoverability
- Scalability for future features

---

## Sub-Task Breakdown

The implementation is divided into 6 phases, each with specific sub-tasks. Each sub-task will be created as a GitHub sub-issue linked to Issue #1.

### Phase 1: Project Foundation (Week 1)

**Sub-Task 1.1: Initialize Vite + TypeScript Project**
- Create Vite project with React-TS template
- Configure TypeScript (strict mode, path aliases)
- Set up ESLint with TypeScript rules
- Configure Prettier for consistent formatting
- Create initial folder structure

**Files to Create**:
- `package.json`
- `tsconfig.json`
- `vite.config.ts`
- `.eslintrc.json`
- `.prettierrc`
- Directory structure per architecture doc

**Sub-Task 1.2: Configure Chrome Extension Setup**
- Install @crxjs/vite-plugin
- Create manifest.json (Manifest V3)
- Configure host permissions
- Set up content security policy
- Create basic popup HTML

**Files to Create**:
- `public/manifest.json`
- `src/popup/index.html`
- `src/popup/main.tsx`
- `src/popup/App.tsx`

**Sub-Task 1.3: Development Environment Configuration**
- Set up Git hooks with Husky
- Configure commit message linting
- Create npm scripts for development
- Test hot reload functionality
- Verify extension loads in Chrome

**Files to Create**:
- `.husky/pre-commit`
- `scripts/build.ts`

**Acceptance Criteria**:
- `npm run dev` starts Vite dev server
- Extension loads without errors in Chrome
- TypeScript compilation successful
- Linting passes with no warnings
- Hot reload working for popup changes

---

### Phase 2: Authentication & Token Management (Week 2)

**Sub-Task 2.1: Content Script for Token Interception**
- Create content script entry point
- Implement fetch/XHR interception logic
- Extract bearer token from Authorization headers
- Send token to background via messaging
- Handle token updates

**Files to Create**:
- `src/content/tokenInterceptor.ts`
- `src/content/injected.ts`

**Sub-Task 2.2: Background Service Worker**
- Create service worker entry point
- Implement message handler for token reception
- Set up chrome.runtime.onMessage listener
- Forward API requests to TrainingPeaks
- Handle CORS and permissions

**Files to Create**:
- `src/background/index.ts`
- `src/background/messageHandler.ts`

**Sub-Task 2.3: Storage Service & Auth Service**
- Implement chrome.storage.local wrapper
- Create secure token storage methods
- Build auth service with token management
- Add token expiration detection
- Create token refresh mechanism

**Files to Create**:
- `src/services/storageService.ts`
- `src/services/authService.ts`
- `src/services/__tests__/authService.test.ts`

**Sub-Task 2.4: Zustand Auth Store**
- Create auth store with TypeScript types
- Implement token state management
- Add authentication status computed state
- Create store actions (setToken, clearToken)
- Add store persistence middleware

**Files to Create**:
- `src/store/authStore.ts`
- `src/store/types.ts`
- `src/hooks/useAuth.ts`

**Sub-Task 2.5: Auth Status UI Component**
- Create AuthStatus component
- Display logged in/out state
- Show user information when authenticated
- Add "Retry Authentication" button
- Style with Tailwind CSS

**Files to Create**:
- `src/popup/components/AuthStatus.tsx`
- `src/popup/components/__tests__/AuthStatus.test.tsx`

**Acceptance Criteria**:
- Token extracted from TrainingPeaks session
- Token stored securely in chrome.storage.local
- Auth state persists across browser restarts
- UI reflects authentication status
- Token updates when user re-authenticates

---

### Phase 3: API Integration (Week 3)

**Sub-Task 3.1: TypeScript Types & Zod Schemas**
- Create interfaces for User API response
- Create interfaces for Libraries API response
- Create interfaces for Library Items API response
- Implement Zod schemas for validation
- Export inferred types from schemas

**Files to Create**:
- `src/types/api.types.ts`
- `src/schemas/user.schema.ts`
- `src/schemas/library.schema.ts`
- `src/schemas/api.schema.ts`

**Sub-Task 3.2: API Service Layer**
- Create base API client with fetch wrapper
- Implement getUserInfo endpoint
- Implement getLibraries endpoint
- Implement getLibraryItems endpoint
- Add error handling and retry logic
- Validate responses with Zod schemas

**Files to Create**:
- `src/services/apiService.ts`
- `src/background/api/trainingPeaks.ts`
- `src/background/api/types.ts`
- `src/services/__tests__/apiService.test.ts`

**Sub-Task 3.3: React Query Configuration**
- Set up QueryClient with default options
- Configure cache time and stale time
- Set up retry and refetch policies
- Add QueryClientProvider to app
- Create devtools integration

**Files to Create**:
- `src/utils/queryClient.ts`

**Sub-Task 3.4: Custom Query Hooks**
- Create useUser hook for user data
- Create useLibraries hook for libraries list
- Create useLibraryItems hook for library content
- Add loading and error state handling
- Implement optimistic updates

**Files to Create**:
- `src/hooks/useUser.ts`
- `src/hooks/useLibraries.ts`
- `src/hooks/useLibraryItems.ts`

**Acceptance Criteria**:
- All 3 API endpoints working
- Responses validated with Zod schemas
- Type-safe API responses throughout app
- Error states handled gracefully
- Network errors retry automatically (2 retries)
- Data caches for 5 minutes

---

### Phase 4: UI Development (Week 4)

**Sub-Task 4.1: Tailwind CSS Configuration**
- Install and configure Tailwind CSS 4.1
- Create custom color palette
- Set up responsive breakpoints
- Configure CSS purging
- Add global styles

**Files to Create**:
- `tailwind.config.js`
- `src/styles/globals.css`

**Sub-Task 4.2: Library List Component**
- Create LibraryList component
- Implement library rendering logic
- Add empty state handling
- Display library count
- Add loading skeleton

**Files to Create**:
- `src/popup/components/LibraryList.tsx`
- `src/popup/components/__tests__/LibraryList.test.tsx`

**Sub-Task 4.3: Library Card Component**
- Create LibraryCard component
- Display library name and owner
- Show item count badge
- Add hover effects
- Style with Tailwind

**Files to Create**:
- `src/popup/components/LibraryCard.tsx`
- `src/popup/components/__tests__/LibraryCard.test.tsx`

**Sub-Task 4.4: Loading & Error States**
- Create LoadingState component with skeleton
- Create ErrorState component with retry
- Create EmptyState component
- Add error boundary for React errors
- Implement graceful degradation

**Files to Create**:
- `src/popup/components/LoadingState.tsx`
- `src/popup/components/ErrorState.tsx`
- `src/popup/components/EmptyState.tsx`
- `src/popup/components/ErrorBoundary.tsx`

**Sub-Task 4.5: Main Popup Integration**
- Integrate all components in App.tsx
- Implement responsive layout
- Add proper spacing and alignment
- Test different screen sizes
- Ensure accessibility (ARIA labels)

**Files to Update**:
- `src/popup/App.tsx`

**Acceptance Criteria**:
- Libraries display correctly with all data
- Loading states show smooth skeletons
- Error messages clear and actionable
- Empty state provides helpful guidance
- UI responsive and works at 320px width
- Accessibility score >90 (Lighthouse)

---

### Phase 5: Testing Infrastructure (Week 5)

**Sub-Task 5.1: Vitest Unit Test Configuration**
- Install and configure Vitest
- Set up test environment (jsdom)
- Configure code coverage reporting
- Create test utilities
- Add coverage thresholds (>80%)

**Files to Create**:
- `vitest.config.ts`
- `tests/setup.ts`
- `tests/utils/testUtils.tsx`

**Sub-Task 5.2: Service Layer Unit Tests**
- Write tests for authService
- Write tests for storageService
- Write tests for apiService
- Test error scenarios
- Achieve >90% coverage

**Files to Create**:
- `tests/unit/services/authService.test.ts`
- `tests/unit/services/storageService.test.ts`
- `tests/unit/services/apiService.test.ts`

**Sub-Task 5.3: Component Tests with React Testing Library**
- Write tests for LibraryList component
- Write tests for LibraryCard component
- Write tests for AuthStatus component
- Write tests for LoadingState/ErrorState
- Test user interactions

**Files to Create**:
- `tests/components/LibraryList.test.tsx`
- `tests/components/LibraryCard.test.tsx`
- `tests/components/AuthStatus.test.tsx`
- `tests/components/ErrorState.test.tsx`

**Sub-Task 5.4: Playwright E2E Test Setup**
- Install and configure Playwright
- Create extension test helpers
- Set up authenticated browser context
- Create page object models
- Configure screenshot/video capture

**Files to Create**:
- `playwright.config.ts`
- `tests/e2e/helpers/setup.ts`
- `tests/e2e/helpers/extensionUtils.ts`

**Sub-Task 5.5: E2E Test Scenarios**
- Test authenticated user workflow
- Test unauthenticated user workflow
- Test token expiration handling
- Test API error scenarios
- Test library fetching and display

**Files to Create**:
- `tests/e2e/authenticated.spec.ts`
- `tests/e2e/unauthenticated.spec.ts`
- `tests/e2e/errorHandling.spec.ts`

**Sub-Task 5.6: CI/CD Pipeline**
- Create GitHub Actions workflow
- Configure test jobs (unit, component, E2E)
- Set up code coverage reporting
- Add linting and type checking
- Configure build verification

**Files to Create**:
- `.github/workflows/ci.yml`
- `.github/workflows/release.yml`

**Acceptance Criteria**:
- All tests passing
- Code coverage >80%
- E2E tests run in authenticated browser
- CI runs on every commit
- Build succeeds in CI environment
- Coverage reports uploaded to CI

---

### Phase 6: Distribution & Documentation (Week 6)

**Sub-Task 6.1: Production Build Configuration**
- Optimize Vite build for production
- Configure bundle splitting
- Minimize bundle size
- Generate source maps
- Create ZIP packaging script

**Files to Create**:
- `scripts/package.ts`
- Update `vite.config.ts`

**Sub-Task 6.2: Extension Assets**
- Create extension icons (16px, 48px, 128px)
- Create promotional images
- Generate screenshots for Web Store
- Create demo video (optional)

**Files to Create**:
- `public/icons/icon16.png`
- `public/icons/icon48.png`
- `public/icons/icon128.png`

**Sub-Task 6.3: Chrome Web Store Listing**
- Create Chrome Web Store developer account
- Prepare extension listing
- Write store description
- Upload screenshots
- Submit for review (unlisted)

**Deliverable**: Chrome Web Store unlisted URL

**Sub-Task 6.4: User Documentation**
- Write installation guide
- Create user guide with screenshots
- Document common issues
- Add FAQ section
- Create quick start guide

**Files to Create**:
- `docs/INSTALLATION.md`
- `docs/USER_GUIDE.md`
- `docs/FAQ.md`

**Sub-Task 6.5: Developer Documentation**
- Write development setup guide
- Document architecture decisions
- Create contribution guidelines
- Add API documentation
- Document testing procedures

**Files to Create**:
- `docs/DEVELOPMENT.md`
- `docs/CONTRIBUTING.md`
- `docs/API.md`

**Sub-Task 6.6: Final QA & Release**
- Complete QA checklist
- Test on multiple browsers (Chrome, Edge, Brave)
- Verify all acceptance criteria met
- Create release notes
- Tag v1.0 release

**Files to Create**:
- `CHANGELOG.md`
- `README.md`

**Acceptance Criteria**:
- Bundle size <2MB
- Extension works on fresh install
- All documentation complete and clear
- Chrome Web Store listing approved
- Installation process verified by non-developer
- Ready for distribution

---

## Risk Mitigation Plan

### Critical Risks

**Risk 1: Token Expiration**
```mermaid
graph LR
    A[Token Expires] --> B{Detect 401}
    B -->|Yes| C[Clear Token]
    C --> D[Prompt User]
    D --> E[User Refreshes TP]
    E --> F[Extract New Token]
    F --> G[Resume]
```

**Mitigation**:
- Implement 401 error detection in API service
- Clear expired token from storage
- Show clear message: "Please refresh TrainingPeaks tab"
- Add "Retry Authentication" button
- Log token timestamp for debugging

**Implementation**:
```typescript
// In apiService.ts
async function handleApiError(error: ApiError) {
  if (error.status === 401) {
    await authService.clearToken();
    throw new AuthenticationError('Token expired. Please refresh TrainingPeaks.');
  }
}
```

**Risk 2: TrainingPeaks API Changes**

**Mitigation**:
- Use Zod validation to detect schema changes
- Implement API version detection
- Add error reporting for validation failures
- Monitor for unexpected API responses
- Quick patch release process

**Implementation**:
```typescript
// In schemas/library.schema.ts
const LibrarySchema = z.object({
  id: z.number(),
  name: z.string(),
  owner: z.string(),
  itemCount: z.number().optional() // Optional for forward compatibility
}).passthrough(); // Allow unknown fields
```

**Risk 3: CORS/CSP Restrictions**

**Mitigation**:
- Use background service worker for API calls
- Declare proper host permissions
- Test CORS thoroughly in development
- Use correct request headers
- Fallback to direct fetch if needed

**Manifest Configuration**:
```json
{
  "host_permissions": [
    "https://tpapi.trainingpeaks.com/*",
    "https://app.trainingpeaks.com/*"
  ]
}
```

### Medium Risks

**Risk 4: Race Conditions in Token Extraction**

**Mitigation**:
- Implement retry mechanism with exponential backoff
- Show loading state while waiting for token
- Add manual "Retry Authentication" button
- Store token persistently
- Background token refresh

**Risk 5: Large Library Performance**

**Mitigation**:
- Implement virtual scrolling for long lists
- Lazy load library content
- Paginate library items
- Cache library metadata
- Performance monitoring

---

## Testing Strategy

### Test Pyramid

```mermaid
graph TB
    subgraph "Test Pyramid"
        E2E[E2E Tests<br/>10 scenarios<br/>Critical paths]
        Integration[Integration Tests<br/>20 scenarios<br/>API + State]
        Unit[Unit Tests<br/>50+ tests<br/>Services + Utils]
    end

    Unit --> Integration
    Integration --> E2E
```

### Unit Tests (Vitest)

**Coverage Goal**: >90% for services and utilities

**Test Categories**:
1. Service tests (authService, storageService, apiService)
2. Utility tests (validators, helpers)
3. Schema validation tests
4. Store tests (Zustand)

**Example Test Structure**:
```typescript
describe('authService', () => {
  beforeEach(() => {
    // Clear storage before each test
  });

  describe('setToken', () => {
    test('stores token correctly', async () => {
      await authService.setToken('test-token');
      const token = await authService.getToken();
      expect(token).toBe('test-token');
    });

    test('updates authentication state', async () => {
      await authService.setToken('test-token');
      const isAuth = await authService.isAuthenticated();
      expect(isAuth).toBe(true);
    });
  });
});
```

### Component Tests (React Testing Library)

**Coverage Goal**: >80% for components

**Test Categories**:
1. Component rendering
2. User interactions
3. Loading states
4. Error states
5. Conditional rendering

**Example Test Structure**:
```typescript
describe('LibraryList', () => {
  test('displays libraries correctly', () => {
    const libraries = [
      { id: 1, name: 'My Library', owner: 'John' }
    ];
    render(<LibraryList libraries={libraries} />);
    expect(screen.getByText('My Library')).toBeInTheDocument();
  });

  test('shows loading skeleton when loading', () => {
    render(<LibraryList libraries={[]} isLoading={true} />);
    expect(screen.getByTestId('loading-skeleton')).toBeInTheDocument();
  });
});
```

### E2E Tests (Playwright)

**Coverage Goal**: All critical user paths

**Test Scenarios**:
1. Complete authenticated workflow
2. Unauthenticated user experience
3. Token expiration handling
4. API error recovery
5. UI interactions

**Example Test Structure**:
```typescript
test('authenticated user can view libraries', async ({ page, context }) => {
  // 1. Navigate to TrainingPeaks
  await page.goto('https://app.trainingpeaks.com');

  // 2. Wait for authentication
  await page.waitForSelector('[data-testid="user-menu"]');

  // 3. Open extension popup
  const popup = await openExtensionPopup(context);

  // 4. Verify auth status
  await expect(popup.locator('[data-testid="auth-status"]'))
    .toContainText('Authenticated');

  // 5. Wait for libraries
  await popup.waitForSelector('[data-testid="library-list"]');

  // 6. Verify libraries displayed
  const libraryCount = await popup.locator('[data-testid="library-card"]').count();
  expect(libraryCount).toBeGreaterThan(0);
});
```

### CI/CD Testing

**GitHub Actions Workflow**:
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm run test:unit -- --coverage
      - run: npm run test:components -- --coverage
      - run: npm run build

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
```

---

## Success Criteria

### Functional Requirements

- [ ] Extension detects TrainingPeaks authentication status
- [ ] Extension extracts bearer token from authenticated session
- [ ] Extension displays list of exercise libraries
- [ ] Extension shows library owner information
- [ ] Extension handles unauthenticated state gracefully
- [ ] Extension displays loading states during API calls
- [ ] Extension shows error messages for API failures
- [ ] Extension retries failed requests automatically

### Non-Functional Requirements

- [ ] Bundle size <2MB
- [ ] Extension load time <500ms
- [ ] Popup open time <200ms
- [ ] API calls complete <2 seconds
- [ ] Code coverage >80%
- [ ] TypeScript strict mode enabled
- [ ] All ESLint rules passing
- [ ] Accessibility score >90

### Quality Gates

- [ ] All unit tests passing (>50 tests)
- [ ] All component tests passing (>15 tests)
- [ ] All E2E tests passing (>10 scenarios)
- [ ] No TypeScript errors
- [ ] No ESLint errors
- [ ] Code coverage >80%
- [ ] Bundle analysis shows no unnecessary dependencies
- [ ] Chrome Web Store review approved

### User Acceptance

- [ ] Non-technical user can install extension
- [ ] User can view libraries without configuration
- [ ] Error messages are clear and actionable
- [ ] Extension works in Chrome, Edge, and Brave
- [ ] Documentation is clear and complete

---

## Implementation Timeline

### Week-by-Week Breakdown

```mermaid
gantt
    title Implementation Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1
    Project Foundation           :p1, 2026-02-20, 7d
    section Phase 2
    Authentication System        :p2, after p1, 7d
    section Phase 3
    API Integration             :p3, after p2, 7d
    section Phase 4
    UI Development              :p4, after p3, 7d
    section Phase 5
    Testing Infrastructure      :p5, after p4, 7d
    section Phase 6
    Distribution & Docs         :p6, after p5, 7d
```

**Estimated Completion**: 6 weeks from start date

### Daily Commitment

Assuming 4-6 hours of focused development per day:
- Week 1-2: Foundation + Auth (12 hours/week)
- Week 3-4: API + UI (15 hours/week)
- Week 5: Testing (20 hours/week - critical phase)
- Week 6: Distribution + Docs (10 hours/week)

**Total Estimated Hours**: 80-100 hours

### Milestones

1. **Week 1**: Extension loads and displays "Hello World" popup
2. **Week 2**: Authentication working, token extracted and stored
3. **Week 3**: API integration complete, data fetching works
4. **Week 4**: UI complete, libraries display beautifully
5. **Week 5**: All tests passing, >80% coverage achieved
6. **Week 6**: Chrome Web Store listing live, v1.0 released

---

## Next Steps

1. **Review and Approve**: Review this implementation plan
2. **Create Sub-Issues**: GitHub sub-issues will be created for each sub-task
3. **Begin Phase 1**: Start with project foundation
4. **Daily Standups**: Track progress against plan
5. **Weekly Reviews**: Assess progress and adjust if needed

---

## References

- [Parent Issue #1](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/1)
- [Architecture Document](Issue-1-TrainingPeaks-Plugin-Architecture)
- [Chrome Extension Documentation](https://developer.chrome.com/docs/extensions/)
- [Vite Documentation](https://vitejs.dev/)
- [React Query Documentation](https://tanstack.com/query/latest)

---

**Document Version**: 1.0
**Last Updated**: 2026-02-20
**Status**: Ready for Implementation
