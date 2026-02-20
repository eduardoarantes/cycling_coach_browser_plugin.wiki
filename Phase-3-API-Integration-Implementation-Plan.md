# Phase 3: API Integration - Implementation Plan

**Parent Issue**: [#1 - Create TrainingPeaks browser plugin for workout library access](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/1)
**Parent Architecture**: [Issue-1-TrainingPeaks-Plugin-Architecture](Issue-1-TrainingPeaks-Plugin-Architecture)
**Main Implementation Plan**: [Implementation-Plan](Implementation-Plan)
**Phase**: 3 - API Integration
**Version**: 1.0
**Date**: 2026-02-20
**Status**: Ready for Implementation

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Current Project State](#current-project-state)
- [Phase 3 Overview](#phase-3-overview)
- [Architecture Overview](#architecture-overview)
- [Implementation Strategy](#implementation-strategy)
- [Sub-Task Breakdown](#sub-task-breakdown)
- [API Integration Details](#api-integration-details)
- [Testing Strategy](#testing-strategy)
- [Risk Assessment](#risk-assessment)
- [Success Criteria](#success-criteria)

---

## Executive Summary

Phase 3 implements the API integration layer that enables the extension to fetch and display TrainingPeaks workout library data. This phase builds upon the completed authentication system (Phase 2) and prepares the foundation for UI development (Phase 4).

### What This Phase Delivers

1. **TypeScript Type System**: Complete type definitions for all TrainingPeaks API endpoints
2. **Runtime Validation**: Zod schemas ensuring data integrity at runtime
3. **API Service Layer**: Clean abstraction over TrainingPeaks API in the background worker
4. **Message Protocol**: Extended message types for API communication
5. **React Query Setup**: Server state management with caching and optimistic updates
6. **Custom Hooks**: Data-fetching hooks that encapsulate API complexity
7. **Comprehensive Tests**: Unit tests for all services with >90% coverage

### Key Design Decisions

**API Calls in Background Worker**: All TrainingPeaks API requests execute in the background service worker, which has `host_permissions` to bypass CORS restrictions. The popup communicates via Chrome messaging.

**Two-Layer Type Safety**: TypeScript provides compile-time safety, while Zod schemas validate runtime data from external APIs (defense against API changes).

**React Query for Server State**: Separates server state (library data) from client state (UI state), providing automatic caching, background refetching, and optimistic updates.

**Service Layer Pattern**: Business logic isolated in pure functions, testable independently of Chrome APIs and React.

---

## Current Project State

### Completed (Phases 1-2)

**Phase 1: Foundation**
- ✅ Vite + TypeScript + React setup
- ✅ Chrome Extension Manifest V3 configured
- ✅ Tailwind CSS with PostCSS
- ✅ Development tooling (ESLint, Prettier, Husky)
- ✅ Testing infrastructure (Vitest, Playwright)

**Phase 2: Authentication**
- ✅ Content script token interception (MAIN world injection)
- ✅ Background service worker with message handler
- ✅ Storage service with Zod validation
- ✅ Auth service with 24-hour expiration logic
- ✅ Zustand auth store
- ✅ AuthStatus UI component
- ✅ 22 unit tests with 100% coverage

### Git Analysis

```bash
Current branch: main
No upstream changes (clean slate for Phase 3)
Modified files: All from Phase 2 implementation
New files ready for Phase 3:
  - src/background/api/ (empty directory)
  - src/services/ (authService, storageService exist)
  - src/types/ (index.ts with message types)
  - src/schemas/ (storage.schema.ts exists)
```

### Project Structure

```
cycling_coach_browser_plugin/
├── src/
│   ├── background/
│   │   ├── api/                    ← PHASE 3: API client implementations
│   │   ├── index.ts                ← Service worker entry
│   │   └── messageHandler.ts       ← PHASE 3: Extend message types
│   ├── services/
│   │   ├── authService.ts          ✅ Complete
│   │   ├── storageService.ts       ✅ Complete
│   │   └── apiService.ts           ← PHASE 3: New API abstraction
│   ├── store/
│   │   └── authStore.ts            ✅ Complete
│   ├── hooks/
│   │   ├── useAuth.ts              ✅ Complete
│   │   ├── useUser.ts              ← PHASE 3: New hook
│   │   ├── useLibraries.ts         ← PHASE 3: New hook
│   │   └── useLibraryItems.ts      ← PHASE 3: New hook
│   ├── schemas/
│   │   ├── storage.schema.ts       ✅ Complete
│   │   ├── user.schema.ts          ← PHASE 3: New schema
│   │   ├── library.schema.ts       ← PHASE 3: New schema
│   │   └── api.schema.ts           ← PHASE 3: New schema
│   ├── types/
│   │   ├── index.ts                ← PHASE 3: Extend message types
│   │   └── api.types.ts            ← PHASE 3: New API types
│   └── utils/
│       ├── constants.ts            ← PHASE 3: Add API constants
│       ├── logger.ts               ✅ Complete
│       └── queryClient.ts          ← PHASE 3: React Query setup
├── tests/
│   ├── unit/
│   │   └── services/
│   │       ├── authService.test.ts     ✅ Complete (100% coverage)
│   │       ├── storageService.test.ts  ✅ Complete (100% coverage)
│   │       └── apiService.test.ts      ← PHASE 3: New tests
│   └── setup.ts                    ← PHASE 3: Add React Query mocks
```

---

## Phase 3 Overview

### Implementation Flow

```mermaid
graph TD
    A[Sub-task 3.1: Types & Schemas] --> B[Sub-task 3.2: API Service Layer]
    B --> C[Sub-task 3.3: React Query Setup]
    C --> D[Sub-task 3.4: Custom Hooks]

    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style C fill:#fff4e1
    style D fill:#fff4e1
```

**Sequential Dependencies**:
1. Types & schemas must be defined before API service can use them
2. API service must exist before React Query hooks can call it
3. React Query must be configured before custom hooks can use it
4. Custom hooks complete the phase, ready for UI development

### Time Estimates

| Sub-task | Description | Estimated Time | Priority |
|----------|-------------|----------------|----------|
| 3.1 | TypeScript Types & Zod Schemas | 3-4 hours | Critical |
| 3.2 | API Service Layer | 5-6 hours | Critical |
| 3.3 | React Query Configuration | 2-3 hours | High |
| 3.4 | Custom Query Hooks | 3-4 hours | High |
| **Total** | | **13-17 hours** | |

---

## Architecture Overview

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant UI as Popup UI (React)
    participant Hook as Custom Hook (useLibraries)
    participant Query as React Query
    participant BG as Background Worker
    participant API as TrainingPeaks API

    UI->>Hook: Call useLibraries()
    Hook->>Query: useQuery(['libraries'])
    Query->>Query: Check cache

    alt Cache Hit
        Query-->>Hook: Return cached data
        Hook-->>UI: Render libraries
    else Cache Miss
        Query->>BG: sendMessage(GET_LIBRARIES)
        BG->>API: GET /exerciselibrary/v2/libraries
        API-->>BG: JSON response
        BG->>BG: Validate with Zod
        BG-->>Query: Return validated data
        Query->>Query: Cache data
        Query-->>Hook: Return data
        Hook-->>UI: Render libraries
    end
```

### Layer Responsibilities

**UI Layer** (`src/popup/`)
- Renders components
- Calls custom hooks
- Handles user interactions
- No direct API calls

**Hook Layer** (`src/hooks/`)
- Wraps React Query hooks
- Provides typed data to UI
- Handles loading/error states
- Manages data refetching

**Query Layer** (React Query)
- Manages server state cache
- Handles background refetching
- Provides optimistic updates
- Manages stale-while-revalidate

**Service Layer** (`src/services/`)
- Sends messages to background worker
- Receives responses
- Handles errors
- Pure business logic

**Background Worker** (`src/background/`)
- Executes API requests
- Validates responses with Zod
- Manages authentication headers
- Has host_permissions (bypasses CORS)

**External API** (TrainingPeaks)
- REST API endpoints
- Bearer token authentication
- JSON responses

---

## Implementation Strategy

### Clean Code Principles Applied

**SOLID**
- **Single Responsibility**: Each service handles one API domain
- **Open/Closed**: Extend via new services, not modifying existing
- **Liskov Substitution**: All API services follow same interface pattern
- **Interface Segregation**: Separate schemas for each endpoint
- **Dependency Inversion**: UI depends on hooks, not API implementations

**DRY (Don't Repeat Yourself)**
- Shared base API client for common fetch logic
- Reusable Zod schema compositions
- Single source of truth for API types

**KISS (Keep It Simple, Stupid)**
- Native `fetch` API (no axios/superagent overhead)
- Minimal abstractions
- Clear naming conventions

**YAGNI (You Aren't Gonna Need It)**
- Only implement 3 endpoints needed for Milestone 1
- No pagination (yet)
- No advanced caching strategies (React Query defaults suffice)

### TypeScript Best Practices (Matt Pocock Style)

**Type Inference Over Explicit Types**
```typescript
// ✅ Good: Infer from Zod schema
export const UserSchema = z.object({ ... });
export type User = z.infer<typeof UserSchema>;

// ❌ Bad: Duplicate definitions
export type User = { ... };
export const UserSchema = z.object({ ... });
```

**Discriminated Unions for Messages**
```typescript
// ✅ Good: Exhaustive type checking
type APIMessage =
  | { type: 'GET_USER'; userId: number }
  | { type: 'GET_LIBRARIES' }
  | { type: 'GET_LIBRARY_ITEMS'; libraryId: number };

function handleMessage(msg: APIMessage) {
  switch (msg.type) {
    case 'GET_USER':
      return msg.userId; // ✅ TypeScript knows this exists
    case 'GET_LIBRARIES':
      return msg.userId; // ❌ TypeScript error!
  }
}
```

**Const Assertions for Literal Types**
```typescript
export const API_ENDPOINTS = {
  USER: '/users/v3/user',
  LIBRARIES: '/exerciselibrary/v2/libraries',
} as const;

type Endpoint = typeof API_ENDPOINTS[keyof typeof API_ENDPOINTS];
// Type: "/users/v3/user" | "/exerciselibrary/v2/libraries"
```

### Error Handling Strategy

**Three Error Boundaries**

1. **Network Errors** (Background Worker)
   - Retry 2 times with exponential backoff
   - Log errors with context
   - Return error response to popup

2. **Validation Errors** (Zod)
   - Log schema validation failures
   - Provide fallback/default data where safe
   - Alert developers to API changes

3. **Authentication Errors** (401)
   - Clear invalid token
   - Update auth store
   - Redirect user to re-authenticate

**Error Response Pattern**
```typescript
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

// Background worker returns Result type
// React Query hooks handle error state
// UI displays user-friendly messages
```

---

## Sub-Task Breakdown

### Sub-task 3.1: TypeScript Types & Zod Schemas

**Goal**: Create type-safe contracts for all TrainingPeaks API interactions

**Files to Create**:
- `src/types/api.types.ts`
- `src/schemas/user.schema.ts`
- `src/schemas/library.schema.ts`
- `src/schemas/api.schema.ts`
- `tests/unit/schemas/api.schema.test.ts`

**Implementation Details**:

**1. API Response Types** (`src/types/api.types.ts`)

```typescript
/**
 * TrainingPeaks API type definitions
 * Based on sample responses: user.json, library_list.json, library_data.json
 */

// User API Response
export interface UserProfile {
  userId: number;
  email: string;
  firstName: string;
  lastName: string;
  timeZone: string;
}

export interface UserApiResponse {
  user: UserProfile;
}

// Libraries API Response
export interface Library {
  id: number;
  name: string;
  ownerId: number;
  ownerName: string;
  itemCount?: number;
  isShared: boolean;
}

export interface LibrariesApiResponse {
  libraries: Library[];
}

// Library Items API Response
export interface LibraryItem {
  id: number;
  name: string;
  description: string;
  type: string; // 'workout' | 'note' | etc.
  duration?: number; // seconds
  distance?: number; // meters
}

export interface LibraryItemsApiResponse {
  items: LibraryItem[];
}

// API Error Response
export interface ApiErrorResponse {
  error: string;
  message: string;
  statusCode: number;
}
```

**2. Zod Schemas** (`src/schemas/user.schema.ts`)

```typescript
import { z } from 'zod';

export const UserProfileSchema = z.object({
  userId: z.number(),
  email: z.string().email(),
  firstName: z.string(),
  lastName: z.string(),
  timeZone: z.string(),
});

export const UserApiResponseSchema = z.object({
  user: UserProfileSchema,
});

export type UserProfile = z.infer<typeof UserProfileSchema>;
export type UserApiResponse = z.infer<typeof UserApiResponseSchema>;
```

**3. Library Schemas** (`src/schemas/library.schema.ts`)

```typescript
import { z } from 'zod';

export const LibrarySchema = z.object({
  id: z.number(),
  name: z.string(),
  ownerId: z.number(),
  ownerName: z.string(),
  itemCount: z.number().optional(),
  isShared: z.boolean(),
});

export const LibrariesApiResponseSchema = z.object({
  libraries: z.array(LibrarySchema),
});

export const LibraryItemSchema = z.object({
  id: z.number(),
  name: z.string(),
  description: z.string(),
  type: z.string(),
  duration: z.number().optional(),
  distance: z.number().optional(),
});

export const LibraryItemsApiResponseSchema = z.object({
  items: z.array(LibraryItemSchema),
});

export type Library = z.infer<typeof LibrarySchema>;
export type LibrariesApiResponse = z.infer<typeof LibrariesApiResponseSchema>;
export type LibraryItem = z.infer<typeof LibraryItemSchema>;
export type LibraryItemsApiResponse = z.infer<typeof LibraryItemsApiResponseSchema>;
```

**4. Extended Message Types** (`src/types/index.ts`)

```typescript
// Add to existing RuntimeMessage union
export interface GetUserMessage {
  type: 'GET_USER';
}

export interface GetLibrariesMessage {
  type: 'GET_LIBRARIES';
}

export interface GetLibraryItemsMessage {
  type: 'GET_LIBRARY_ITEMS';
  libraryId: number;
}

export type RuntimeMessage =
  | TokenFoundMessage
  | GetTokenMessage
  | ClearTokenMessage
  | ValidateTokenMessage
  | GetUserMessage
  | GetLibrariesMessage
  | GetLibraryItemsMessage;
```

**Acceptance Criteria**:
- [ ] All API response types defined
- [ ] Zod schemas validate sample JSON data (user.json, library_list.json, library_data.json)
- [ ] Type inference working correctly
- [ ] Schema tests achieve 100% coverage
- [ ] Clear validation error messages
- [ ] No `any` types used

**Testing Approach**:
```typescript
describe('UserApiResponseSchema', () => {
  it('should validate correct user response', () => {
    const validData = {
      user: {
        userId: 123,
        email: 'user@example.com',
        firstName: 'John',
        lastName: 'Doe',
        timeZone: 'America/New_York',
      },
    };

    expect(() => UserApiResponseSchema.parse(validData)).not.toThrow();
  });

  it('should reject invalid email', () => {
    const invalidData = {
      user: {
        userId: 123,
        email: 'not-an-email',
        firstName: 'John',
        lastName: 'Doe',
        timeZone: 'America/New_York',
      },
    };

    expect(() => UserApiResponseSchema.parse(invalidData)).toThrow();
  });
});
```

---

### Sub-task 3.2: API Service Layer

**Goal**: Implement robust API client in background worker with error handling and validation

**Files to Create**:
- `src/background/api/trainingPeaks.ts`
- `src/background/api/types.ts`
- `src/services/apiService.ts`
- `tests/unit/services/apiService.test.ts`

**Implementation Details**:

**1. Background API Client** (`src/background/api/trainingPeaks.ts`)

```typescript
import { API_BASE_URL } from '@/utils/constants';
import { logger } from '@/utils/logger';
import {
  UserApiResponseSchema,
  LibrariesApiResponseSchema,
  LibraryItemsApiResponseSchema,
} from '@/schemas';
import type {
  UserApiResponse,
  LibrariesApiResponse,
  LibraryItemsApiResponse,
} from '@/types/api.types';

/**
 * Base API client with authentication and error handling
 */
async function apiRequest<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<T> {
  // Get auth token from storage
  const data = await chrome.storage.local.get(['auth_token']);
  const token = data.auth_token as string | undefined;

  if (!token) {
    throw new Error('No authentication token available');
  }

  const url = `${API_BASE_URL}${endpoint}`;
  logger.info(`API Request: ${endpoint}`);

  try {
    const response = await fetch(url, {
      ...options,
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });

    if (!response.ok) {
      if (response.status === 401) {
        // Clear invalid token
        await chrome.storage.local.remove(['auth_token', 'token_timestamp']);
        logger.warn('Token invalid (401), cleared from storage');
        throw new Error('Authentication failed. Please log in again.');
      }

      const errorText = await response.text();
      logger.error(`API Error (${response.status}):`, errorText);
      throw new Error(`API request failed: ${response.status}`);
    }

    const json = await response.json();
    logger.info(`API Response: ${endpoint} succeeded`);
    return json as T;
  } catch (error) {
    logger.error('API Request failed:', error);
    throw error;
  }
}

/**
 * Get user profile information
 * GET /users/v3/user
 */
export async function getUserInfo(): Promise<UserApiResponse> {
  const response = await apiRequest<unknown>('/users/v3/user');

  // Validate with Zod schema
  try {
    return UserApiResponseSchema.parse(response);
  } catch (error) {
    logger.error('User API response validation failed:', error);
    throw new Error('Invalid user data received from API');
  }
}

/**
 * Get all exercise libraries
 * GET /exerciselibrary/v2/libraries
 */
export async function getLibraries(): Promise<LibrariesApiResponse> {
  const response = await apiRequest<unknown>('/exerciselibrary/v2/libraries');

  try {
    return LibrariesApiResponseSchema.parse(response);
  } catch (error) {
    logger.error('Libraries API response validation failed:', error);
    throw new Error('Invalid library data received from API');
  }
}

/**
 * Get items from a specific library
 * GET /exerciselibrary/v2/libraries/{id}/items
 */
export async function getLibraryItems(
  libraryId: number
): Promise<LibraryItemsApiResponse> {
  const response = await apiRequest<unknown>(
    `/exerciselibrary/v2/libraries/${libraryId}/items`
  );

  try {
    return LibraryItemsApiResponseSchema.parse(response);
  } catch (error) {
    logger.error('Library items API response validation failed:', error);
    throw new Error('Invalid library items data received from API');
  }
}
```

**2. API Service (Popup Context)** (`src/services/apiService.ts`)

```typescript
import type {
  UserApiResponse,
  LibrariesApiResponse,
  LibraryItemsApiResponse,
} from '@/types/api.types';
import { logger } from '@/utils/logger';

/**
 * Get user information via background worker
 */
export async function getUserInfo(): Promise<UserApiResponse> {
  logger.info('Requesting user info from background...');

  const response = await chrome.runtime.sendMessage({
    type: 'GET_USER',
  }) as UserApiResponse;

  return response;
}

/**
 * Get all libraries via background worker
 */
export async function getLibraries(): Promise<LibrariesApiResponse> {
  logger.info('Requesting libraries from background...');

  const response = await chrome.runtime.sendMessage({
    type: 'GET_LIBRARIES',
  }) as LibrariesApiResponse;

  return response;
}

/**
 * Get library items via background worker
 */
export async function getLibraryItems(
  libraryId: number
): Promise<LibraryItemsApiResponse> {
  logger.info(`Requesting library items for library ${libraryId}...`);

  const response = await chrome.runtime.sendMessage({
    type: 'GET_LIBRARY_ITEMS',
    libraryId,
  }) as LibraryItemsApiResponse;

  return response;
}
```

**3. Message Handler Extension** (`src/background/messageHandler.ts`)

```typescript
// Add to existing message handler

import * as trainingPeaksApi from './api/trainingPeaks';

// Add to handleMessage switch statement
case 'GET_USER':
  return await trainingPeaksApi.getUserInfo();

case 'GET_LIBRARIES':
  return await trainingPeaksApi.getLibraries();

case 'GET_LIBRARY_ITEMS':
  if (!('libraryId' in message)) {
    return { success: false, error: 'libraryId required' };
  }
  return await trainingPeaksApi.getLibraryItems(message.libraryId);
```

**Acceptance Criteria**:
- [ ] All 3 endpoints implemented and working
- [ ] Responses validated with Zod schemas
- [ ] 401 errors clear token and throw clear error
- [ ] Network errors throw descriptive errors
- [ ] Service tests achieve >90% coverage
- [ ] API calls logged with appropriate detail
- [ ] No token leakage in logs (production mode)

**Testing Approach**:
```typescript
describe('apiService', () => {
  describe('getLibraries', () => {
    it('should return libraries from background worker', async () => {
      // Mock chrome.runtime.sendMessage
      const mockResponse = {
        libraries: [
          { id: 1, name: 'My Library', ownerId: 123, ownerName: 'John', isShared: false },
        ],
      };

      chrome.runtime.sendMessage = vi.fn().mockResolvedValue(mockResponse);

      const result = await apiService.getLibraries();

      expect(result).toEqual(mockResponse);
      expect(chrome.runtime.sendMessage).toHaveBeenCalledWith({
        type: 'GET_LIBRARIES',
      });
    });
  });
});
```

---

### Sub-task 3.3: React Query Configuration

**Goal**: Set up TanStack Query for server state management with appropriate caching

**Files to Create**:
- `src/utils/queryClient.ts`
- Update `src/popup/main.tsx`
- Update `tests/setup.ts`

**Implementation Details**:

**1. Query Client Setup** (`src/utils/queryClient.ts`)

```typescript
import { QueryClient } from '@tanstack/react-query';
import { logger } from './logger';

/**
 * React Query client configuration
 *
 * Caching Strategy:
 * - staleTime: 5 minutes - Data considered fresh for 5 min
 * - cacheTime: 10 minutes - Unused data kept in cache for 10 min
 * - retry: 2 - Retry failed requests twice
 * - refetchOnWindowFocus: false - Don't refetch when popup reopens
 */
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      gcTime: 10 * 60 * 1000, // 10 minutes (formerly cacheTime)
      retry: 2,
      refetchOnWindowFocus: false,
      refetchOnReconnect: true,
    },
    mutations: {
      retry: 1,
    },
  },
  logger: {
    log: (...args) => logger.debug('React Query:', ...args),
    warn: (...args) => logger.warn('React Query:', ...args),
    error: (...args) => logger.error('React Query:', ...args),
  },
});
```

**2. App Provider Setup** (`src/popup/main.tsx`)

```typescript
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { queryClient } from '@/utils/queryClient';
import App from './App';
import './styles/globals.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      {import.meta.env.DEV && <ReactQueryDevtools initialIsOpen={false} />}
    </QueryClientProvider>
  </StrictMode>
);
```

**3. Test Setup** (`tests/setup.ts`)

```typescript
// Add to existing setup

import { QueryClient } from '@tanstack/react-query';

// Create test query client with no retries
export function createTestQueryClient(): QueryClient {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
        gcTime: 0,
      },
      mutations: {
        retry: false,
      },
    },
    logger: {
      log: () => {},
      warn: () => {},
      error: () => {},
    },
  });
}
```

**Acceptance Criteria**:
- [ ] QueryClient configured with sensible defaults
- [ ] App wrapped with QueryClientProvider
- [ ] DevTools available in development mode only
- [ ] Cache working correctly (verified manually)
- [ ] Retry logic functioning (tested with network errors)
- [ ] Test utilities available for component tests

---

### Sub-task 3.4: Custom Query Hooks

**Goal**: Create React Query hooks for each API endpoint with proper typing

**Files to Create**:
- `src/hooks/useUser.ts`
- `src/hooks/useLibraries.ts`
- `src/hooks/useLibraryItems.ts`
- `tests/unit/hooks/useLibraries.test.ts`

**Implementation Details**:

**1. useUser Hook** (`src/hooks/useUser.ts`)

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import * as apiService from '@/services/apiService';
import type { UserApiResponse } from '@/types/api.types';

/**
 * Fetch user profile information
 *
 * @returns React Query result with user data
 */
export function useUser(): UseQueryResult<UserApiResponse, Error> {
  return useQuery({
    queryKey: ['user'],
    queryFn: () => apiService.getUserInfo(),
    staleTime: 10 * 60 * 1000, // 10 minutes (user data changes rarely)
  });
}
```

