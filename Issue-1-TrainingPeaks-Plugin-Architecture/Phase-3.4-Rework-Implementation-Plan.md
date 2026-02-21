# Phase 3.4 REWORK: Code Quality & Accessibility Fixes - Implementation Plan

**Parent Issue**: #34 - Phase 3.4: Custom Query Hooks
**Created**: 2026-02-21
**Status**: Ready for Implementation
**Estimated Time**: 2-3 hours

---

## Executive Summary

Phase 3.4 implementation completed successfully with 196 passing tests and >80% coverage. However, the review phase identified **64 ESLint errors** and **3 accessibility violations** that are BLOCKING final approval. This rework plan addresses all critical issues while maintaining test coverage and functionality.

### What Works ✅
- All 196 tests passing
- TypeScript compilation clean
- Production build successful
- Component logic correct
- Test coverage >80%
- Code architecture excellent

### What Needs Fixing 🔧
1. **ESLint Configuration** - Missing globals/types for test environment
2. **Test Imports** - Missing vitest function imports, React import issues
3. **Accessibility** - Missing labels/ARIA attributes (WCAG 2.1 AA violations)
4. **Code Quality** - Unused imports, missing return types

---

## Architecture Overview

### Current State

```mermaid
graph TD
    A[Phase 3.4 Implementation] --> B[196 Tests Passing]
    A --> C[ESLint 64 Errors]
    A --> D[3 Accessibility Issues]
    A --> E[TypeScript Clean]

    C --> F[Test File Globals]
    C --> G[Missing Imports]
    C --> H[Unused Variables]

    D --> I[SearchBar - Missing Label]
    D --> J[LibraryCard - Missing ARIA]
    D --> K[EmptyState - Missing ARIA]
```

### Fix Strategy

```mermaid
sequenceDiagram
    participant ESLint
    participant Tests
    participant A11y
    participant CI

    ESLint->>Tests: Fix Configuration
    Tests->>Tests: Add Missing Imports
    Tests->>Tests: Remove Unused Code
    A11y->>A11y: Add Labels/ARIA
    ESLint->>CI: Verify 0 Errors
    Tests->>CI: Verify All Pass
    A11y->>CI: Verify WCAG 2.1 AA
```

---

## Detailed Issue Analysis

### 1. ESLint Configuration Issues

#### Problem
Test files and Playwright config have undefined globals:
- `global` is not defined (41 occurrences)
- `process` is not defined (7 occurrences)
- `beforeEach` / `afterEach` not defined (4 occurrences)

#### Root Cause
ESLint configuration in `eslint.config.js` lacks:
- Node.js globals for test environment
- Vitest globals configuration
- Playwright globals

#### Solution
Add test-specific ESLint configuration:

```javascript
// eslint.config.js
{
  files: ['tests/**/*.{ts,tsx}', '**/*.test.{ts,tsx}'],
  languageOptions: {
    globals: {
      ...globals.browser,
      ...globals.node,
      ...globals.vitest, // Add vitest globals
    },
  },
  rules: {
    '@typescript-eslint/no-explicit-any': 'warn', // Relax for test mocks
  },
}
```

**Files Affected**:
- `eslint.config.js`
- `playwright.config.ts`
- All test files in `tests/`

---

### 2. Test Import Issues

#### Problem A: Missing Vitest Imports
`beforeEach` and `afterEach` used without import in `SearchBar.test.tsx`:

```typescript
// ❌ Current (line 8, 13)
beforeEach(() => { ... });
afterEach(() => { ... });
```

#### Solution A
```typescript
// ✅ Fix
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
```

#### Problem B: React Not Defined
`LibraryList.test.tsx` line 46 uses React without import:

```typescript
// ❌ Current
const wrapper = ({ children }) => (  // React.ReactNode not typed
  <QueryClientProvider>...</>
);
```

#### Solution B
```typescript
// ✅ Fix
import type { ReactNode } from 'react';

const wrapper = ({ children }: { children: ReactNode }): ReactElement => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
);
```

