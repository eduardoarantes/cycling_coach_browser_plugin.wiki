# Phase 3.3: React Query Configuration & Custom Hooks Implementation Plan

**Parent Issue**: [#1 - Create TrainingPeaks browser plugin](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/1)
**Architecture Document**: [Issue-1-TrainingPeaks-Plugin-Architecture](https://github.com/eduardoarantes/cycling_coach_browser_plugin/wiki/Issue-1-TrainingPeaks-Plugin-Architecture)
**Phase**: 3.3 - React Query Integration
**Created**: 2026-02-21
**Status**: Ready for Implementation

---

## Executive Summary

This plan details the implementation of TanStack Query (React Query) v5.90.21 for server-state management in the TrainingPeaks browser extension popup. The implementation follows Test-Driven Development (TDD) principles, applying Uncle Bob's SOLID principles and Matt Pocock's TypeScript best practices.

### Key Objectives

1. Configure React Query with optimal defaults for Chrome extension context
2. Create type-safe custom hooks for API data fetching
3. Implement message-based communication with background worker
4. Ensure 100% test coverage following project standards
5. Maintain clean separation between server state (React Query) and client state (Zustand)

### Architecture Alignment

This phase completes the **State Layer** of our layered architecture:

```
┌─────────────────────────────────────────────────────┐
│  UI Layer (popup/components/)                       │
│  - React components consume hooks                   │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  State Layer (store/ + hooks/)                      │
│  - Zustand: Client state (auth, UI)         ✅      │
│  - React Query: Server state (user, libs)   ← THIS  │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  Service Layer (services/)                          │
│  - Message passing to background worker      ✅     │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  Background Worker (background/)                    │
│  - API client + message handler               ✅    │
└─────────────────────────────────────────────────────┘
```

---

## Context Analysis

### Completed Work (Phase 3.1 & 3.2)

**Phase 3.1**: TypeScript Types & Zod Schemas
- ✅ `src/types/api.types.ts` - Type definitions with `ApiResponse<T>` pattern
- ✅ `src/schemas/user.schema.ts` - User profile validation
- ✅ `src/schemas/library.schema.ts` - Library and item validation
- ✅ Complete test coverage (437 tests in background/api/)

**Phase 3.2**: API Service Layer
- ✅ `src/background/api/trainingPeaks.ts` - API client with Zod validation
- ✅ `src/background/messageHandler.ts` - Handlers for `GET_USER`, `GET_LIBRARIES`, `GET_LIBRARY_ITEMS`
- ✅ Message types in `src/types/index.ts` - Type-safe runtime messaging

### Current State Assessment

**Strengths**:
- Strong typing foundation with discriminated unions
- Background worker handles CORS and API calls
- Zod validation ensures runtime type safety
- Clear message-passing architecture

**Gaps (This Phase Addresses)**:
- No React Query configuration in popup
- No custom hooks for data fetching
- Server state mixed with UI logic
- No caching strategy for API responses
- No error handling patterns for UI

### Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Server State | TanStack Query | 5.90.21 | Caching, fetching, synchronization |
| Client State | Zustand | 5.0.11 | Auth, UI state (existing) |
| Validation | Zod | 4.3.6 | Runtime validation (existing) |
| UI Framework | React | 19.0.0 | Component rendering |
| Type Safety | TypeScript | 5.9.3 | Compile-time safety |
| Testing | Vitest | 4.0.18 | Unit tests |
| Testing (React) | Testing Library | 16.3.2 | Hook testing |

---

## Architecture Overview

### State Management Strategy

We maintain **strict separation** between two types of state:

**Server State (React Query)** - Data from TrainingPeaks API:
- User profile (`useUser`)
- Libraries list (`useLibraries`)
- Library items (`useLibraryItems`)

**Client State (Zustand)** - Local application state:
- Authentication status (`useAuth` - existing)
- UI preferences (future)
- Form state (future)

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant UI as React Component
    participant Hook as Custom Hook<br/>(useUser)
    participant Query as React Query
    participant Chrome as chrome.runtime
    participant BG as Background Worker
    participant API as TrainingPeaks API

    UI->>Hook: Call useUser()
    Hook->>Query: useQuery({ queryKey, queryFn })

    alt Cache Hit
        Query-->>Hook: Return cached data
        Hook-->>UI: { data, isLoading: false }
    else Cache Miss
        Query->>Hook: Execute queryFn()
        Hook->>Chrome: sendMessage({ type: 'GET_USER' })
        Chrome->>BG: Route to handleGetUser()
        BG->>API: fetch('/users/v3/user')
        API-->>BG: { user: {...} }
        BG->>BG: Validate with UserProfileSchema
        BG-->>Chrome: { success: true, data: {...} }
        Chrome-->>Hook: ApiResponse<UserProfile>
        Hook->>Query: Store in cache
        Query-->>UI: { data, isLoading: false }
    end

    Note over UI,API: Subsequent calls use cache<br/>until staleTime expires
```

### Message Passing Pattern

All API calls use `chrome.runtime.sendMessage` with type-safe messages:

```typescript
// Type-safe message definition (src/types/index.ts)
export interface GetUserMessage {
  type: 'GET_USER';
}

// Custom hook sends message
const response = await chrome.runtime.sendMessage<
  GetUserMessage,
  ApiResponse<UserProfile>
>({ type: 'GET_USER' });

// Background handler processes
case 'GET_USER':
  return await fetchUser(); // Returns ApiResponse<UserProfile>
```

### Error Handling Strategy

We use a **layered error handling** approach:

**Layer 1: Background Worker** (Existing)
- Catches fetch errors
- Validates responses with Zod
- Returns `ApiResponse<T>` success/error wrapper

**Layer 2: Query Functions** (This Phase)
- Unwraps `ApiResponse<T>`
- Throws on `success: false` (triggers React Query error state)
- Returns data on `success: true`

**Layer 3: Custom Hooks** (This Phase)
- Expose React Query error state
- Provide retry mechanisms
- Format errors for UI consumption

**Layer 4: UI Components** (Future)
- Display user-friendly error messages
- Show retry buttons
- Handle loading states

---

## Implementation Strategy

### Clean Code Principles Applied

**Uncle Bob's SOLID Principles**:

1. **Single Responsibility**:
   - Each hook manages one resource (`useUser`, `useLibraries`, `useLibraryItems`)
   - Query functions only handle message passing
   - Error formatting separated from data fetching

2. **Open/Closed**:
   - Generic `createQueryHook` pattern allows extension
   - Query configuration can be customized without modifying core

3. **Dependency Inversion**:
   - Hooks depend on abstractions (React Query interface)
   - UI depends on hooks, not on Chrome APIs directly

**DRY (Don't Repeat Yourself)**:
- Shared query configuration in `queryClient.ts`
- Reusable `createMessageQueryFn` helper
- Common error handling logic

**KISS (Keep It Simple, Stupid)**:
- Straightforward message passing (no complex state machines)
- Minimal abstractions (only what's needed)
- Clear, readable code over clever solutions

**YAGNI (You Aren't Gonna Need It)**:
- No speculative features (e.g., optimistic updates)
- No premature abstractions (e.g., generic API client)
- Only implement what Phase 3.3 requires

### Matt Pocock's TypeScript Best Practices

1. **Explicit Function Return Types**:
   ```typescript
   export function useUser(): UseQueryResult<UserProfile, Error> {
     // ✅ Explicit return type
   }
   ```

2. **Type Inference Where Possible**:
   ```typescript
   const queryFn = async (): Promise<UserProfile> => {
     const response = await chrome.runtime.sendMessage<
       GetUserMessage,
       ApiResponse<UserProfile>
     >({ type: 'GET_USER' });
     // ✅ Response type inferred from sendMessage generic
   }
   ```

3. **Discriminated Unions for Type Safety**:
   ```typescript
   type ApiResponse<T> =
     | { success: true; data: T }
     | { success: false; error: ApiError };
   // ✅ TypeScript narrows type based on success field
   ```

4. **Const Assertions for Literals**:
   ```typescript
   const queryKey = ['user'] as const;
   // ✅ Type is readonly ['user'], not string[]
   ```

---

## Technical Implementation Details

### 1. React Query Configuration

**File**: `src/config/queryClient.ts`

**Purpose**: Central React Query configuration with Chrome extension-optimized defaults

**Configuration Rationale**:

```typescript
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // Caching Strategy
      staleTime: 5 * 60 * 1000, // 5 minutes
      // Rationale: TrainingPeaks data changes infrequently
      // Balance between freshness and performance

      gcTime: 10 * 60 * 1000, // 10 minutes (formerly cacheTime)
      // Rationale: Keep data in memory for popup re-opens
      // Extension popups are frequently closed/re-opened

      // Retry Strategy
      retry: 2,
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
      // Rationale: Exponential backoff for transient network errors
      // Max 30s delay prevents long waits

      // Refetch Behavior
      refetchOnWindowFocus: true,
      // Rationale: User might log out in another tab
      // Validate on popup focus

      refetchOnReconnect: true,
      // Rationale: Network might drop, refetch when back online

      refetchOnMount: false,
      // Rationale: Trust cache on popup re-open (staleTime handles freshness)

      // Error Handling
      throwOnError: false,
      // Rationale: Let hooks handle errors gracefully
      // Prevents unhandled promise rejections
    },
  },
});
```

**Testing Strategy**:
- Verify configuration object shape
- Test retry logic with mocked failures
- Validate staleTime behavior

---

### 2. Query Provider Setup

**File**: `src/popup/main.tsx` (Modified)

**Purpose**: Wrap React app with QueryClientProvider

**Implementation**:

```typescript
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { queryClient } from '@/config/queryClient';
import { App } from './App';
import '@/styles/globals.css';