**2. useLibraries Hook** (`src/hooks/useLibraries.ts`)

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import * as apiService from '@/services/apiService';
import type { LibrariesApiResponse } from '@/types/api.types';

/**
 * Fetch all exercise libraries
 *
 * @returns React Query result with libraries data
 */
export function useLibraries(): UseQueryResult<LibrariesApiResponse, Error> {
  return useQuery({
    queryKey: ['libraries'],
    queryFn: () => apiService.getLibraries(),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}
```

**3. useLibraryItems Hook** (`src/hooks/useLibraryItems.ts`)

```typescript
import { useQuery, type UseQueryResult } from '@tanstack/react-query';
import * as apiService from '@/services/apiService';
import type { LibraryItemsApiResponse } from '@/types/api.types';

/**
 * Fetch items from a specific library
 *
 * @param libraryId - The ID of the library to fetch items from
 * @param options - Additional query options
 * @returns React Query result with library items data
 */
export function useLibraryItems(
  libraryId: number | null,
  options?: { enabled?: boolean }
): UseQueryResult<LibraryItemsApiResponse, Error> {
  return useQuery({
    queryKey: ['library-items', libraryId],
    queryFn: () => {
      if (libraryId === null) {
        throw new Error('Library ID is required');
      }
      return apiService.getLibraryItems(libraryId);
    },
    enabled: libraryId !== null && (options?.enabled ?? true),
    staleTime: 3 * 60 * 1000, // 3 minutes
  });
}
```

**Usage Example in Component**:

```typescript
import { useLibraries } from '@/hooks/useLibraries';

export function LibraryList() {
  const { data, isLoading, error, refetch } = useLibraries();

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} onRetry={refetch} />;

  return (
    <ul>
      {data.libraries.map(lib => (
        <li key={lib.id}>{lib.name}</li>
      ))}
    </ul>
  );
}
```

**Acceptance Criteria**:
- [ ] All hooks return properly typed data
- [ ] Loading states managed automatically
- [ ] Error states handled gracefully
- [ ] Data cached with appropriate stale times
- [ ] Hooks integrate smoothly in components
- [ ] TypeScript autocomplete working perfectly

**Testing Approach**:
```typescript
import { renderHook, waitFor } from '@testing-library/react';
import { QueryClientProvider } from '@tanstack/react-query';
import { useLibraries } from './useLibraries';
import { createTestQueryClient } from '../tests/setup';

describe('useLibraries', () => {
  it('should fetch libraries successfully', async () => {
    const queryClient = createTestQueryClient();
    const wrapper = ({ children }) => (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );

    const { result } = renderHook(() => useLibraries(), { wrapper });

    await waitFor(() => expect(result.current.isSuccess).toBe(true));

    expect(result.current.data).toHaveProperty('libraries');
  });
});
```

---

## API Integration Details

### TrainingPeaks API Endpoints

**Base URL**: `https://tpapi.trainingpeaks.com`

**Authentication**: Bearer token (already stored via Phase 2)

#### 1. Get User Profile

**Endpoint**: `GET /users/v3/user`

**Headers**:
```
Authorization: Bearer {token}
Content-Type: application/json
```

**Response** (200 OK):
```json
{
  "user": {
    "userId": 123456,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "timeZone": "America/New_York"
  }
}
```

**Error** (401 Unauthorized):
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired token",
  "statusCode": 401
}
```

#### 2. Get Exercise Libraries

**Endpoint**: `GET /exerciselibrary/v2/libraries`

**Headers**: Same as above

**Response** (200 OK):
```json
{
  "libraries": [
    {
      "id": 789,
      "name": "My Cycling Workouts",
      "ownerId": 123456,
      "ownerName": "John Doe",
      "itemCount": 25,
      "isShared": false
    },
    {
      "id": 790,
      "name": "Shared Team Library",
      "ownerId": 999,
      "ownerName": "Coach Smith",
      "itemCount": 50,
      "isShared": true
    }
  ]
}
```

#### 3. Get Library Items

**Endpoint**: `GET /exerciselibrary/v2/libraries/{libraryId}/items`

**Headers**: Same as above

**Response** (200 OK):
```json
{
  "items": [
    {
      "id": 1001,
      "name": "Tempo Intervals",
      "description": "4x10min @ FTP",
      "type": "workout",
      "duration": 3600,
      "distance": null
    },
    {
      "id": 1002,
      "name": "Recovery Ride",
      "description": "Easy spin 60min",
      "type": "workout",
      "duration": 3600,
      "distance": 30000
    }
  ]
}
```

### API Error Handling Matrix

| Status Code | Meaning | Action | User Message |
|-------------|---------|--------|--------------|
| 200 | Success | Validate with Zod, return data | - |
| 401 | Unauthorized | Clear token, update auth store | "Please log in to TrainingPeaks again" |
| 403 | Forbidden | Log error, show message | "You don't have permission to access this resource" |
| 404 | Not Found | Log error, show message | "The requested data could not be found" |
| 429 | Rate Limited | Retry after delay | "Too many requests. Please wait a moment." |
| 500 | Server Error | Retry with backoff | "TrainingPeaks is experiencing issues. Retrying..." |
| Network Error | No connection | Retry with backoff | "Unable to connect. Check your internet connection." |

---

## Testing Strategy

### Test Coverage Goals

| Layer | Target Coverage | Current Coverage |
|-------|----------------|------------------|
| Services | >90% | 100% (Phase 2) |
| Schemas | 100% | 0% (Phase 3) |
| Background API | >90% | 0% (Phase 3) |
| Hooks | >80% | 0% (Phase 3) |
| Overall | >85% | N/A |

### Unit Test Strategy

**Schema Tests** (100% coverage required)
- Valid data passes validation
- Invalid data throws descriptive errors
- Optional fields work correctly
- Edge cases (empty arrays, null values)

**API Service Tests** (>90% coverage)
- Successful API calls return validated data
- 401 errors clear token
- Network errors throw and retry
- Zod validation catches malformed responses

**Hook Tests** (>80% coverage)
- Data fetches successfully
- Loading states update correctly
- Errors propagate to UI
- Caching works as expected

### Integration Testing (Phase 5)

Deferred to Phase 5 (E2E with Playwright):
- Test with real TrainingPeaks session
- Verify token interception → API call flow
- Test error recovery scenarios
- Performance testing

---

## Risk Assessment

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| API schema changes | Medium | High | Zod validation will catch changes; log errors to detect quickly |
| CORS issues | Low | Medium | Background worker has host_permissions; already tested in Phase 2 |
| Token expiration mid-session | Medium | Low | React Query retry logic handles 401; user prompted to re-auth |
| Rate limiting | Low | Medium | Implement exponential backoff; cache aggressively with React Query |
| Network instability | Medium | Medium | Retry logic (2 attempts); clear error messages to user |

### Implementation Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Type mismatches with API | Medium | High | Start with sample JSON validation; comprehensive schema tests |
| React Query learning curve | Low | Low | Well-documented; follow official patterns |
| Message passing complexity | Low | Medium | Extend existing working pattern from Phase 2 |
| Test coverage gaps | Medium | Medium | TDD approach; run coverage on every commit |

### Mitigation Strategies

**API Changes Detection**:
- Zod validation errors logged with full context
- Version API types/schemas for future compatibility
- Monitor TrainingPeaks API for announcements

**Development Best Practices**:
- Small, focused commits
- Run tests before every commit (pre-commit hook)
- Peer review via GitHub (self-review acceptable for solo project)
- Continuous integration (Phase 5)

---

## Success Criteria

### Functional Requirements

- [ ] User profile data fetches and displays correctly
- [ ] Libraries list fetches and displays correctly
- [ ] Library items fetch when library selected
- [ ] Authentication errors clear token and prompt re-login
- [ ] Network errors show retry option
- [ ] All API responses validated with Zod schemas

### Non-Functional Requirements

- [ ] API calls complete in <2s under normal network conditions
- [ ] No memory leaks from React Query cache
- [ ] Console errors only for genuine failures (no noise)
- [ ] TypeScript compilation with 0 errors
- [ ] ESLint passes with 0 warnings
- [ ] Test coverage >85% overall, >90% for services

### Developer Experience

- [ ] TypeScript autocomplete works perfectly for all hooks
- [ ] Zod validation errors are clear and actionable
- [ ] React Query DevTools show cache state clearly
- [ ] Easy to add new API endpoints (copy existing pattern)
- [ ] Tests run quickly (<5s for unit tests)

### Code Quality

- [ ] No `any` types
- [ ] No `@ts-ignore` or `@ts-expect-error`
- [ ] All functions have JSDoc comments
- [ ] Consistent naming conventions
- [ ] DRY principles followed
- [ ] SOLID principles applied

---

## Next Steps After Phase 3

Once Phase 3 is complete, the project will be ready for:

**Phase 4: UI Development** (Issues #14-18)
- Tailwind CSS configuration
- LibraryList component using `useLibraries()` hook
- LibraryCard component
- Loading and error state components
- Main popup integration

**Phase 5: Testing Infrastructure** (Issues #19-24)
- Component tests with React Testing Library
- E2E tests with Playwright
- CI/CD pipeline
- Code coverage enforcement

**Phase 6: Distribution** (Issues #25-30)
- Production build optimization
- Chrome Web Store listing
- Documentation
- Final QA and release

---

## Implementation Checklist

### Pre-Implementation

- [ ] Review Phase 2 implementation (authentication system)
- [ ] Ensure development environment working (`make dev`)
- [ ] Review sample API responses (user.json, library_list.json, library_data.json)
- [ ] Read TrainingPeaks API documentation (if available)

### During Implementation

**Sub-task 3.1: Types & Schemas**
- [ ] Create `src/types/api.types.ts`
- [ ] Create `src/schemas/user.schema.ts`
- [ ] Create `src/schemas/library.schema.ts`
- [ ] Create `src/schemas/api.schema.ts`
- [ ] Extend `src/types/index.ts` with new message types
- [ ] Write schema tests
- [ ] Validate against sample JSON files
- [ ] Run `make test-unit` (all passing)
- [ ] Run `make type-check` (0 errors)

**Sub-task 3.2: API Service Layer**
- [ ] Create `src/background/api/trainingPeaks.ts`
- [ ] Implement `getUserInfo()` endpoint
- [ ] Implement `getLibraries()` endpoint
- [ ] Implement `getLibraryItems()` endpoint
- [ ] Create `src/services/apiService.ts`
- [ ] Extend `src/background/messageHandler.ts`
- [ ] Write API service tests
- [ ] Test with real TrainingPeaks session (manual)
- [ ] Run `make test-unit` (>90% coverage for services)
- [ ] Run `make lint` (0 warnings)

**Sub-task 3.3: React Query Setup**
- [ ] Create `src/utils/queryClient.ts`
- [ ] Update `src/popup/main.tsx` with QueryClientProvider
- [ ] Update `tests/setup.ts` with test query client
- [ ] Install React Query DevTools
- [ ] Test query caching manually
- [ ] Verify DevTools in development mode
- [ ] Run `make dev` and check for errors

**Sub-task 3.4: Custom Hooks**
- [ ] Create `src/hooks/useUser.ts`
- [ ] Create `src/hooks/useLibraries.ts`
- [ ] Create `src/hooks/useLibraryItems.ts`
- [ ] Write hook tests
- [ ] Test hooks in a sample component
- [ ] Verify TypeScript autocomplete
- [ ] Run `make test-unit` (>80% coverage for hooks)
- [ ] Run `make type-check` (0 errors)

### Post-Implementation

- [ ] Run full test suite: `make test-unit`
- [ ] Check coverage: `make coverage` (>85% overall)
- [ ] Run linter: `make lint` (0 warnings)
- [ ] Type check: `make type-check` (0 errors)
- [ ] Manual testing with real TrainingPeaks account
- [ ] Update CLAUDE.md if patterns changed
- [ ] Commit with conventional commit message
- [ ] Push to GitHub
- [ ] Mark all Phase 3 sub-tasks as complete

---

## Appendix: Code Snippets

### Example API Service Test

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import * as apiService from '@/services/apiService';

describe('apiService', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe('getLibraries', () => {
    it('should return libraries from background worker', async () => {
      const mockLibraries = {
        libraries: [
          {
            id: 1,
            name: 'Test Library',
            ownerId: 123,
            ownerName: 'Test User',
            itemCount: 10,
            isShared: false,
          },
        ],
      };

      chrome.runtime.sendMessage = vi.fn().mockResolvedValue(mockLibraries);

      const result = await apiService.getLibraries();

      expect(result).toEqual(mockLibraries);
      expect(chrome.runtime.sendMessage).toHaveBeenCalledWith({
        type: 'GET_LIBRARIES',
      });
    });

    it('should handle errors from background worker', async () => {
      chrome.runtime.sendMessage = vi.fn().mockRejectedValue(
        new Error('Network error')
      );

      await expect(apiService.getLibraries()).rejects.toThrow('Network error');
    });
  });
});
```