#### Problem C: Unused Imports
`waitFor` imported but never used in `SearchBar.test.tsx`:

```typescript
// ❌ Current (line 2)
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
```

#### Solution C
```typescript
// ✅ Fix
import { render, screen, fireEvent } from '@testing-library/react';
```

**Files Affected**:
- `tests/unit/components/SearchBar.test.tsx`
- `tests/unit/components/LibraryList.test.tsx`
- `tests/unit/hooks/useUser.test.ts` (unused `queryCache`)

---

### 3. Accessibility Violations (WCAG 2.1 AA)

#### Problem A: SearchBar Missing Label
**Violation**: WCAG 2.1 Level A - 4.1.2 Name, Role, Value

```typescript
// ❌ Current (src/popup/components/SearchBar.tsx)
<input
  type="text"
  value={localValue}
  onChange={(e) => setLocalValue(e.target.value)}
  placeholder={placeholder}
  className="..."
/>
```

**Issue**: Input lacks associated label for screen readers

#### Solution A
```typescript
// ✅ Fix Option 1: aria-label
<input
  type="text"
  value={localValue}
  onChange={(e) => setLocalValue(e.target.value)}
  placeholder={placeholder}
  aria-label="Search libraries"
  className="..."
/>

// ✅ Fix Option 2: <label> element (preferred)
<div>
  <label htmlFor="library-search" className="sr-only">
    Search libraries
  </label>
  <input
    id="library-search"
    type="text"
    value={localValue}
    onChange={(e) => setLocalValue(e.target.value)}
    placeholder={placeholder}
    className="..."
  />
</div>
```

#### Problem B: LibraryCard Missing ARIA Label
**Violation**: WCAG 2.1 Level AA - 2.5.3 Label in Name

```typescript
// ❌ Current (src/popup/components/LibraryCard.tsx)
<button
  onClick={() => onClick(library.exerciseLibraryId)}
  className="..."
>
  <h3>{library.libraryName}</h3>
  <p>by {library.ownerName}</p>
</button>
```

**Issue**: Button lacks descriptive accessible name

#### Solution B
```typescript
// ✅ Fix
<button
  onClick={() => onClick(library.exerciseLibraryId)}
  aria-label={`View ${library.libraryName} library by ${library.ownerName}`}
  className="..."
>
  <h3 className="...">{library.libraryName}</h3>
  <p className="...">by {library.ownerName}</p>
</button>
```

#### Problem C: EmptyState Action Button Missing ARIA
**Violation**: WCAG 2.1 Level AA - Context for actions

```typescript
// ❌ Current (src/popup/components/EmptyState.tsx line 28-33)
{action && (
  <button
    onClick={action.onClick}
    className="..."
  >
    {action.label}
  </button>
)}
```

**Issue**: Button context not clear for assistive technologies

#### Solution C
```typescript
// ✅ Fix
{action && (
  <button
    onClick={action.onClick}
    aria-label={`${action.label} - ${title}`}
    className="..."
  >
    {action.label}
  </button>
)}
```

**Files Affected**:
- `src/popup/components/SearchBar.tsx`
- `src/popup/components/LibraryCard.tsx`
- `src/popup/components/EmptyState.tsx`

---

### 4. TypeScript Return Type Issues

#### Problem
Helper functions missing explicit return types (6 warnings):

```typescript
// ❌ Examples
const wrapper = ({ children }) => ( ... );  // LibraryList.test.tsx:46
const renderSearchBar = () => { ... };      // EmptyState.test.tsx:31
```

#### Solution
```typescript
// ✅ Fix
const wrapper = ({ children }: { children: ReactNode }): ReactElement => ( ... );
const renderSearchBar = (): RenderResult => { ... };
```

**Files Affected**:
- `tests/unit/components/EmptyState.test.tsx`
- `tests/unit/components/LibraryList.test.tsx`
- `tests/unit/hooks/useLibraries.test.ts`
- `tests/unit/hooks/useLibraryItems.test.ts`
- `tests/unit/hooks/useUser.test.ts`

---

### 5. Type Safety Issues (any types)