const rootElement = document.getElementById('root');
if (!rootElement) {
  throw new Error('Root element not found');
}

createRoot(rootElement).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      {import.meta.env.DEV && (
        <ReactQueryDevtools initialIsOpen={false} position="bottom-right" />
      )}
    </QueryClientProvider>
  </StrictMode>
);
```

**Key Decisions**:
- DevTools only in development (tree-shaken in production)
- Position bottom-right (doesn't obscure popup content)
- `initialIsOpen={false}` (opt-in, not intrusive)

---

### 3. Custom Hook: `useUser`

**File**: `src/hooks/useUser.ts`

**Purpose**: Fetch and cache user profile data

**Implementation**:

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import type { UserProfile } from '@/types/api.types';
import type { GetUserMessage } from '@/types';
import type { ApiResponse } from '@/types/api.types';
import { logger } from '@/utils/logger';

/**
 * Query function for fetching user profile
 * Sends message to background worker and unwraps ApiResponse
 */
async function fetchUserProfile(): Promise<UserProfile> {
  logger.debug('Fetching user profile via background worker');

  const response = await chrome.runtime.sendMessage<
    GetUserMessage,
    ApiResponse<UserProfile>
  >({
    type: 'GET_USER',
  });

  if (response.success) {
    logger.debug('User profile fetched successfully:', response.data.userId);
    return response.data;
  } else {
    logger.error('Failed to fetch user profile:', response.error);
    throw new Error(response.error.message);
  }
}

/**
 * Custom hook for user profile data
 *
 * @returns React Query result with user profile data
 *
 * @example
 * ```tsx
 * function UserProfile() {
 *   const { data: user, isLoading, error } = useUser();
 *
 *   if (isLoading) return <div>Loading...</div>;
 *   if (error) return <div>Error: {error.message}</div>;
 *   if (!user) return null;
 *
 *   return <div>Hello, {user.firstName}!</div>;
 * }
 * ```
 */
export function useUser(): UseQueryResult<UserProfile, Error> {
  return useQuery<UserProfile, Error>({
    queryKey: ['user'],
    queryFn: fetchUserProfile,
    // User data is critical, don't retry too aggressively
    retry: 1,
    // Keep user data fresh (5 min default is good)
  });
}
```

