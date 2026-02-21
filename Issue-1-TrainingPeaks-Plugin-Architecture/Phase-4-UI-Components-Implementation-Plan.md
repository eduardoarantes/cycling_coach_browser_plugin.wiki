# Phase 4: UI Components - Implementation Plan

**Parent Issue**: [#1 - Create TrainingPeaks browser plugin for workout library access](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/1)
**Parent Architecture**: [Issue-1-TrainingPeaks-Plugin-Architecture](../Issue-1-TrainingPeaks-Plugin-Architecture)
**Previous Phase**: [Phase 3: API Integration](../Phase-3-API-Integration-Implementation-Plan)
**Main Implementation Plan**: [Implementation-Plan](../Implementation-Plan)
**Phase**: 4 - UI Components
**Version**: 1.0
**Date**: 2026-02-21
**Status**: Ready for Implementation

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Current Project State](#current-project-state)
- [Phase 4 Overview](#phase-4-overview)
- [Architecture Overview](#architecture-overview)
- [Implementation Strategy](#implementation-strategy)
- [Sub-Task Breakdown](#sub-task-breakdown)
- [Component Specifications](#component-specifications)
- [Testing Strategy](#testing-strategy)
- [Risk Assessment](#risk-assessment)
- [Success Criteria](#success-criteria)

---

## Executive Summary

Phase 4 implements the user interface components that transform the TrainingPeaks API data into an intuitive, responsive UI within the Chrome extension popup. This phase builds upon the completed API integration (Phase 3) and delivers the first functional user experience.

### What This Phase Delivers

1. **Updated App.tsx**: Integration of all React Query hooks with proper state management
2. **LibraryList Component**: Grid/list view of all user libraries with search and filtering
3. **LibraryCard Component**: Individual library cards with owner info and item count
4. **LibraryDetails Component**: Detailed view of workouts within a selected library
5. **WorkoutCard Component**: Individual workout display with key metrics
6. **Navigation System**: Seamless transitions between library list and library details
7. **Loading States**: Professional loading skeletons and spinners
8. **Error Handling**: User-friendly error messages with retry functionality
9. **Empty States**: Helpful messages when no data is available
10. **Comprehensive Tests**: React Testing Library tests for all components (>80% coverage)

### Key Design Decisions

**Component Architecture**: Following atomic design principles (atoms → molecules → organisms) for maximum reusability and maintainability.

**State Management**: Local UI state (selected library, navigation) managed with React's `useState`, server state (libraries, workouts) managed by React Query hooks.

**Responsive Design**: All components optimized for the fixed 384px popup width with proper overflow handling.

**Accessibility First**: Semantic HTML, ARIA labels, keyboard navigation, and screen reader support throughout.

**Performance**: Virtualized lists for large libraries, memoized components to prevent unnecessary re-renders.

---

## Current Project State

### Completed (Phases 1-3)

**Phase 1: Foundation**
- ✅ Vite + TypeScript + React setup
- ✅ Chrome Extension Manifest V3 configured
- ✅ Tailwind CSS 4.2.0 with modern PostCSS
- ✅ Development tooling (ESLint, Prettier, Husky)
- ✅ Testing infrastructure (Vitest 4.0.18, Playwright 1.58.2)

**Phase 2: Authentication**
- ✅ Content script token interception (MAIN world)
- ✅ Background service worker with message handler
- ✅ Storage service with Zod validation
- ✅ Auth service with 24-hour token expiration
- ✅ Zustand auth store
- ✅ AuthStatus component (complete with loading/error/success states)
- ✅ 22 unit tests with 100% coverage

**Phase 3: API Integration**
- ✅ TypeScript types for TrainingPeaks API (`api.types.ts`)
- ✅ Zod schemas for runtime validation (`user.schema.ts`, `library.schema.ts`)
- ✅ API service layer in background worker (`trainingPeaks.ts`)
- ✅ React Query configuration (`queryClient.ts`)
- ✅ Custom hooks: `useUser`, `useLibraries`, `useLibraryItems`
- ✅ Extended message protocol for API communication
- ✅ Comprehensive unit tests with >90% coverage

### Current App.tsx State

```tsx
// src/popup/App.tsx (current)
import type { ReactElement } from 'react';
import { AuthStatus } from './components/AuthStatus';

function App(): ReactElement {
  return (
    <div className="w-96 min-h-96 p-4 bg-gray-50">
      <div className="mb-4">
        <h1 className="text-xl font-bold text-gray-800">TrainingPeaks</h1>
        <p className="text-sm text-gray-600">Workout Library Access</p>
      </div>

      <AuthStatus />

      <div className="mt-4 p-4 bg-white rounded-lg border border-gray-200">
        <p className="text-sm text-gray-600">
          Your workout libraries will appear here once authenticated.
        </p>
      </div>
    </div>
  );
}

export default App;
```

### Available Resources

**Custom Hooks (Phase 3)**:
```typescript
// Available for immediate use
useUser(): UseQueryResult<UserProfile, Error>
useLibraries(): UseQueryResult<Library[], Error>
useLibraryItems(libraryId: number): UseQueryResult<LibraryItem[], Error>
```

**Type Definitions**:
```typescript
// src/types/api.types.ts
interface Library {
  exerciseLibraryId: number;
  libraryName: string;
  ownerId: number;
  ownerName: string;
  imageUrl: string | null;
  isDefaultContent: boolean;
}

interface LibraryItem {
  exerciseLibraryId: number;
  exerciseLibraryItemId: number;
  exerciseLibraryItemType: string;
  itemName: string;
  workoutTypeId: number;
  totalTimePlanned: number;
  tssPlanned: number | null;
  description: string | null;
  coachComments: string | null;
  // ... more fields
}

interface UserProfile {
  userId: number;
  email: string;
  firstName: string;
  lastName: string;
  timeZone: string;
}
```

**Existing Components**:
- `AuthStatus.tsx` - Authentication status display (complete)

---

## Phase 4 Overview

### Goals

1. Transform the placeholder UI into a functional library browser
2. Display all user libraries in an intuitive grid/list layout
3. Enable navigation from library list to library details
4. Show workout details with key training metrics
5. Provide excellent loading, error, and empty states
6. Ensure accessibility and keyboard navigation
7. Achieve >80% component test coverage

### Non-Goals (Deferred to Future Phases)

- ❌ Workout editing or creation
- ❌ Drag-and-drop workout scheduling
- ❌ Advanced filtering/sorting (basic only)
- ❌ Dark mode toggle
- ❌ Settings page
- ❌ Multi-language support

### Dependencies

**Requires Completed**:
- Phase 3.1: TypeScript Types & Zod Schemas ✅
- Phase 3.2: API Service Layer ✅
- Phase 3.3: React Query Configuration ✅
- Phase 3.4: Custom Query Hooks ✅

**Enables Future**:
- Phase 5: Testing Infrastructure (E2E tests)
- Phase 6: Distribution & Documentation

---

## Architecture Overview

### Component Hierarchy

```
App (updated)
├── AuthStatus (existing)
├── UserInfo (new - displays user profile)
├── LibraryList (new - container)
│   ├── SearchBar (new - filter libraries)
│   ├── LibraryGrid (new - layout wrapper)
│   │   └── LibraryCard[] (new - individual library)
│   └── EmptyLibraries (new - empty state)
└── LibraryDetails (new - selected library view)
    ├── LibraryHeader (new - back button + title)
    ├── WorkoutGrid (new - layout wrapper)
    │   └── WorkoutCard[] (new - individual workout)
    └── EmptyWorkouts (new - empty state)
```

### Component Flow Diagram

```mermaid
graph TD
    A[App] --> B[AuthStatus]
    A --> C{Authenticated?}
    C -->|Yes| D[UserInfo]
    C -->|Yes| E{Library Selected?}
    C -->|No| F[Login Prompt]
    E -->|No| G[LibraryList]
    E -->|Yes| H[LibraryDetails]

    G --> I[SearchBar]
    G --> J[LibraryGrid]
    J --> K[LibraryCard 1]
    J --> L[LibraryCard 2]
    J --> M[LibraryCard N]

    H --> N[LibraryHeader]
    H --> O[WorkoutGrid]
    O --> P[WorkoutCard 1]
    O --> Q[WorkoutCard 2]
    O --> R[WorkoutCard N]

    K -->|Click| E
    L -->|Click| E
    M -->|Click| E
    N -->|Back| E
```

### Data Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant ReactQuery
    participant Background
    participant API

    User->>App: Opens extension
    App->>ReactQuery: useLibraries()
    ReactQuery->>Background: GET_LIBRARIES message
    Background->>API: GET /exerciselibrary/v2/libraries
    API-->>Background: Library[]
    Background-->>ReactQuery: ApiResponse<Library[]>
    ReactQuery-->>App: { data: Library[], isLoading: false }
    App->>User: Displays LibraryList

    User->>App: Clicks LibraryCard
    App->>App: setState({ selectedLibraryId: 123 })
    App->>ReactQuery: useLibraryItems(123)
    ReactQuery->>Background: GET_LIBRARY_ITEMS message
    Background->>API: GET /libraries/123/items
    API-->>Background: LibraryItem[]
    Background-->>ReactQuery: ApiResponse<LibraryItem[]>
    ReactQuery-->>App: { data: LibraryItem[], isLoading: false }
    App->>User: Displays LibraryDetails
```

### State Management Strategy

**Server State (React Query)**:
- User profile data (`useUser`)
- Libraries list (`useLibraries`)
- Library items/workouts (`useLibraryItems`)

**Local UI State (useState)**:
- Selected library ID
- Search query
- Navigation state (list view vs. details view)
- Expanded workout cards (accordion behavior)

**No Global Client State Needed**: Phase 4 UI is simple enough that prop drilling and local state suffice. Zustand remains only for authentication state.

---

## Implementation Strategy

### Development Approach

**Test-Driven Development (TDD)**:
1. Write component tests first (React Testing Library)
2. Implement component to pass tests
3. Refine styling and interactions
4. Verify accessibility with @axe-core/react

**Incremental Delivery**:
1. Start with static components (no data)
2. Add React Query integration
3. Implement loading states
4. Add error handling
5. Implement empty states
6. Polish interactions and animations

### Component Build Order

**Phase 4.1: Foundation Components** (2-3 hours)
- Update App.tsx with navigation state
- Create UserInfo component
- Create EmptyState component (reusable)
- Create LoadingSpinner component (reusable)

**Phase 4.2: Library List** (3-4 hours)
- Create LibraryCard component
- Create LibraryGrid layout component
- Create SearchBar component
- Create LibraryList container component
- Integrate with `useLibraries()` hook

**Phase 4.3: Library Details** (3-4 hours)
- Create WorkoutCard component
- Create WorkoutGrid layout component
- Create LibraryHeader component
- Create LibraryDetails container component
- Integrate with `useLibraryItems()` hook

**Phase 4.4: Error & Loading States** (2 hours)
- Create ErrorMessage component
- Add loading skeletons to all components
- Implement retry functionality
- Add optimistic updates

**Phase 4.5: Final Integration** (2 hours)
- Polish navigation transitions
- Add keyboard shortcuts
- Verify accessibility
- Performance optimization
- Cross-browser testing (Chrome, Edge, Brave)

**Total Estimated Time**: 12-15 hours

---

## Sub-Task Breakdown

### Sub-Task 4.1: App.tsx Update & Foundation Components

**Estimated Time**: 2-3 hours

**Objective**: Update App.tsx to manage navigation state and create reusable foundation components.

**Tasks**:
- [ ] Update App.tsx with navigation state (`useState`)
- [ ] Integrate `useUser()` hook
- [ ] Create conditional rendering logic (list vs. details view)
- [ ] Create `UserInfo` component to display user profile
- [ ] Create `EmptyState` component (reusable for all empty scenarios)
- [ ] Create `LoadingSpinner` component (reusable for all loading states)
- [ ] Write component tests for UserInfo, EmptyState, LoadingSpinner
- [ ] Verify TypeScript compilation

**Files to Create**:
- `src/popup/components/UserInfo.tsx`
- `src/popup/components/EmptyState.tsx`
- `src/popup/components/LoadingSpinner.tsx`
- `tests/unit/components/UserInfo.test.tsx`
- `tests/unit/components/EmptyState.test.tsx`
- `tests/unit/components/LoadingSpinner.test.tsx`

**Files to Update**:
- `src/popup/App.tsx`

**Acceptance Criteria**:
- [ ] App.tsx manages `selectedLibraryId` state
- [ ] User profile displays when authenticated
- [ ] EmptyState component accepts custom message and icon
- [ ] LoadingSpinner component has size variants (sm, md, lg)
- [ ] All components are accessible (ARIA labels)
- [ ] Tests achieve >80% coverage
- [ ] No TypeScript errors
- [ ] No ESLint warnings

---

### Sub-Task 4.2: LibraryList Components

**Estimated Time**: 3-4 hours

**Objective**: Create components to display the list of TrainingPeaks libraries.

**Tasks**:
- [ ] Create `LibraryCard` component
  - Display library name, owner, item count
  - Click handler to select library
  - Hover effects with Tailwind
- [ ] Create `LibraryGrid` layout component
  - Responsive grid (1-2 columns based on content)
  - Proper spacing and alignment
- [ ] Create `SearchBar` component
  - Filter libraries by name or owner
  - Debounced input for performance
- [ ] Create `LibraryList` container component
  - Integrate `useLibraries()` hook
  - Handle loading, error, empty states
  - Implement search filtering
- [ ] Write component tests for all components
- [ ] Verify accessibility (keyboard navigation)

**Files to Create**:
- `src/popup/components/LibraryCard.tsx`
- `src/popup/components/LibraryGrid.tsx`
- `src/popup/components/SearchBar.tsx`
- `src/popup/components/LibraryList.tsx`
- `tests/unit/components/LibraryCard.test.tsx`
- `tests/unit/components/LibraryGrid.test.tsx`
- `tests/unit/components/SearchBar.test.tsx`
- `tests/unit/components/LibraryList.test.tsx`

**Acceptance Criteria**:
- [ ] Libraries display in grid layout
- [ ] Library card shows name, owner, item count badge
- [ ] Clicking library card navigates to details
- [ ] Search bar filters libraries in real-time
- [ ] Loading skeleton displays while fetching
- [ ] Error state shows retry button
- [ ] Empty state shows helpful message
- [ ] Keyboard navigation works (Tab, Enter)
- [ ] Tests achieve >80% coverage
- [ ] No TypeScript errors

---

### Sub-Task 4.3: LibraryDetails Components

**Estimated Time**: 3-4 hours

**Objective**: Create components to display workouts within a selected library.

**Tasks**:
- [ ] Create `WorkoutCard` component
  - Display workout name, type, duration, TSS
  - Show description (truncated with expand option)
  - Coach comments section
- [ ] Create `WorkoutGrid` layout component
  - List layout (stacked cards)
  - Proper spacing for readability
- [ ] Create `LibraryHeader` component
  - Back button to return to library list
  - Library name display
  - Workout count badge
- [ ] Create `LibraryDetails` container component
  - Integrate `useLibraryItems()` hook
  - Handle loading, error, empty states
  - Conditional rendering based on selectedLibraryId
- [ ] Write component tests for all components
- [ ] Verify accessibility

**Files to Create**:
- `src/popup/components/WorkoutCard.tsx`
- `src/popup/components/WorkoutGrid.tsx`
- `src/popup/components/LibraryHeader.tsx`
- `src/popup/components/LibraryDetails.tsx`
- `tests/unit/components/WorkoutCard.test.tsx`
- `tests/unit/components/WorkoutGrid.test.tsx`
- `tests/unit/components/LibraryHeader.test.tsx`
- `tests/unit/components/LibraryDetails.test.tsx`

**Acceptance Criteria**:
- [ ] Workouts display in list layout
- [ ] Workout card shows name, type, duration, metrics
- [ ] Description expands on click (if truncated)
- [ ] Back button returns to library list
- [ ] Loading skeleton displays while fetching
- [ ] Error state shows retry button
- [ ] Empty state shows helpful message
- [ ] Keyboard navigation works
- [ ] Tests achieve >80% coverage
- [ ] No TypeScript errors

---

### Sub-Task 4.4: Error Handling & Loading States

**Estimated Time**: 2 hours

**Objective**: Implement comprehensive error handling and polished loading states.

**Tasks**:
- [ ] Create `ErrorMessage` component
  - Display error message
  - Retry button
  - Close/dismiss option
- [ ] Add loading skeletons to all components
  - LibraryCardSkeleton
  - WorkoutCardSkeleton
  - Use Tailwind animate-pulse
- [ ] Implement retry functionality
  - Use React Query's `refetch()` function
  - Show loading state during retry
- [ ] Add optimistic updates for future mutations
  - Prepare infrastructure (not used in Phase 4)
- [ ] Write tests for error scenarios
- [ ] Test loading states manually

**Files to Create**:
- `src/popup/components/ErrorMessage.tsx`
- `src/popup/components/LibraryCardSkeleton.tsx`
- `src/popup/components/WorkoutCardSkeleton.tsx`
- `tests/unit/components/ErrorMessage.test.tsx`

**Files to Update**:
- `src/popup/components/LibraryList.tsx` (add skeleton)
- `src/popup/components/LibraryDetails.tsx` (add skeleton)

**Acceptance Criteria**:
- [ ] Error messages are user-friendly
- [ ] Retry button works correctly
- [ ] Loading skeletons match component layout
- [ ] Smooth transitions between states
- [ ] No flickering during state changes
- [ ] Tests cover error edge cases
- [ ] Accessibility maintained in all states

---

### Sub-Task 4.5: Final Integration & Polish

**Estimated Time**: 2 hours

**Objective**: Polish the UI, verify accessibility, and optimize performance.

**Tasks**:
- [ ] Add smooth transitions for navigation
  - Fade-in/fade-out between views
  - Slide animations (optional)
- [ ] Implement keyboard shortcuts
  - `Esc` to go back from details
  - `Enter` to select library
  - Arrow keys for navigation
- [ ] Verify accessibility with @axe-core/react
  - Run automated accessibility audit
  - Fix any violations
  - Test with screen reader (VoiceOver)
- [ ] Performance optimization
  - Memoize components with React.memo
  - Use useMemo for expensive computations
  - Verify no unnecessary re-renders
- [ ] Cross-browser testing
  - Chrome (primary)
  - Edge (Chromium)
  - Brave (Chromium)
- [ ] Final manual testing checklist

**Files to Update**:
- `src/popup/App.tsx` (transitions)
- `src/popup/components/LibraryList.tsx` (keyboard shortcuts)
- `src/popup/components/LibraryDetails.tsx` (keyboard shortcuts)

**Acceptance Criteria**:
- [ ] Transitions are smooth and not jarring
- [ ] Keyboard shortcuts work consistently
- [ ] Zero accessibility violations
- [ ] No performance issues with 50+ libraries
- [ ] Works on Chrome, Edge, Brave
- [ ] All manual tests pass
- [ ] User experience is polished and professional

---

## Component Specifications

### 1. App.tsx (Updated)

**Purpose**: Main application container with navigation state management.

**State**:
```typescript
const [selectedLibraryId, setSelectedLibraryId] = useState<number | null>(null);
```

**Hooks**:
```typescript
const { data: user, isLoading: userLoading } = useUser();
const { isAuthenticated } = useAuth();
```

**Render Logic**:
```typescript
if (!isAuthenticated) {
  return <LoginPrompt />;
}

if (selectedLibraryId !== null) {
  return (
    <LibraryDetails
      libraryId={selectedLibraryId}
      onBack={() => setSelectedLibraryId(null)}
    />
  );
}

return (
  <>
    <UserInfo user={user} isLoading={userLoading} />
    <LibraryList onSelectLibrary={setSelectedLibraryId} />
  </>
);
```

**Props**: None (root component)

**Styling**:
- Container: `w-96 min-h-96 p-4 bg-gray-50`
- Responsive overflow handling

---

### 2. UserInfo Component

**Purpose**: Display authenticated user profile information.

**Props**:
```typescript
interface UserInfoProps {
  user: UserProfile | undefined;
  isLoading: boolean;
}
```

**Rendering**:
```tsx
{isLoading ? (
  <UserInfoSkeleton />
) : user ? (
  <div className="mb-4 p-3 bg-white rounded-lg border border-gray-200">
    <p className="text-sm font-medium text-gray-900">
      {user.firstName} {user.lastName}
    </p>
    <p className="text-xs text-gray-500">{user.email}</p>
  </div>
) : null}
```

**Styling**: Compact card, consistent with AuthStatus component

---

### 3. EmptyState Component

**Purpose**: Reusable empty state display with icon and message.

**Props**:
```typescript
interface EmptyStateProps {
  icon?: ReactNode;
  title: string;
  message: string;
  action?: {
    label: string;
    onClick: () => void;
  };
}
```

**Usage**:
```tsx
<EmptyState
  icon={<LibraryIcon />}
  title="No Libraries Found"
  message="You don't have any workout libraries yet."
  action={{
    label: "Learn More",
    onClick: () => window.open('https://trainingpeaks.com/libraries')
  }}
/>
```

**Styling**:
- Centered layout
- Muted colors (gray-400)
- Optional action button

---

### 4. LoadingSpinner Component

**Purpose**: Reusable loading spinner with size variants.

**Props**:
```typescript
interface LoadingSpinnerProps {
  size?: 'sm' | 'md' | 'lg';
  className?: string;
}
```

**Implementation**:
```tsx
const sizeClasses = {
  sm: 'w-4 h-4',
  md: 'w-8 h-8',
  lg: 'w-12 h-12',
};

<div className={`border-2 border-gray-300 border-t-blue-500 rounded-full animate-spin ${sizeClasses[size]}`} />
```

---

### 5. LibraryCard Component

**Purpose**: Individual library card with click interaction.

**Props**:
```typescript
interface LibraryCardProps {
  library: Library;
  onClick: (libraryId: number) => void;
}
```

**Rendering**:
```tsx
<button
  onClick={() => onClick(library.exerciseLibraryId)}
  className="w-full p-4 bg-white rounded-lg border border-gray-200 hover:border-blue-400 hover:shadow-md transition-all text-left"
>
  <h3 className="text-base font-semibold text-gray-900 truncate">
    {library.libraryName}
  </h3>
  <p className="text-sm text-gray-600 mt-1">
    by {library.ownerName}
  </p>
  {library.itemCount !== undefined && (
    <span className="inline-block mt-2 px-2 py-1 bg-blue-100 text-blue-700 text-xs rounded-full">
      {library.itemCount} workouts
    </span>
  )}
</button>
```

**Interactions**:
- Hover: Border color change, shadow elevation
- Click: Calls `onClick` with library ID
- Keyboard: Focusable, activates on Enter

---

### 6. LibraryGrid Component

**Purpose**: Layout wrapper for library cards.

**Props**:
```typescript
interface LibraryGridProps {
  children: ReactNode;
}
```

**Styling**:
```tsx
<div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
  {children}
</div>
```

---

### 7. SearchBar Component

**Purpose**: Filter libraries by name or owner.

**Props**:
```typescript
interface SearchBarProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
}
```

**Implementation**:
```tsx
const [localValue, setLocalValue] = useState(value);

// Debounce onChange
useEffect(() => {
  const timer = setTimeout(() => {
    onChange(localValue);
  }, 300);
  return () => clearTimeout(timer);
}, [localValue, onChange]);

<input
  type="text"
  value={localValue}
  onChange={(e) => setLocalValue(e.target.value)}
  placeholder={placeholder || "Search libraries..."}
  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
/>
```

---

### 8. LibraryList Component

**Purpose**: Container for library display with search and filtering.

**Props**:
```typescript
interface LibraryListProps {
  onSelectLibrary: (libraryId: number) => void;
}
```

**State**:
```typescript
const [searchQuery, setSearchQuery] = useState('');
```

**Hooks**:
```typescript
const { data: libraries, isLoading, error, refetch } = useLibraries();
```

**Filtering Logic**:
```typescript
const filteredLibraries = useMemo(() => {
  if (!libraries) return [];
  if (!searchQuery) return libraries;

  const query = searchQuery.toLowerCase();
  return libraries.filter(
    (lib) =>
      lib.libraryName.toLowerCase().includes(query) ||
      lib.ownerName.toLowerCase().includes(query)
  );
}, [libraries, searchQuery]);
```

**Rendering**:
```tsx
{isLoading ? (
  <LibraryGridSkeleton />
) : error ? (
  <ErrorMessage error={error} onRetry={refetch} />
) : filteredLibraries.length === 0 ? (
  <EmptyState title="No Libraries Found" message="..." />
) : (
  <>
    <SearchBar value={searchQuery} onChange={setSearchQuery} />
    <LibraryGrid>
      {filteredLibraries.map((lib) => (
        <LibraryCard
          key={lib.exerciseLibraryId}
          library={lib}
          onClick={onSelectLibrary}
        />
      ))}
    </LibraryGrid>
  </>
)}
```

---

### 9. WorkoutCard Component

**Purpose**: Display individual workout with metrics.

**Props**:
```typescript
interface WorkoutCardProps {
  workout: LibraryItem;
}
```

**State**:
```typescript
const [expanded, setExpanded] = useState(false);
```

**Rendering**:
```tsx
<div className="p-4 bg-white rounded-lg border border-gray-200">
  <div className="flex justify-between items-start">
    <div className="flex-1">
      <h4 className="text-base font-semibold text-gray-900">
        {workout.itemName}
      </h4>
      <p className="text-sm text-gray-600 mt-1">
        {formatDuration(workout.totalTimePlanned)}
      </p>
    </div>
    {workout.tssPlanned !== null && (
      <span className="px-2 py-1 bg-orange-100 text-orange-700 text-xs rounded-full">
        TSS {workout.tssPlanned}
      </span>
    )}
  </div>

  {workout.description && (
    <div className="mt-3">
      <p className={`text-sm text-gray-700 ${expanded ? '' : 'line-clamp-2'}`}>
        {workout.description}
      </p>
      {workout.description.length > 100 && (
        <button
          onClick={() => setExpanded(!expanded)}
          className="text-sm text-blue-600 hover:underline mt-1"
        >
          {expanded ? 'Show less' : 'Show more'}
        </button>
      )}
    </div>
  )}

  {workout.coachComments && (
    <div className="mt-2 p-2 bg-gray-50 rounded">
      <p className="text-xs text-gray-600 italic">
        Coach: {workout.coachComments}
      </p>
    </div>
  )}
</div>
```

**Helpers**:
```typescript
function formatDuration(seconds: number): string {
  const hours = Math.floor(seconds / 3600);
  const minutes = Math.floor((seconds % 3600) / 60);
  return `${hours}h ${minutes}m`;
}
```

---

### 10. WorkoutGrid Component

**Purpose**: Layout wrapper for workout cards.

**Props**:
```typescript
interface WorkoutGridProps {
  children: ReactNode;
}
```

**Styling**:
```tsx
<div className="space-y-4">
  {children}
</div>
```

---

### 11. LibraryHeader Component

**Purpose**: Back button and library title.

**Props**:
```typescript
interface LibraryHeaderProps {
  libraryName: string;
  workoutCount: number;
  onBack: () => void;
}
```

**Rendering**:
```tsx
<div className="mb-4 flex items-center space-x-3">
  <button
    onClick={onBack}
    className="p-2 hover:bg-gray-100 rounded-lg transition"
    aria-label="Back to library list"
  >
    <ArrowLeftIcon className="w-5 h-5 text-gray-600" />
  </button>
  <div className="flex-1">
    <h2 className="text-lg font-bold text-gray-900 truncate">
      {libraryName}
    </h2>
    <p className="text-sm text-gray-600">
      {workoutCount} workouts
    </p>
  </div>
</div>
```

---

### 12. LibraryDetails Component

**Purpose**: Container for displaying workouts in a selected library.

**Props**:
```typescript
interface LibraryDetailsProps {
  libraryId: number;
  onBack: () => void;
}
```

**Hooks**:
```typescript
const { data: items, isLoading, error, refetch } = useLibraryItems(libraryId);
const { data: libraries } = useLibraries(); // To get library name
```

**Derived Data**:
```typescript
const library = useMemo(
  () => libraries?.find((lib) => lib.exerciseLibraryId === libraryId),
  [libraries, libraryId]
);
```

**Rendering**:
```tsx
<div className="w-96 min-h-96 p-4 bg-gray-50">
  <LibraryHeader
    libraryName={library?.libraryName || 'Library'}
    workoutCount={items?.length || 0}
    onBack={onBack}
  />

  {isLoading ? (
    <WorkoutGridSkeleton />
  ) : error ? (
    <ErrorMessage error={error} onRetry={refetch} />
  ) : items?.length === 0 ? (
    <EmptyState
      title="No Workouts"
      message="This library doesn't have any workouts yet."
    />
  ) : (
    <WorkoutGrid>
      {items?.map((workout) => (
        <WorkoutCard
          key={workout.exerciseLibraryItemId}
          workout={workout}
        />
      ))}
    </WorkoutGrid>
  )}
</div>
```

---

### 13. ErrorMessage Component

**Purpose**: Display API errors with retry option.

**Props**:
```typescript
interface ErrorMessageProps {
  error: Error;
  onRetry?: () => void;
  onClose?: () => void;
}
```

**Rendering**:
```tsx
<div className="p-4 bg-red-50 rounded-lg border border-red-200">
  <div className="flex items-start justify-between">
    <div className="flex-1">
      <p className="text-sm font-medium text-red-800">
        Failed to Load Data
      </p>
      <p className="mt-1 text-xs text-red-600">
        {error.message}
      </p>
    </div>
    <div className="flex items-center space-x-2">
      {onRetry && (
        <button
          onClick={onRetry}
          className="text-sm text-red-600 hover:text-red-800 font-medium"
        >
          Retry
        </button>
      )}
      {onClose && (
        <button
          onClick={onClose}
          className="text-red-400 hover:text-red-600"
          aria-label="Close"
        >
          ✕
        </button>
      )}
    </div>
  </div>
</div>
```

---

## Testing Strategy

### Unit Testing (React Testing Library)

**Test Coverage Goals**:
- Components: >80% coverage
- Edge cases: Loading, error, empty states
- User interactions: Click, keyboard navigation
- Accessibility: ARIA labels, semantic HTML

**Test Patterns**:

```typescript
// tests/unit/components/LibraryCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { LibraryCard } from '@/popup/components/LibraryCard';
import type { Library } from '@/types/api.types';

describe('LibraryCard', () => {
  const mockLibrary: Library = {
    exerciseLibraryId: 1,
    libraryName: 'Test Library',
    ownerId: 123,
    ownerName: 'John Doe',
    imageUrl: null,
    isDefaultContent: false,
  };

  const mockOnClick = vi.fn();

  it('should display library information', () => {
    render(<LibraryCard library={mockLibrary} onClick={mockOnClick} />);

    expect(screen.getByText('Test Library')).toBeInTheDocument();
    expect(screen.getByText('by John Doe')).toBeInTheDocument();
  });

  it('should call onClick when clicked', () => {
    render(<LibraryCard library={mockLibrary} onClick={mockOnClick} />);

    const card = screen.getByRole('button');
    fireEvent.click(card);

    expect(mockOnClick).toHaveBeenCalledWith(1);
  });

  it('should be keyboard accessible', () => {
    render(<LibraryCard library={mockLibrary} onClick={mockOnClick} />);

    const card = screen.getByRole('button');
    fireEvent.keyDown(card, { key: 'Enter' });

    expect(mockOnClick).toHaveBeenCalledWith(1);
  });
});
```

**Testing React Query Hooks**:

```typescript
// tests/unit/components/LibraryList.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { QueryClientProvider } from '@tanstack/react-query';
import { createTestQueryClient } from '@/tests/setup';
import { LibraryList } from '@/popup/components/LibraryList';

describe('LibraryList', () => {
  it('should display loading state', () => {
    const queryClient = createTestQueryClient();

    render(
      <QueryClientProvider client={queryClient}>
        <LibraryList onSelectLibrary={vi.fn()} />
      </QueryClientProvider>
    );

    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it('should display libraries after loading', async () => {
    // Mock chrome.runtime.sendMessage to return libraries
    chrome.runtime.sendMessage = vi.fn().mockResolvedValue({
      success: true,
      data: [
        {
          exerciseLibraryId: 1,
          libraryName: 'Test Library',
          ownerId: 123,
          ownerName: 'John Doe',
          imageUrl: null,
          isDefaultContent: false,
        },
      ],
    });

    const queryClient = createTestQueryClient();

    render(
      <QueryClientProvider client={queryClient}>
        <LibraryList onSelectLibrary={vi.fn()} />
      </QueryClientProvider>
    );

    await waitFor(() => {
      expect(screen.getByText('Test Library')).toBeInTheDocument();
    });
  });

  it('should display error state on failure', async () => {
    chrome.runtime.sendMessage = vi.fn().mockResolvedValue({
      success: false,
      error: {
        code: 'API_ERROR',
        message: 'Failed to fetch libraries',
      },
    });

    const queryClient = createTestQueryClient();

    render(
      <QueryClientProvider client={queryClient}>
        <LibraryList onSelectLibrary={vi.fn()} />
      </QueryClientProvider>
    );

    await waitFor(() => {
      expect(screen.getByText(/failed to load/i)).toBeInTheDocument();
    });
  });
});
```

### Accessibility Testing

**Automated Audit**:
```typescript
import { axe, toHaveNoViolations } from 'jest-axe';
expect.extend(toHaveNoViolations);

it('should have no accessibility violations', async () => {
  const { container } = render(<LibraryCard library={mockLibrary} onClick={vi.fn()} />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

**Manual Testing Checklist**:
- [ ] Tab navigation works through all interactive elements
- [ ] Enter/Space activates buttons
- [ ] Escape closes modals/returns to previous view
- [ ] Screen reader announces all content correctly (VoiceOver)
- [ ] Focus indicators visible and clear
- [ ] Color contrast meets WCAG AA standards

### Manual Testing

**Test Scenarios**:

1. **Happy Path**:
   - [ ] Open extension → See authentication status
   - [ ] Click library → See workouts
   - [ ] Click back → Return to library list
   - [ ] Search for library → Filtered results appear

2. **Edge Cases**:
   - [ ] No libraries → Empty state displays
   - [ ] Empty library → Empty workouts message
   - [ ] Network error → Error message with retry
   - [ ] Slow network → Loading skeletons appear

3. **Performance**:
   - [ ] 50+ libraries → No lag
   - [ ] Large library (100+ workouts) → Smooth scrolling
   - [ ] Rapid navigation → No race conditions

4. **Cross-Browser**:
   - [ ] Chrome (primary)
   - [ ] Edge (Chromium)
   - [ ] Brave (Chromium)

---

## Risk Assessment

### High-Risk Areas

**Risk 1: React Query Cache Staleness**
- **Impact**: Users see outdated library data
- **Mitigation**: Configured 5-minute stale time, refetch on window focus
- **Fallback**: Manual refresh button in UI

**Risk 2: Large Libraries Performance**
- **Impact**: UI lag with 100+ workouts
- **Mitigation**: Virtualized lists (future), pagination (Phase 5)
- **Fallback**: Limit display to 50 workouts with "Load More" button

**Risk 3: TypeScript Type Mismatches**
- **Impact**: Runtime errors when API response changes
- **Mitigation**: Zod validation catches mismatches at runtime
- **Fallback**: Error boundary to prevent extension crash

### Medium-Risk Areas

**Risk 4: Accessibility Violations**
- **Impact**: Extension unusable for screen reader users
- **Mitigation**: Automated axe audit + manual VoiceOver testing
- **Fallback**: Address violations in Phase 5 if discovered late

**Risk 5: Search Performance**
- **Impact**: Lag when filtering large library lists
- **Mitigation**: Debounced input (300ms), memoized filtering
- **Fallback**: Reduce debounce delay if too slow

### Low-Risk Areas

**Risk 6: CSS Layout Bugs**
- **Impact**: Minor visual glitches
- **Mitigation**: Test in multiple browsers
- **Fallback**: Quick CSS fix in patch release

---

## Success Criteria

### Functional Requirements

- [ ] User can view all their TrainingPeaks libraries
- [ ] User can search/filter libraries by name or owner
- [ ] User can navigate from library list to library details
- [ ] User can view all workouts in a selected library
- [ ] User can read workout descriptions and coach comments
- [ ] User can navigate back from library details to library list
- [ ] Loading states are clear and professional
- [ ] Error states provide actionable feedback
- [ ] Empty states are helpful and not jarring

### Technical Requirements

- [ ] All components use TypeScript with strict mode
- [ ] All components styled with Tailwind CSS (no inline styles)
- [ ] React Query hooks manage all server state
- [ ] Local UI state managed with useState
- [ ] Component tests achieve >80% coverage
- [ ] Zero TypeScript compilation errors
- [ ] Zero ESLint warnings
- [ ] Accessibility audit passes (zero violations)

### User Experience Requirements

- [ ] UI is intuitive without documentation
- [ ] Navigation is smooth and predictable
- [ ] Interactions feel responsive (<100ms perceived latency)
- [ ] Error messages are friendly and actionable
- [ ] Extension popup fits 384px width without horizontal scroll
- [ ] Keyboard navigation works throughout
- [ ] Screen reader can navigate and understand all content

### Performance Requirements

- [ ] Initial library list renders in <500ms
- [ ] Library details load in <1s
- [ ] Search filtering responds in <300ms
- [ ] No UI jank when scrolling
- [ ] Works smoothly with 50+ libraries
- [ ] Works smoothly with 100+ workouts per library

---

## Implementation Checklist

### Before Starting

- [ ] Phase 3 (API Integration) is complete
- [ ] All React Query hooks tested and working
- [ ] TypeScript types and Zod schemas verified
- [ ] Development environment ready (`make dev`)

### During Implementation

- [ ] Follow TDD approach (tests first)
- [ ] Commit after each sub-task completion
- [ ] Run `make check` before each commit
- [ ] Update this plan if deviations occur
- [ ] Document any blockers or challenges

### After Completion

- [ ] All sub-tasks marked complete
- [ ] All tests passing (`make test-unit`)
- [ ] Coverage >80% on components
- [ ] Manual testing checklist complete
- [ ] Accessibility audit passed
- [ ] Cross-browser testing done
- [ ] Update CLAUDE.md with Phase 4 status
- [ ] Create PR for review

---

## Next Phase Preview

**Phase 5: Testing Infrastructure**
- Playwright E2E test setup
- Component tests with React Testing Library
- Integration tests for API layer
- CI/CD pipeline with GitHub Actions
- Code coverage reporting

**Phase 6: Distribution & Documentation**
- Production build optimization
- Chrome Web Store listing
- User documentation
- Developer documentation
- Final QA and release

---

## Appendix: Tailwind CSS Utility Reference

### Common Component Patterns

**Card**:
```css
p-4 bg-white rounded-lg border border-gray-200 hover:shadow-md transition
```

**Button**:
```css
px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition
```

**Input**:
```css
w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent
```

**Badge**:
```css
inline-block px-2 py-1 bg-blue-100 text-blue-700 text-xs rounded-full
```

**Skeleton Loader**:
```css
h-4 bg-gray-200 rounded animate-pulse
```

### Layout Classes

**Container**: `w-96 min-h-96 p-4 bg-gray-50`
**Grid**: `grid grid-cols-1 sm:grid-cols-2 gap-4`
**Stack**: `space-y-4`
**Flex**: `flex items-center justify-between`

---

**Document Version**: 1.0
**Last Updated**: 2026-02-21
**Next Review**: After Phase 4 completion
**Status**: Ready for Implementation