#### Problem
15 instances of `any` type in test files (mocking):

```typescript
// ❌ Current
global.fetch = vi.fn() as any;
```

#### Solution
Use proper mock types:

```typescript
// ✅ Fix
global.fetch = vi.fn() as unknown as typeof fetch;

// Or create typed mock
type FetchMock = ReturnType<typeof vi.fn<Parameters<typeof fetch>, ReturnType<typeof fetch>>>;
global.fetch = vi.fn() as FetchMock;
```

**Files Affected**:
- `tests/unit/background/api/trainingPeaks.test.ts`
- `tests/unit/background/messageHandler.test.ts`
- `tests/unit/hooks/useLibraryItems.test.ts`

---

## Implementation Sub-Tasks

### Sub-Task 1: ESLint Configuration Fix
**Files**: `eslint.config.js`, `playwright.config.ts`

1. Add test environment configuration to ESLint
2. Include vitest globals
3. Include Node.js globals for test files
4. Relax `@typescript-eslint/no-explicit-any` to `warn` for test files
5. Verify configuration with `npm run lint`

**Acceptance Criteria**:
- 0 "global is not defined" errors
- 0 "process is not defined" errors
- ESLint passes in test files

---

### Sub-Task 2: Test Import Fixes
**Files**: `tests/unit/components/*.test.tsx`, `tests/unit/hooks/*.test.ts`

1. Add `beforeEach`, `afterEach` to vitest imports in `SearchBar.test.tsx`
2. Add React/ReactNode import to `LibraryList.test.tsx`
3. Remove unused `waitFor` from `SearchBar.test.tsx`
4. Remove unused `queryCache` from `useUser.test.ts`
5. Fix all wrapper function types
6. Verify all tests still pass

**Acceptance Criteria**:
- 0 "is not defined" errors
- 0 "defined but never used" errors
- All 196 tests still passing

---

### Sub-Task 3: Accessibility Fixes
**Files**: Component files in `src/popup/components/`

1. **SearchBar.tsx**:
   - Add `aria-label="Search libraries"` to input
   - OR add `<label>` with `htmlFor` and `sr-only` class

2. **LibraryCard.tsx**:
   - Add `aria-label` with full context to button
   - Format: `View {libraryName} library by {ownerName}`

3. **EmptyState.tsx**:
   - Add `aria-label` to action button
   - Format: `{action.label} - {title}`

4. Add Tailwind utility for screen-reader-only content:
   ```css
   .sr-only {
     position: absolute;
     width: 1px;
     height: 1px;
     padding: 0;
     margin: -1px;
     overflow: hidden;
     clip: rect(0, 0, 0, 0);
     white-space: nowrap;
     border-width: 0;
   }
   ```

**Acceptance Criteria**:
- All inputs have accessible labels
- All buttons have descriptive ARIA labels
- WCAG 2.1 Level AA compliance
- Screen reader testing passes

---

### Sub-Task 4: TypeScript Return Types
**Files**: Test helper functions

1. Add return types to all wrapper functions
2. Add return types to all render helper functions
3. Add return types to mock factory functions
4. Verify TypeScript compilation

**Acceptance Criteria**:
- 0 TypeScript warnings
- Explicit return types on all functions
- No `any` types except for complex mocks (with eslint-disable)

---

### Sub-Task 5: Type Safety Improvements
**Files**: Test mock definitions

1. Replace `as any` with proper mock types
2. Create typed mock factories where needed
3. Add eslint-disable comments for unavoidable `any` with justification
4. Document mock types in test setup

**Acceptance Criteria**:
- Minimize `any` usage
- All remaining `any` have justification comments
- ESLint any errors reduced to 0

---

## Testing Strategy

### Unit Tests
- All 196 existing tests must continue passing
- No new tests required for fixes
- Verify accessibility attributes with existing tests

### Manual Testing
1. **Accessibility**:
   - Test with screen reader (VoiceOver on Mac)
   - Verify keyboard navigation
   - Check focus indicators

2. **ESLint**:
   - Run `npm run lint` - expect 0 errors
   - Run `make check` - expect all passing