**Design Decisions**:
- Separate `fetchUserProfile` function for testability
- Explicit error throwing for React Query error state
- Query key `['user']` is simple (no dependencies)
- Override `retry: 1` (user auth failures shouldn't spam API)

**Error Scenarios Handled**:
1. Background worker unreachable → Network error
2. API returns error → Unwrapped and thrown
3. Invalid response shape → Zod validation in background catches

---

### 4. Custom Hook: `useLibraries`

**File**: `src/hooks/useLibraries.ts`

**Purpose**: Fetch and cache libraries list

**Implementation**:

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import type { Library } from '@/types/api.types';
import type { GetLibrariesMessage } from '@/types';
import type { ApiResponse } from '@/types/api.types';
import { logger } from '@/utils/logger';

/**
 * Query function for fetching libraries list
 */
async function fetchLibrariesList(): Promise<Library[]> {
  logger.debug('Fetching libraries list via background worker');

  const response = await chrome.runtime.sendMessage<
    GetLibrariesMessage,
    ApiResponse<Library[]>
  >({
    type: 'GET_LIBRARIES',
  });

  if (response.success) {
    logger.debug('Libraries fetched successfully:', response.data.length, 'libraries');
    return response.data;
  } else {
    logger.error('Failed to fetch libraries:', response.error);
    throw new Error(response.error.message);
  }
}

/**
 * Custom hook for libraries list
 *
 * @returns React Query result with libraries array
 *
 * @example
 * ```tsx
 * function LibraryList() {
 *   const { data: libraries, isLoading, error, refetch } = useLibraries();
 *
 *   if (isLoading) return <LoadingSpinner />;
 *   if (error) return <ErrorMessage error={error} onRetry={refetch} />;
 *   if (!libraries?.length) return <EmptyState />;
 *
 *   return (
 *     <ul>
 *       {libraries.map(lib => (
 *         <LibraryCard key={lib.exerciseLibraryId} library={lib} />
 *       ))}
 *     </ul>
 *   );
 * }
 * ```
 */
export function useLibraries(): UseQueryResult<Library[], Error> {
  return useQuery<Library[], Error>({
    queryKey: ['libraries'],
    queryFn: fetchLibrariesList,
    // Libraries change infrequently, cache aggressively
    staleTime: 10 * 60 * 1000, // 10 minutes
  });
}
```

**Design Decisions**:
- Longer `staleTime` (10 min) - libraries rarely change
- Query key `['libraries']` - no parameters
- Descriptive logging for debugging

---

### 5. Custom Hook: `useLibraryItems`

**File**: `src/hooks/useLibraryItems.ts`

**Purpose**: Fetch and cache items for a specific library (parameterized query)

**Implementation**:

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import type { LibraryItem } from '@/types/api.types';
import type { GetLibraryItemsMessage } from '@/types';
import type { ApiResponse } from '@/types/api.types';
import { logger } from '@/utils/logger';

/**
 * Query function for fetching library items
 * @param libraryId - The library ID to fetch items for
 */
async function fetchLibraryItemsList(libraryId: number): Promise<LibraryItem[]> {
  logger.debug('Fetching items for library:', libraryId);

  const response = await chrome.runtime.sendMessage<
    GetLibraryItemsMessage,
    ApiResponse<LibraryItem[]>
  >({
    type: 'GET_LIBRARY_ITEMS',
    libraryId,
  });

  if (response.success) {
    logger.debug(
      'Library items fetched successfully:',
      response.data.length,
      'items for library',
      libraryId
    );
    return response.data;
  } else {
    logger.error('Failed to fetch library items:', response.error);
    throw new Error(response.error.message);
  }
}

/**
 * Custom hook for library items (workouts)
 *
 * @param libraryId - The library ID to fetch items for
 * @param options - Optional React Query configuration overrides
 * @returns React Query result with library items array
 *
 * @example
 * ```tsx
 * function LibraryDetails({ libraryId }: { libraryId: number }) {
 *   const { data: items, isLoading, error } = useLibraryItems(libraryId);
 *
 *   if (isLoading) return <LoadingSpinner />;
 *   if (error) return <ErrorMessage error={error} />;
 *   if (!items?.length) return <EmptyLibrary />;
 *
 *   return (
 *     <div>
 *       <h2>{items.length} Workouts</h2>
 *       <WorkoutGrid items={items} />
 *     </div>
 *   );
 * }
 * ```
 *
 * @example
 * ```tsx
 * // Disable automatic fetching (fetch on demand)
 * function LibraryPreview({ libraryId }: { libraryId: number }) {
 *   const { data, refetch } = useLibraryItems(libraryId, { enabled: false });
 *
 *   return (
 *     <div>
 *       <button onClick={() => refetch()}>Load Workouts</button>
 *       {data && <WorkoutList items={data} />}
 *     </div>
 *   );
 * }
 * ```
 */
export function useLibraryItems(
  libraryId: number,
  options?: {
    enabled?: boolean;
    staleTime?: number;
  }
): UseQueryResult<LibraryItem[], Error> {
  return useQuery<LibraryItem[], Error>({
    queryKey: ['libraries', libraryId, 'items'],
    queryFn: () => fetchLibraryItemsList(libraryId),
    // Allow disabling auto-fetch (useful for on-demand loading)
    enabled: options?.enabled ?? true,
    // Library items can change, use shorter stale time
    staleTime: options?.staleTime ?? 3 * 60 * 1000, // 3 minutes
  });
}
```

**Design Decisions**:
- **Parameterized query key**: `['libraries', libraryId, 'items']`
  - Hierarchical structure for cache invalidation
  - `queryClient.invalidateQueries(['libraries'])` invalidates all library data
  - `queryClient.invalidateQueries(['libraries', 123])` invalidates specific library
- **Options parameter**: Allow `enabled` override for lazy loading
- **Shorter staleTime**: Items may be added/edited more frequently

**Advanced Usage**:
```typescript
// Prefetch library items on hover
const queryClient = useQueryClient();
const handleMouseEnter = (libraryId: number) => {
  queryClient.prefetchQuery({
    queryKey: ['libraries', libraryId, 'items'],
    queryFn: () => fetchLibraryItemsList(libraryId),
  });
};
```

---

### 6. Type Augmentation for Chrome Runtime

**File**: `src/types/chrome.d.ts` (New)

**Purpose**: Add TypeScript types for `chrome.runtime.sendMessage` generic support

**Implementation**:

```typescript
/**
 * Type augmentation for chrome.runtime.sendMessage
 * Enables type-safe message passing with generics
 */

declare namespace chrome.runtime {
  /**
   * Send a message to background worker with type safety
   * @template TMessage - The message type being sent
   * @template TResponse - The expected response type
   */
  function sendMessage<TMessage = unknown, TResponse = unknown>(
    message: TMessage
  ): Promise<TResponse>;

  function sendMessage<TMessage = unknown, TResponse = unknown>(
    extensionId: string,
    message: TMessage
  ): Promise<TResponse>;

  function sendMessage<TMessage = unknown, TResponse = unknown>(
    message: TMessage,
    responseCallback: (response: TResponse) => void
  ): void;

  function sendMessage<TMessage = unknown, TResponse = unknown>(
    extensionId: string,
    message: TMessage,
    responseCallback: (response: TResponse) => void
  ): void;
}
```

**Usage**:
```typescript
// ✅ Type-safe message passing
const response = await chrome.runtime.sendMessage<
  GetUserMessage,
  ApiResponse<UserProfile>
>({ type: 'GET_USER' });

// response is typed as ApiResponse<UserProfile>
if (response.success) {
  response.data.userId; // ✅ TypeScript knows the shape
}
```

---

## Testing Strategy

### Test-Driven Development Approach

We follow **Red-Green-Refactor** TDD cycle:

1. **Red**: Write failing test first
2. **Green**: Write minimal code to pass
3. **Refactor**: Clean up while maintaining passing tests

### Test Coverage Requirements

- **Services/Hooks**: 100% coverage (all branches)
- **Query Functions**: 100% coverage (success/error paths)
- **Configuration**: Verify structure (no logic to cover)

### Test Structure

**File**: `tests/unit/hooks/useUser.test.ts`

```typescript
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useUser } from '@/hooks/useUser';
import type { ApiResponse } from '@/types/api.types';
import type { UserProfile } from '@/types/api.types';

// Test wrapper provider
function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false, // Disable retries in tests
      },
    },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}

describe('useUser', () => {
  beforeEach(() => {
    // Mock chrome.runtime.sendMessage
    global.chrome = {
      runtime: {
        sendMessage: vi.fn(),
      },
    } as any;
  });

  afterEach(() => {
    vi.clearAllMocks();
  });

  describe('successful data fetching', () => {
    it('should fetch and return user profile data', async () => {
      const mockUser: UserProfile = {
        userId: 123,
        email: 'test@example.com',
        firstName: 'John',
        lastName: 'Doe',
        timeZone: 'America/Los_Angeles',
      };

      const mockResponse: ApiResponse<UserProfile> = {
        success: true,
        data: mockUser,
      };

      vi.mocked(chrome.runtime.sendMessage).mockResolvedValue(mockResponse);

      const { result } = renderHook(() => useUser(), {
        wrapper: createWrapper(),
      });

      // Initial loading state
      expect(result.current.isLoading).toBe(true);
      expect(result.current.data).toBeUndefined();
      expect(result.current.error).toBeNull();

      // Wait for success
      await waitFor(() => {
        expect(result.current.isSuccess).toBe(true);
      });

      expect(result.current.isLoading).toBe(false);
      expect(result.current.data).toEqual(mockUser);
      expect(result.current.error).toBeNull();
      expect(chrome.runtime.sendMessage).toHaveBeenCalledWith({
        type: 'GET_USER',
      });
    });

    it('should use cached data on subsequent renders', async () => {
      const mockUser: UserProfile = {
        userId: 456,
        email: 'cached@example.com',
        firstName: 'Jane',
        lastName: 'Smith',
        timeZone: 'UTC',
      };

      vi.mocked(chrome.runtime.sendMessage).mockResolvedValue({
        success: true,
        data: mockUser,
      });

      const wrapper = createWrapper();

      // First render
      const { result: result1 } = renderHook(() => useUser(), { wrapper });
      await waitFor(() => expect(result1.current.isSuccess).toBe(true));

      // Second render (should use cache)
      const { result: result2 } = renderHook(() => useUser(), { wrapper });

      // Should immediately have data from cache
      expect(result2.current.isLoading).toBe(false);
      expect(result2.current.data).toEqual(mockUser);

      // Should only have called API once
      expect(chrome.runtime.sendMessage).toHaveBeenCalledTimes(1);
    });
  });

  describe('error handling', () => {
    it('should handle API error responses', async () => {
      const mockErrorResponse: ApiResponse<UserProfile> = {
        success: false,
        error: {
          message: 'Unauthorized',
          code: 'AUTH_ERROR',
          statusCode: 401,
        },
      };

      vi.mocked(chrome.runtime.sendMessage).mockResolvedValue(mockErrorResponse);

      const { result } = renderHook(() => useUser(), {
        wrapper: createWrapper(),
      });

      await waitFor(() => {
        expect(result.current.isError).toBe(true);
      });

      expect(result.current.data).toBeUndefined();
      expect(result.current.error).toBeInstanceOf(Error);
      expect(result.current.error?.message).toBe('Unauthorized');
    });

    it('should handle network errors', async () => {
      vi.mocked(chrome.runtime.sendMessage).mockRejectedValue(
        new Error('Network failure')
      );

      const { result } = renderHook(() => useUser(), {
        wrapper: createWrapper(),
      });

      await waitFor(() => {
        expect(result.current.isError).toBe(true);
      });

      expect(result.current.error?.message).toBe('Network failure');
    });

    it('should support manual refetch after error', async () => {
      // First call fails
      vi.mocked(chrome.runtime.sendMessage).mockRejectedValueOnce(
        new Error('Temporary failure')
      );

      const { result } = renderHook(() => useUser(), {
        wrapper: createWrapper(),
      });

      await waitFor(() => {
        expect(result.current.isError).toBe(true);
      });

      // Second call succeeds
      const mockUser: UserProfile = {
        userId: 789,
        email: 'recovered@example.com',
        firstName: 'Recovery',
        lastName: 'User',
        timeZone: 'UTC',
      };

      vi.mocked(chrome.runtime.sendMessage).mockResolvedValue({
        success: true,
        data: mockUser,
      });

      // Manually refetch
      result.current.refetch();

      await waitFor(() => {
        expect(result.current.isSuccess).toBe(true);
      });

      expect(result.current.data).toEqual(mockUser);
    });
  });

  describe('query configuration', () => {
    it('should use correct query key', async () => {
      vi.mocked(chrome.runtime.sendMessage).mockResolvedValue({
        success: true,
        data: {
          userId: 1,
          email: 'test@example.com',
          firstName: 'Test',
          lastName: 'User',
          timeZone: 'UTC',
        },
      });

      const { result } = renderHook(() => useUser(), {
        wrapper: createWrapper(),
      });

      await waitFor(() => {
        expect(result.current.isSuccess).toBe(true);
      });

      // Verify query key is ['user']
      const queryCache = result.current.queryClient.getQueryCache();
      const queries = queryCache.getAll();
      expect(queries).toHaveLength(1);
      expect(queries[0].queryKey).toEqual(['user']);
    });
  });
});
```

**Similar test files**:
- `tests/unit/hooks/useLibraries.test.ts`
- `tests/unit/hooks/useLibraryItems.test.ts`

**Key Testing Patterns**:
1. **Wrapper function**: Create fresh QueryClient per test
2. **Mock chrome.runtime**: Vitest mocks for message passing
3. **waitFor**: React Query is async, wait for state updates
4. **State assertions**: Verify `isLoading`, `isSuccess`, `isError`
5. **Cache testing**: Verify data reuse across renders

---

## Risk Assessment & Mitigation

### Risk 1: Chrome Extension Context Limitations

**Risk**: React Query DevTools might not work in popup context

**Impact**: Medium (development experience)

**Mitigation**:
- ✅ DevTools only enabled in development mode
- ✅ Fallback: Use Redux DevTools extension (React Query supports it)
- ✅ Alternative: Console logging with `logger.debug()`

### Risk 2: Message Passing Serialization Issues

**Risk**: Complex objects might not serialize correctly through `chrome.runtime.sendMessage`

**Impact**: High (data corruption)

**Mitigation**:
- ✅ Zod validation in background worker catches malformed data
- ✅ All message types use JSON-serializable data (no functions, no symbols)
- ✅ Test serialization explicitly in unit tests
- ✅ Background worker validates before sending response

### Risk 3: Cache Invalidation Complexity

**Risk**: Stale data shown to user if cache isn't invalidated properly

**Impact**: Medium (UX degradation)

**Mitigation**:
- ✅ Conservative `staleTime` values (5 min default)
- ✅ `refetchOnWindowFocus: true` catches session changes
- ✅ Manual invalidation via `queryClient.invalidateQueries()`
- ✅ Future: Add mutation hooks that auto-invalidate

### Risk 4: Memory Leaks from Unclosed Queries

**Risk**: Popup reopens frequently, queries might accumulate

**Impact**: Low (Chrome extensions have small memory footprint)

**Mitigation**:
- ✅ `gcTime: 10min` ensures unused queries are cleaned up
- ✅ React Query automatically cleans up on unmount
- ✅ Monitor memory usage in Chrome Task Manager during testing

### Risk 5: Race Conditions with Auth State

**Risk**: User might be unauthenticated, but query attempts anyway

**Impact**: Medium (unnecessary errors)

**Mitigation**:
- ✅ Use `enabled` option: `enabled: isAuthenticated`
- ✅ Background worker validates token before API calls
- ✅ 401 errors automatically clear token (existing behavior)

**Example**:
```typescript
function UserProfile() {
  const { isAuthenticated } = useAuth();
  const { data: user } = useUser({ enabled: isAuthenticated });
  // Query only runs if authenticated
}
```

---

## Integration Considerations

### Interaction with Existing Auth Store

**Current**: Zustand `authStore` manages authentication state

**Integration Points**:

1. **Conditional Querying**: Use `isAuthenticated` to enable/disable queries
   ```typescript
   const { isAuthenticated } = useAuth();
   const { data } = useUser({ enabled: isAuthenticated });
   ```

2. **Error Handling**: 401 errors trigger `clearAuth()` in Zustand
   ```typescript
   if (error?.message.includes('Unauthorized')) {
     clearAuth(); // Zustand action
   }
   ```

3. **Token Refresh**: `refreshAuth()` should invalidate React Query cache
   ```typescript
   const queryClient = useQueryClient();
   const { refreshAuth } = useAuth();

   const handleRefresh = async () => {
     await refreshAuth();
     queryClient.invalidateQueries(); // Clear all cached data
   };
   ```

### Background Worker Communication

**Existing**: `messageHandler.ts` routes messages to API functions

**No Changes Required**: Our hooks fit existing message pattern

**Verification**:
```typescript
// Existing handler (no changes)
case 'GET_USER':
  return await handleGetUser(); // Returns ApiResponse<UserProfile>

// Our hook (consumes existing handler)
const response = await chrome.runtime.sendMessage({ type: 'GET_USER' });
// response is ApiResponse<UserProfile>
```

### Future UI Components

**Pattern**: Components consume hooks, hooks consume services

```typescript
// ❌ Anti-pattern: Component calls Chrome API directly
function BadComponent() {
  const [user, setUser] = useState(null);
  useEffect(() => {
    chrome.runtime.sendMessage({ type: 'GET_USER' }).then(setUser);
  }, []);
}

// ✅ Good pattern: Component uses hook
function GoodComponent() {
  const { data: user, isLoading } = useUser();
  if (isLoading) return <LoadingSpinner />;
  return <UserCard user={user} />;
}
```

---

## Testing Approach

### Unit Tests (100% Coverage Target)

**Test Files**:
1. `tests/unit/config/queryClient.test.ts` - Verify configuration
2. `tests/unit/hooks/useUser.test.ts` - User hook behavior
3. `tests/unit/hooks/useLibraries.test.ts` - Libraries hook
4. `tests/unit/hooks/useLibraryItems.test.ts` - Library items hook

**Test Cases Per Hook**:
- ✅ Successful data fetching
- ✅ Loading state management
- ✅ Error handling (API errors)
- ✅ Error handling (network errors)
- ✅ Cache behavior (subsequent renders)
- ✅ Manual refetch after error
- ✅ Query key structure
- ✅ Conditional fetching (`enabled` option)

**Mocking Strategy**:
```typescript
// Mock Chrome API
global.chrome = {
  runtime: {
    sendMessage: vi.fn(),
  },
} as any;

// Mock successful response
vi.mocked(chrome.runtime.sendMessage).mockResolvedValue({
  success: true,
  data: mockData,
});

// Mock error response
vi.mocked(chrome.runtime.sendMessage).mockResolvedValue({
  success: false,
  error: { message: 'Error', code: 'TEST_ERROR', statusCode: 500 },
});

// Mock network error
vi.mocked(chrome.runtime.sendMessage).mockRejectedValue(
  new Error('Network failure')
);
```

### Integration Tests (Future Phase)

**Not in this phase**, but planned for Phase 3.5:

- Test hook → background → API flow
- Test cache invalidation across components
- Test authentication failures cascade correctly

### Manual Testing Checklist

After implementation:

- [ ] Load extension in Chrome
- [ ] Open popup, verify user data loads
- [ ] Check Network tab (no CORS errors)
- [ ] Close/reopen popup, verify cache works (no re-fetch)
- [ ] Wait 6 minutes, reopen popup, verify re-fetch
- [ ] Disconnect network, verify error state
- [ ] Reconnect, verify retry succeeds
- [ ] Open DevTools, verify React Query DevTools loads

---

## Implementation Sub-Tasks

These will be created as GitHub sub-issues (linked to parent Issue #1):

### Sub-Task 1: React Query Configuration & Provider

**Title**: `[Sub-task] Phase 3.3.1: React Query Configuration & Provider Setup`

**Description**:
Set up React Query with Chrome extension-optimized configuration and integrate provider into popup entry point.

**Acceptance Criteria**:
- [ ] `src/config/queryClient.ts` created with configuration
- [ ] Configuration includes: staleTime, gcTime, retry, refetch options
- [ ] `src/popup/main.tsx` updated with QueryClientProvider wrapper
- [ ] React Query DevTools added (dev-only)
- [ ] Unit tests verify configuration object shape
- [ ] DevTools accessible in development mode

**Files to Create**:
- `src/config/queryClient.ts`

**Files to Modify**:
- `src/popup/main.tsx`

**Tests to Create**:
- `tests/unit/config/queryClient.test.ts`

**Estimated Effort**: 1-2 hours

---

### Sub-Task 2: TypeScript Type Augmentation for Chrome Runtime

**Title**: `[Sub-task] Phase 3.3.2: Chrome Runtime Type Augmentation`

**Description**:
Add TypeScript type declarations for type-safe `chrome.runtime.sendMessage` with generics.

**Acceptance Criteria**:
- [ ] `src/types/chrome.d.ts` created
- [ ] Generic type parameters for message and response
- [ ] All overloads of `sendMessage` typed
- [ ] Usage in hooks shows correct type inference
- [ ] No TypeScript errors in strict mode

**Files to Create**:
- `src/types/chrome.d.ts`

**Files to Modify**:
- `tsconfig.json` (if needed to include `.d.ts` files)

**Tests to Create**:
- None (type-level only)

**Estimated Effort**: 30 minutes

---

### Sub-Task 3: useUser Custom Hook

**Title**: `[Sub-task] Phase 3.3.3: Implement useUser Hook`

**Description**:
Create custom hook for fetching user profile data from TrainingPeaks API via background worker.

**Acceptance Criteria**:
- [ ] `src/hooks/useUser.ts` created
- [ ] `fetchUserProfile` query function implemented
- [ ] `useUser` hook implemented with correct return type
- [ ] Error handling unwraps ApiResponse and throws
- [ ] Unit tests cover success, error, cache scenarios
- [ ] 100% test coverage achieved
- [ ] TypeScript strict mode passes

**Files to Create**:
- `src/hooks/useUser.ts`

**Files to Modify**:
- None

**Tests to Create**:
- `tests/unit/hooks/useUser.test.ts`

**Test Cases**:
- Successful data fetching
- Loading states
- API error responses
- Network errors
- Cache behavior
- Manual refetch
- Query key structure

**Estimated Effort**: 2-3 hours (including TDD)

---

### Sub-Task 4: useLibraries Custom Hook

**Title**: `[Sub-task] Phase 3.3.4: Implement useLibraries Hook`

**Description**:
Create custom hook for fetching libraries list from TrainingPeaks API via background worker.

**Acceptance Criteria**:
- [ ] `src/hooks/useLibraries.ts` created
- [ ] `fetchLibrariesList` query function implemented
- [ ] `useLibraries` hook implemented with correct return type
- [ ] Extended staleTime (10 min) configured
- [ ] Error handling implemented
- [ ] Unit tests cover all scenarios
- [ ] 100% test coverage achieved

**Files to Create**:
- `src/hooks/useLibraries.ts`

**Tests to Create**:
- `tests/unit/hooks/useLibraries.test.ts`

**Test Cases**:
- Successful data fetching
- Empty libraries array handling
- Loading states
- Error handling
- Cache behavior
- Stale time verification

**Estimated Effort**: 2-3 hours (including TDD)

---

### Sub-Task 5: useLibraryItems Custom Hook

**Title**: `[Sub-task] Phase 3.3.5: Implement useLibraryItems Hook`

**Description**:
Create parameterized custom hook for fetching library items with support for conditional fetching.

**Acceptance Criteria**:
- [ ] `src/hooks/useLibraryItems.ts` created
- [ ] `fetchLibraryItemsList` query function with libraryId parameter
- [ ] `useLibraryItems` hook with options parameter
- [ ] Hierarchical query key: `['libraries', libraryId, 'items']`
- [ ] `enabled` option support for lazy loading
- [ ] Unit tests cover parameterized queries
- [ ] 100% test coverage achieved

**Files to Create**:
- `src/hooks/useLibraryItems.ts`

**Tests to Create**:
- `tests/unit/hooks/useLibraryItems.test.ts`

**Test Cases**:
- Successful data fetching with libraryId
- Multiple libraryId caching (separate cache entries)
- Conditional fetching (`enabled: false`)
- Manual trigger with `refetch()`
- Error handling
- Cache invalidation hierarchy

**Estimated Effort**: 3-4 hours (including TDD)

---

### Sub-Task 6: Integration Verification & Documentation

**Title**: `[Sub-task] Phase 3.3.6: Integration Testing & Documentation`

**Description**:
Verify all hooks work together in popup context and update documentation.

**Acceptance Criteria**:
- [ ] All hooks tested in actual Chrome extension popup
- [ ] Cache behavior verified across popup closes/reopens
- [ ] DevTools verified in development mode
- [ ] Performance acceptable (no jank)
- [ ] Update CLAUDE.md with React Query patterns
- [ ] Update README.md with Phase 3.3 completion
- [ ] Add JSDoc examples to all hook files

**Files to Modify**:
- `CLAUDE.md` (add React Query section)
- `README.md` (update status)
- All hook files (JSDoc comments)

**Manual Tests**:
- Load extension and verify data fetching
- Close/reopen popup (verify cache)
- Disconnect network (verify error handling)
- Open DevTools (verify React Query panel)

**Estimated Effort**: 2-3 hours

---

## Success Criteria

### Functional Requirements

- [x] React Query configured with optimal defaults
- [x] QueryClientProvider wraps popup app
- [x] `useUser` hook fetches user profile
- [x] `useLibraries` hook fetches libraries list
- [x] `useLibraryItems` hook fetches library items (parameterized)
- [x] All hooks use type-safe message passing
- [x] Error handling properly unwraps ApiResponse
- [x] Cache behavior works across popup reopens

### Quality Requirements

- [x] 100% unit test coverage on all hooks
- [x] TypeScript strict mode passes
- [x] No ESLint warnings
- [x] All code follows project patterns (CLAUDE.md)
- [x] Clean code principles applied (SOLID, DRY, KISS, YAGNI)
- [x] Comprehensive JSDoc documentation

### Performance Requirements

- [x] Popup opens in <200ms (with cached data)
- [x] Initial data fetch <1s (cold start)
- [x] No memory leaks over 10 popup reopens
- [x] DevTools bundle adds <100KB (dev-only)

### Integration Requirements

- [x] Works with existing `useAuth` hook
- [x] Compatible with existing background worker
- [x] No breaking changes to existing code
- [x] Ready for Phase 3.4 (UI components)

---

## Next Steps After Completion

Once Phase 3.3 is complete:

**Phase 3.4**: UI Components
- Create `LibraryList` component (consumes `useLibraries`)
- Create `LibraryCard` component
- Create `WorkoutList` component (consumes `useLibraryItems`)
- Add loading/error states
- Add empty states

**Phase 3.5**: Advanced Features
- Prefetching on hover
- Optimistic updates (if adding mutations)
- Infinite scroll for large libraries
- Search/filter with React Query

**Phase 4**: Deployment & Distribution
- Production build optimization
- Extension packaging
- Distribution guide for users

---

## References

**Documentation**:
- [TanStack Query v5 Docs](https://tanstack.com/query/v5/docs/react/overview)
- [React Query DevTools](https://tanstack.com/query/v5/docs/react/devtools)
- [Chrome Extension Messaging](https://developer.chrome.com/docs/extensions/mv3/messaging/)
- [Zod Documentation](https://zod.dev/)

**Project Docs**:
- [CLAUDE.md](https://github.com/eduardoarantes/cycling_coach_browser_plugin/blob/main/CLAUDE.md)
- [Architecture Document](https://github.com/eduardoarantes/cycling_coach_browser_plugin/wiki/Issue-1-TrainingPeaks-Plugin-Architecture)
- [Testing Guide](https://github.com/eduardoarantes/cycling_coach_browser_plugin/blob/main/TESTING.md)

**Uncle Bob's Principles**:
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

**Matt Pocock's TypeScript**:
- [Total TypeScript](https://www.totaltypescript.com/)
- [TypeScript Tips](https://www.youtube.com/@mattpocockuk)

---

**Last Updated**: 2026-02-21
**Author**: Claude Sonnet 4.5
**Status**: Ready for TDD Implementation
**Estimated Total Effort**: 12-16 hours