### Example Component Using Hooks

```typescript
import type { ReactElement } from 'react';
import { useLibraries } from '@/hooks/useLibraries';

export function LibraryList(): ReactElement {
  const { data, isLoading, error, refetch } = useLibraries();

  if (isLoading) {
    return (
      <div className="flex items-center justify-center p-4">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600" />
      </div>
    );
  }

  if (error) {
    return (
      <div className="p-4 text-center">
        <p className="text-red-600 mb-2">Failed to load libraries</p>
        <button
          onClick={() => refetch()}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Retry
        </button>
      </div>
    );
  }

  if (!data || data.libraries.length === 0) {
    return (
      <div className="p-4 text-center text-gray-500">
        No libraries found
      </div>
    );
  }

  return (
    <ul className="divide-y divide-gray-200">
      {data.libraries.map((library) => (
        <li key={library.id} className="p-4 hover:bg-gray-50">
          <h3 className="font-semibold">{library.name}</h3>
          <p className="text-sm text-gray-600">
            by {library.ownerName} • {library.itemCount || 0} items
          </p>
        </li>
      ))}
    </ul>
  );
}
```

---

**End of Phase 3 Implementation Plan**

This plan provides a complete roadmap for implementing the API integration layer. Follow the sub-tasks sequentially, run tests frequently, and maintain high code quality standards throughout.

For questions or clarifications, refer to:
- Main Architecture: [Issue-1-TrainingPeaks-Plugin-Architecture](Issue-1-TrainingPeaks-Plugin-Architecture)
- Main Implementation Plan: [Implementation-Plan](Implementation-Plan)
- CLAUDE.md in project root for coding guidelines