3. **Build**:
   - Run `npm run build` - expect clean build
   - Load extension in Chrome - verify functionality

---

## Risk Assessment

### Low Risk ✅
- ESLint configuration changes (isolated to config file)
- Import fixes (purely additive/removal)
- TypeScript return types (no runtime changes)

### Medium Risk ⚠️
- Accessibility fixes (DOM changes, but minimal)
  - **Mitigation**: Thorough manual testing with screen reader
  - **Fallback**: ARIA attributes are additive, won't break existing functionality

### No Risk 🟢
- Removing unused imports/variables (no functional impact)

---

## Success Criteria

### Must Have (Blocking)
- [ ] ESLint: 0 errors, 0 warnings
- [ ] TypeScript: Clean compilation
- [ ] Tests: All 196 tests passing
- [ ] Coverage: Maintained at >80%
- [ ] Accessibility: WCAG 2.1 AA compliant
- [ ] Build: Clean production build

### Nice to Have
- [ ] Accessibility: WCAG 2.1 AAA where possible
- [ ] Type safety: 0 `any` types
- [ ] Documentation: Updated with accessibility patterns

---

## Files Summary

### Modified Files (11)
1. `eslint.config.js` - Add test environment config
2. `src/popup/components/SearchBar.tsx` - Add aria-label
3. `src/popup/components/LibraryCard.tsx` - Add aria-label
4. `src/popup/components/EmptyState.tsx` - Add aria-label
5. `tests/unit/components/SearchBar.test.tsx` - Fix imports
6. `tests/unit/components/LibraryList.test.tsx` - Fix React import
7. `tests/unit/components/EmptyState.test.tsx` - Add return type
8. `tests/unit/hooks/useUser.test.ts` - Remove unused variable
9. `tests/unit/hooks/useLibraries.test.ts` - Add return type
10. `tests/unit/hooks/useLibraryItems.test.ts` - Add return type
11. `tests/setup.ts` - Add type annotations

### No New Files
All fixes are modifications to existing files.

---

## Implementation Order

### Phase 1: Configuration (30 min)
1. Fix ESLint configuration
2. Verify linting passes on non-test files
3. Run lint to identify remaining issues

### Phase 2: Test Fixes (45 min)
1. Fix all import issues
2. Add missing return types
3. Remove unused code
4. Verify all tests passing

### Phase 3: Accessibility (45 min)
1. Add ARIA labels to components
2. Add sr-only utility class
3. Manual screen reader testing
4. Verify no visual regressions

### Phase 4: Verification (30 min)
1. Run full test suite
2. Run ESLint with 0 errors
3. Build production bundle
4. Manual testing in Chrome
5. Final review checklist

**Total Estimated Time**: 2.5 - 3 hours

---

## Quality Gates

Before marking COMPLETE:

1. **ESLint**: `npm run lint` - 0 errors, 0 warnings
2. **TypeScript**: `npm run type-check` - 0 errors
3. **Tests**: `npm run test:unit` - 196/196 passing
4. **Coverage**: `npm run coverage` - >80% maintained
5. **Build**: `npm run build` - clean production build
6. **Manual**: Accessibility testing with VoiceOver
7. **GitHub**: All sub-issues closed

---

## References

- **Original Issue**: #34 - Phase 3.4: Custom Query Hooks
- **Review Document**: Phase 3.4 Review (internal)
- **WCAG 2.1 Guidelines**: https://www.w3.org/WAI/WCAG21/quickref/
- **ESLint Vitest Plugin**: https://github.com/veritem/eslint-plugin-vitest
- **React Accessibility**: https://react.dev/learn/accessibility

---

## Notes

- All fixes maintain backward compatibility
- No breaking changes to public APIs
- Test coverage maintained or improved
- Follows project patterns from CLAUDE.md
- Adheres to clean code principles (SOLID, DRY, KISS)

---

**Last Updated**: 2026-02-21
**Plan Status**: Ready for Sub-Issue Creation
**Approved By**: Architecture Review (pending)
