# Issue #52: Import Training Plans from TrainingPeaks - Architecture & Implementation Plan

**Issue**: [#52 - Import Training Plans from TrainingPeaks](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/52)
**Parent Project**: TrainingPeaks Browser Extension
**Created**: 2026-02-22
**Status**: Ready for Implementation

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Current State Analysis](#current-state-analysis)
- [Architecture Overview](#architecture-overview)
- [Data Models](#data-models)
- [API Integration Strategy](#api-integration-strategy)
- [UI Design](#ui-design)
- [Implementation Strategy](#implementation-strategy)
- [Risk Assessment](#risk-assessment)
- [Testing Approach](#testing-approach)
- [Integration Considerations](#integration-considerations)

---

## Executive Summary

This document provides a comprehensive architecture and implementation plan for extending the TrainingPeaks browser extension to support **Training Plans** in addition to the existing Workout Libraries functionality.

### Key Objectives

1. **Add Training Plans Tab**: Extend the UI to display both Workout Libraries and Training Plans
2. **API Integration**: Implement 4 new API endpoints for training plan data
3. **Calendar Display**: Present plans in a week-based calendar format (Week 1, Week 2, etc.)
4. **Code Reuse**: Leverage existing workout structure models and parsing logic
5. **Resilience**: Handle unknown workout types gracefully with partial data display
6. **Type Safety**: Maintain strong TypeScript typing with Zod validation

### Success Criteria

- Users can view their training plans alongside workout libraries
- Plans display in a relative week-based calendar (Monday start)
- All workout types parse correctly using shared structure logic
- Unknown workout types degrade gracefully showing available metadata
- 100% test coverage for new API services and hooks
- Zero breaking changes to existing library functionality

---

## Current State Analysis

### Existing Functionality (Phases 1-4 Complete)

**Authentication & Token Management**
- ✅ Content script intercepts TrainingPeaks API tokens
- ✅ Background worker stores/validates tokens
- ✅ 24-hour token expiration with auto-refresh

**API Infrastructure**
- ✅ `src/background/api/trainingPeaks.ts` - API client with Zod validation
- ✅ 3 endpoints: User profile, Libraries list, Library items
- ✅ Type-safe message passing with `chrome.runtime.sendMessage`
- ✅ Generic `apiRequest<T>()` helper with error handling

**State Management**
- ✅ Zustand for client state (authentication)
- ✅ React Query for server state (user, libraries, items)
- ✅ Custom hooks: `useUser`, `useLibraries`, `useLibraryItems`
- ✅ Query configuration optimized for Chrome extension context

**UI Components**
- ✅ Single-tab interface showing workout libraries
- ✅ `LibraryCard` - Displays library metadata
- ✅ `WorkoutCard` - Shows workout details (TSS, IF, duration, etc.)
- ✅ `LibraryDetails` - Workout grid with search functionality
- ✅ Loading/error states with graceful degradation

**Testing**
- ✅ 125+ unit tests with 100% coverage
- ✅ Vitest + React Testing Library setup
- ✅ Chrome API mocks in `tests/setup.ts`

### Gaps This Feature Addresses

**Missing Capabilities**:
1. No support for training plans (only libraries)
2. No calendar-based workout display
3. No handling of calendar notes and events
4. No multi-tab navigation in popup UI
5. No date-based organization of workout data

**Required Additions**:
1. 4 new API endpoints (plans, workouts, notes, events)
2. Tab navigation component
3. Week-based calendar grid component
4. Training plan list component
5. Date calculation utilities for relative week display

---

## Architecture Overview

### Extended System Architecture

```mermaid
graph TD
    A[Popup UI] --> B[Tab Navigation]
    B --> C[Workout Libraries Tab]
    B --> D[Training Plans Tab]

    C --> E[LibraryList Component]
    C --> F[LibraryDetails Component]

    D --> G[TrainingPlanList Component]
    D --> H[PlanCalendar Component]

    H --> I[WeekRow Component]
    I --> J[DayCell Component]
    J --> K[WorkoutCard - Reused]
    J --> L[NoteCard - New]
    J --> M[EventCard - New]

    E --> N[useLibraries Hook]
    F --> O[useLibraryItems Hook]
    G --> P[useTrainingPlans Hook]
    H --> Q[usePlanWorkouts Hook]
    H --> R[usePlanNotes Hook]
    H --> S[usePlanEvents Hook]

    N --> T[Background Worker]
    O --> T
    P --> T
    Q --> T
    R --> T
    S --> T

    T --> U[TrainingPeaks API]
```

### Layered Architecture Extension

This feature extends the existing layered architecture:

```
┌─────────────────────────────────────────────────────────┐
│  UI Layer (popup/components/)                           │
│  - NEW: TabNavigation, TrainingPlanList                 │
│  - NEW: PlanCalendar, WeekRow, DayCell                  │
│  - NEW: NoteCard, EventCard                             │
│  - REUSED: WorkoutCard, LoadingSpinner, EmptyState      │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  State Layer (hooks/)                                   │
│  - EXISTING: useAuth, useUser                           │
│  - EXISTING: useLibraries, useLibraryItems              │
│  - NEW: useTrainingPlans, usePlanWorkouts               │
│  - NEW: usePlanNotes, usePlanEvents                     │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Service Layer (background/api/)                        │
│  - EXISTING: fetchUser, fetchLibraries                  │
│  - NEW: fetchTrainingPlans, fetchPlanWorkouts           │
│  - NEW: fetchPlanNotes, fetchPlanEvents                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Data Layer (background/messageHandler.ts)              │
│  - NEW: GET_TRAINING_PLANS message handler              │
│  - NEW: GET_PLAN_WORKOUTS message handler               │
│  - NEW: GET_PLAN_NOTES message handler                  │
│  - NEW: GET_PLAN_EVENTS message handler                 │
└─────────────────────────────────────────────────────────┘
```

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant UI as Popup UI
    participant Hook as usePlanWorkouts
    participant Query as React Query
    participant BG as Background Worker
    participant API as TrainingPeaks API

    User->>UI: Click "Training Plans" tab
    UI->>Hook: Call useTrainingPlans()
    Hook->>Query: useQuery(['trainingPlans'])
    Query->>BG: sendMessage({ type: 'GET_TRAINING_PLANS' })
    BG->>API: GET /plans/v1/plansWithAccess
    API-->>BG: [{ planId, title, weekCount, ... }]
    BG->>BG: Validate with TrainingPlansSchema
    BG-->>Query: { success: true, data: [...] }
    Query-->>UI: Display plan list

    User->>UI: Select plan (planId: 624432)
    UI->>Hook: Call usePlanWorkouts(624432)
    Hook->>Query: useQuery(['plans', 624432, 'workouts'])

    par Fetch All Plan Data in Parallel
        Query->>BG: GET_PLAN_WORKOUTS
        BG->>API: GET /plans/v1/plans/624432/workouts/2010-12-15/2038-09-13
        API-->>BG: [{ workoutId, workoutDay, structure, ... }]

        Query->>BG: GET_PLAN_NOTES
        BG->>API: GET /plans/v1/plans/624432/calendarNote/2010-12-15/2038-09-13
        API-->>BG: [{ id, noteDate, title, description, ... }]

        Query->>BG: GET_PLAN_EVENTS
        BG->>API: GET /plans/v1/plans/624432/events/2010-12-15/2038-09-13
        API-->>BG: [{ id, eventDate, name, eventType, ... }]
    end

    BG-->>Query: All data validated with Zod
    Query->>UI: Calculate week assignments
    UI->>UI: Render calendar grid (Week 1, Week 2, ...)
    UI-->>User: Display calendar with workouts/notes/events
```

---

## Data Models

### 1. Training Plan Metadata

**Source**: `GET /plans/v1/plansWithAccess`

**TypeScript Interface**:
```typescript
interface TrainingPlan {
  planId: number;
  planPersonId: number;
  ownerPersonId: number;
  createdOn: string; // ISO 8601 datetime
  title: string;
  author: string;
  planEmail: string;
  planLanguage: string | null;
  dayCount: number;
  weekCount: number;
  startDate: string; // ISO 8601 datetime
  endDate: string; // ISO 8601 datetime
  workoutCount: number;
  eventCount: number;
  description: string | null;
  planCategory: number;
  subcategory: number | null;
  additionalCriteria: number[] | null;
  eventPlan: boolean;
  eventName: string | null;
  eventDate: string | null;
  forceDate: boolean;
  isDynamic: boolean;
  isPublic: boolean;
  isSearchable: boolean;
  price: number | null;
  customUrl: number;
  hasWeeklyGoals: boolean;
  sampleWeekOne: number | null;
  sampleWeekTwo: number | null;
  planAccess: {
    planAccessId: number;
    personId: number;
    planId: number;
    accessFromPayment: boolean;
    accessFromShare: boolean;
    grantedFromPersonId: number;
    planAccessType: number;
  };
}
```

**Zod Schema**:
```typescript
const PlanAccessSchema = z.object({
  planAccessId: z.number(),
  personId: z.number(),
  planId: z.number(),
  accessFromPayment: z.boolean(),
  accessFromShare: z.boolean(),
  grantedFromPersonId: z.number(),
  planAccessType: z.number(),
});

const TrainingPlanSchema = z.object({
  planId: z.number(),
  planPersonId: z.number(),
  ownerPersonId: z.number(),
  createdOn: z.string(),
  title: z.string(),
  author: z.string(),
  planEmail: z.string(),
  planLanguage: z.string().nullable(),
  dayCount: z.number(),
  weekCount: z.number(),
  startDate: z.string(),
  endDate: z.string(),
  workoutCount: z.number(),
  eventCount: z.number(),
  description: z.string().nullable(),
  planCategory: z.number(),
  subcategory: z.number().nullable(),
  additionalCriteria: z.array(z.number()).nullable(),
  eventPlan: z.boolean(),
  eventName: z.string().nullable(),
  eventDate: z.string().nullable(),
  forceDate: z.boolean(),
  isDynamic: z.boolean(),
  isPublic: z.boolean(),
  isSearchable: z.boolean(),
  price: z.number().nullable(),
  customUrl: z.number(),
  hasWeeklyGoals: z.boolean(),
  sampleWeekOne: z.number().nullable(),
  sampleWeekTwo: z.number().nullable(),
  planAccess: PlanAccessSchema,
});

const TrainingPlansApiResponseSchema = z.array(TrainingPlanSchema);
```

### 2. Plan Workout

**Source**: `GET /plans/v1/plans/{planId}/workouts/{startDate}/{endDate}`

**Key Differences from Library Workouts**:
- Has `workoutDay` (date) instead of being standalone
- Has `athleteId` field
- Shares `structure` format with library workouts

**TypeScript Interface**:
```typescript
interface PlanWorkout {
  workoutId: number;
  athleteId: number;
  title: string;
  workoutTypeValueId: number;
  code: string | null;
  workoutDay: string; // ISO 8601 datetime - key for calendar placement
  startTime: string | null;
  startTimePlanned: string | null;
  // All standard workout metrics (same as LibraryItem)
  distancePlanned: number | null;
  totalTimePlanned: number | null;
  tssPlanned: number | null;
  ifPlanned: number | null;
  velocityPlanned: number | null;
  energyPlanned: number | null;
  elevationGainPlanned: number | null;
  description: string | null;
  coachComments: string | null;
  // Workout structure (SAME FORMAT as library workouts)
  structure: WorkoutStructure | null;
  // Additional fields
  isItAnOr: boolean;
  isHidden: boolean | null;
  completed: boolean | null;
  workoutComments: string | null;
  newComment: string | null;
  hasPrivateWorkoutNoteForCaller: boolean;
  publicSettingValue: number;
  // ... (many more fields, but above are critical)
}
```

**Critical Insight**: The `structure` field uses the **exact same format** as library workouts, allowing complete code reuse for workout parsing and display.

### 3. Calendar Note

**Source**: `GET /plans/v1/plans/{planId}/calendarNote/{startDate}/{endDate}`

**TypeScript Interface**:
```typescript
interface CalendarNote {
  id: number;
  title: string;
  description: string;
  noteDate: string; // ISO 8601 datetime - key for calendar placement
  createdDate: string;
  modifiedDate: string;
  planId: number;
  attachments: Array<{
    // Attachment structure (if any)
  }>;
}
```

**Zod Schema**:
```typescript
const CalendarNoteSchema = z.object({
  id: z.number(),
  title: z.string(),
  description: z.string(),
  noteDate: z.string(),
  createdDate: z.string(),
  modifiedDate: z.string(),
  planId: z.number(),
  attachments: z.array(z.unknown()), // Generic array for attachments
});

const CalendarNotesApiResponseSchema = z.array(CalendarNoteSchema);
```

### 4. Calendar Event

**Source**: `GET /plans/v1/plans/{planId}/events/{startDate}/{endDate}`

**TypeScript Interface**:
```typescript
interface CalendarEvent {
  id: number;
  planId: number;
  eventDate: string; // ISO 8601 datetime - key for calendar placement
  name: string;
  eventType: string; // e.g., "MultisportTriathlon"
  description: string | null;
  comment: string | null;
  distance: number | null;
  distanceUnits: string | null;
  legs: Array<{
    // Event leg details (for multi-sport events)
  }>;
}
```

**Zod Schema**:
```typescript
const CalendarEventSchema = z.object({
  id: z.number(),
  planId: z.number(),
  eventDate: z.string(),
  name: z.string(),
  eventType: z.string(),
  description: z.string().nullable(),
  comment: z.string().nullable(),
  distance: z.number().nullable(),
  distanceUnits: z.string().nullable(),
  legs: z.array(z.unknown()), // Generic array for event legs
});

const CalendarEventsApiResponseSchema = z.array(CalendarEventSchema);
```

### 5. Workout Types Mapping

**Source**: `TP_API_Responses/training_peaks_workouts_types.json`

**Purpose**: Map `workoutTypeValueId` to display names and subtypes

**Key Workout Types**:
```typescript
const WORKOUT_TYPE_MAP = {
  1: 'Swim',
  2: 'Bike',
  3: 'Run',
  4: 'Brick',
  5: 'Crosstrain',
  6: 'Race',
  7: 'Day Off',
  8: 'Mountain Bike',
  9: 'Strength',
  10: 'Custom',
  11: 'XC-Ski',
  12: 'Rowing',
  29: 'Strength', // (with subtypes)
  100: 'Other',
} as const;
```

**Resilience Strategy**:
- Known types: Full parsing with structure visualization
- Unknown types: Display metadata only (type ID, name, common fields)
- Never break on unknown types - continue processing entire plan

---

## API Integration Strategy

### API Endpoints

All training plan endpoints use fixed date range constants:

```typescript
const TRAINING_PLAN_DATE_RANGE = {
  START: '2010-12-15',
  END: '2038-09-13',
} as const;
```

**Why Fixed Range?**: TrainingPeaks expects a date range but returns all plan data regardless. Using a wide range ensures we capture all workouts/notes/events without needing to calculate dynamic dates.

#### 1. Get Training Plans List

**Endpoint**: `GET /plans/v1/plansWithAccess`

**Implementation**:
```typescript
export async function fetchTrainingPlans(): Promise<ApiResponse<TrainingPlan[]>> {
  return apiRequest(
    '/plans/v1/plansWithAccess',
    TrainingPlansApiResponseSchema,
    'training plans'
  );
}
```

**React Query Hook**:
```typescript
export function useTrainingPlans(options?: { enabled?: boolean }) {
  return useQuery({
    queryKey: ['trainingPlans'],
    queryFn: async () => {
      const response = await chrome.runtime.sendMessage<
        GetTrainingPlansMessage,
        ApiResponse<TrainingPlan[]>
      >({ type: 'GET_TRAINING_PLANS' });

      if (response.success) {
        return response.data;
      } else {
        throw new Error(response.error.message);
      }
    },
    staleTime: 10 * 60 * 1000, // 10 minutes (plans change infrequently)
    retry: 1,
    enabled: options?.enabled,
  });
}
```

#### 2. Get Plan Workouts

**Endpoint**: `GET /plans/v1/plans/{planId}/workouts/{startDate}/{endDate}`

**Implementation**:
```typescript
export async function fetchPlanWorkouts(
  planId: number
): Promise<ApiResponse<PlanWorkout[]>> {
  const { START, END } = TRAINING_PLAN_DATE_RANGE;
  return apiRequest(
    `/plans/v1/plans/${planId}/workouts/${START}/${END}`,
    PlanWorkoutsApiResponseSchema,
    `plan ${planId} workouts`
  );
}
```

**React Query Hook**:
```typescript
export function usePlanWorkouts(
  planId: number,
  options?: { enabled?: boolean }
) {
  return useQuery({
    queryKey: ['plans', planId, 'workouts'],
    queryFn: async () => {
      const response = await chrome.runtime.sendMessage<
        GetPlanWorkoutsMessage,
        ApiResponse<PlanWorkout[]>
      >({ type: 'GET_PLAN_WORKOUTS', planId });

      if (response.success) {
        return response.data;
      } else {
        throw new Error(response.error.message);
      }
    },
    staleTime: 3 * 60 * 1000, // 3 minutes
    enabled: options?.enabled,
  });
}
```

#### 3. Get Plan Notes

**Endpoint**: `GET /plans/v1/plans/{planId}/calendarNote/{startDate}/{endDate}`

**Implementation**:
```typescript
export async function fetchPlanNotes(
  planId: number
): Promise<ApiResponse<CalendarNote[]>> {
  const { START, END } = TRAINING_PLAN_DATE_RANGE;
  return apiRequest(
    `/plans/v1/plans/${planId}/calendarNote/${START}/${END}`,
    CalendarNotesApiResponseSchema,
    `plan ${planId} notes`
  );
}
```

**React Query Hook**:
```typescript
export function usePlanNotes(
  planId: number,
  options?: { enabled?: boolean }
) {
  return useQuery({
    queryKey: ['plans', planId, 'notes'],
    queryFn: async () => {
      const response = await chrome.runtime.sendMessage<
        GetPlanNotesMessage,
        ApiResponse<CalendarNote[]>
      >({ type: 'GET_PLAN_NOTES', planId });

      if (response.success) {
        return response.data;
      } else {
        throw new Error(response.error.message);
      }
    },
    staleTime: 3 * 60 * 1000,
    enabled: options?.enabled,
  });
}
```

#### 4. Get Plan Events

**Endpoint**: `GET /plans/v1/plans/{planId}/events/{startDate}/{endDate}`

**Implementation**:
```typescript
export async function fetchPlanEvents(
  planId: number
): Promise<ApiResponse<CalendarEvent[]>> {
  const { START, END } = TRAINING_PLAN_DATE_RANGE;
  return apiRequest(
    `/plans/v1/plans/${planId}/events/${START}/${END}`,
    CalendarEventsApiResponseSchema,
    `plan ${planId} events`
  );
}
```

**React Query Hook**:
```typescript
export function usePlanEvents(
  planId: number,
  options?: { enabled?: boolean }
) {
  return useQuery({
    queryKey: ['plans', planId, 'events'],
    queryFn: async () => {
      const response = await chrome.runtime.sendMessage<
        GetPlanEventsMessage,
        ApiResponse<CalendarEvent[]>
      >({ type: 'GET_PLAN_EVENTS', planId });

      if (response.success) {
        return response.data;
      } else {
        throw new Error(response.error.message);
      }
    },
    staleTime: 3 * 60 * 1000,
    enabled: options?.enabled,
  });
}
```

### Message Type Definitions

**Add to `src/types/index.ts`**:

```typescript
export interface GetTrainingPlansMessage {
  type: 'GET_TRAINING_PLANS';
}

export interface GetPlanWorkoutsMessage {
  type: 'GET_PLAN_WORKOUTS';
  planId: number;
}

export interface GetPlanNotesMessage {
  type: 'GET_PLAN_NOTES';
  planId: number;
}

export interface GetPlanEventsMessage {
  type: 'GET_PLAN_EVENTS';
  planId: number;
}

// Update RuntimeMessage union type
export type RuntimeMessage =
  | TokenFoundMessage
  | GetTokenMessage
  | ClearTokenMessage
  | ValidateTokenMessage
  | GetUserMessage
  | GetLibrariesMessage
  | GetLibraryItemsMessage
  | GetTrainingPlansMessage
  | GetPlanWorkoutsMessage
  | GetPlanNotesMessage
  | GetPlanEventsMessage;
```

### Background Message Handlers

**Update `src/background/messageHandler.ts`**:

```typescript
case 'GET_TRAINING_PLANS':
  return await fetchTrainingPlans();

case 'GET_PLAN_WORKOUTS':
  return await fetchPlanWorkouts(message.planId);

case 'GET_PLAN_NOTES':
  return await fetchPlanNotes(message.planId);

case 'GET_PLAN_EVENTS':
  return await fetchPlanEvents(message.planId);
```

---

## UI Design

### Tab Navigation Component

**Component**: `src/popup/components/TabNavigation.tsx`

**Purpose**: Switch between "Workout Libraries" and "Training Plans" views

**Design**:
```
┌──────────────────────────────────────────┐
│  Workout Libraries  |  Training Plans    │ ← Tabs
└──────────────────────────────────────────┘
```

**Interface**:
```typescript
interface TabNavigationProps {
  activeTab: 'libraries' | 'plans';
  onTabChange: (tab: 'libraries' | 'plans') => void;
}
```

**Tailwind Styling**:
- Active tab: `bg-blue-500 text-white`
- Inactive tab: `bg-gray-200 text-gray-700 hover:bg-gray-300`

### Training Plan List Component

**Component**: `src/popup/components/TrainingPlanList.tsx`

**Purpose**: Display list of user's training plans

**Design**:
```
┌──────────────────────────────────────────┐
│  Cycling Custom Training Plan           │
│  by Eduardo                              │
│  3 weeks • 8 workouts • Feb 24 - Mar 13 │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│  Run                                     │
│  by Eduardo                              │
│  3 weeks • 3 workouts • Feb 18 - Mar 4  │
└──────────────────────────────────────────┘
```

**Interface**:
```typescript
interface TrainingPlanListProps {
  onSelectPlan: (planId: number) => void;
}
```

### Calendar Grid Component

**Component**: `src/popup/components/PlanCalendar.tsx`

**Purpose**: Display training plan in week-based calendar format

**Design**:
```
┌────────────────────────────────────────────────────────────┐
│  ← Back to Plans                Cycling Custom Training... │
├──────┬──────┬──────┬──────┬──────┬──────┬──────────────────┤
│ Week │ Mon  │ Tue  │ Wed  │ Thu  │ Fri  │ Sat  │ Sun       │
├──────┼──────┼──────┼──────┼──────┼──────┼──────────────────┤
│  1   │Swim  │      │Bike  │      │Run   │      │Note: Easy│
│      │1000m │      │30km  │      │5km   │      │week      │
├──────┼──────┼──────┼──────┼──────┼──────┼──────────────────┤
│  2   │      │Swim  │      │Bike  │      │Run   │Event:    │
│      │      │1200m │      │40km  │      │8km   │Race      │
└──────┴──────┴──────┴──────┴──────┴──────┴──────────────────┘
```

**Interface**:
```typescript
interface PlanCalendarProps {
  planId: number;
  planName: string;
  onBack: () => void;
}
```

**Algorithm**: Calculate week number from earliest date

```typescript
function calculateWeekNumber(
  itemDate: string,
  earliestDate: string
): number {
  const item = new Date(itemDate);
  const earliest = new Date(earliestDate);

  // Adjust both dates to previous Monday
  const itemMonday = getMonday(item);
  const earliestMonday = getMonday(earliest);

  // Calculate weeks difference
  const diffMs = itemMonday.getTime() - earliestMonday.getTime();
  const diffWeeks = Math.floor(diffMs / (7 * 24 * 60 * 60 * 1000));

  return diffWeeks + 1; // Week 1, Week 2, etc.
}

function getMonday(date: Date): Date {
  const day = date.getDay();
  const diff = (day === 0 ? -6 : 1) - day; // Adjust to previous Monday
  const monday = new Date(date);
  monday.setDate(date.getDate() + diff);
  monday.setHours(0, 0, 0, 0);
  return monday;
}
```

### Week Row Component

**Component**: `src/popup/components/WeekRow.tsx`

**Purpose**: Display a single week row with 7 day columns

**Interface**:
```typescript
interface WeekRowProps {
  weekNumber: number;
  weekData: {
    monday: CalendarDayData;
    tuesday: CalendarDayData;
    wednesday: CalendarDayData;
    thursday: CalendarDayData;
    friday: CalendarDayData;
    saturday: CalendarDayData;
    sunday: CalendarDayData;
  };
}

interface CalendarDayData {
  workouts: PlanWorkout[];
  notes: CalendarNote[];
  events: CalendarEvent[];
}
```

### Day Cell Component

**Component**: `src/popup/components/DayCell.tsx`

**Purpose**: Display workouts/notes/events for a single day

**Design**:
```
┌──────────────┐
│ Workout Name │
│ 1:30h • TSS  │
├──────────────┤
│ Note: Easy   │
├──────────────┤
│ Event: Race  │
└──────────────┘
```

**Interface**:
```typescript
interface DayCellProps {
  workouts: PlanWorkout[];
  notes: CalendarNote[];
  events: CalendarEvent[];
}
```

### Note Card Component

**Component**: `src/popup/components/NoteCard.tsx`

**Purpose**: Display a calendar note in a day cell

**Design**:
```
┌──────────────────────┐
│ 📝 Week 2 starting   │
│ Recovery week focus  │
└──────────────────────┘
```

**Interface**:
```typescript
interface NoteCardProps {
  note: CalendarNote;
}
```

### Event Card Component

**Component**: `src/popup/components/EventCard.tsx`

**Purpose**: Display a calendar event in a day cell

**Design**:
```
┌──────────────────────┐
│ 🏁 Husky             │
│ MultisportTriathlon  │
│ See details          │
└──────────────────────┘
```

**Interface**:
```typescript
interface EventCardProps {
  event: CalendarEvent;
}
```

---

## Implementation Strategy

### Phase 1: Data Layer (Schemas & API)

**Goal**: Establish type-safe data foundation

**Tasks**:
1. Create Zod schemas in `src/schemas/trainingPlan.schema.ts`
2. Add TypeScript types in `src/types/api.types.ts`
3. Implement API functions in `src/background/api/trainingPeaks.ts`
4. Add message types in `src/types/index.ts`
5. Update message handlers in `src/background/messageHandler.ts`
6. Add constants to `src/utils/constants.ts`

**Deliverables**:
- `TrainingPlanSchema`, `PlanWorkoutSchema`, `CalendarNoteSchema`, `CalendarEventSchema`
- `fetchTrainingPlans()`, `fetchPlanWorkouts()`, `fetchPlanNotes()`, `fetchPlanEvents()`
- Message handlers for all 4 new message types
- `TRAINING_PLAN_DATE_RANGE` constant

**Testing**:
- Unit tests for Zod schemas with sample API responses
- Unit tests for API functions (mock fetch)
- Integration tests for message handlers

### Phase 2: State Layer (React Query Hooks)

**Goal**: Create custom hooks for training plan data

**Tasks**:
1. Create `src/hooks/useTrainingPlans.ts`
2. Create `src/hooks/usePlanWorkouts.ts`
3. Create `src/hooks/usePlanNotes.ts`
4. Create `src/hooks/usePlanEvents.ts`

**Deliverables**:
- 4 new custom hooks following existing patterns
- Proper query keys: `['trainingPlans']`, `['plans', planId, 'workouts']`, etc.
- Appropriate `staleTime` and `retry` configurations

**Testing**:
- Hook tests using `@testing-library/react`
- Mock `chrome.runtime.sendMessage`
- Test loading/error/success states

### Phase 3: Utility Functions (Date Calculations)

**Goal**: Implement relative week calculation logic

**Tasks**:
1. Create `src/utils/dateUtils.ts`
2. Implement `calculateWeekNumber()`
3. Implement `getMonday()`
4. Implement `organizeByWeek()` - groups items by week/day

**Deliverables**:
```typescript
// src/utils/dateUtils.ts
export function calculateWeekNumber(
  itemDate: string,
  earliestDate: string
): number;

export function getMonday(date: Date): Date;

export function getDayOfWeek(date: Date): 'monday' | 'tuesday' | ... | 'sunday';

export interface WeekData {
  weekNumber: number;
  days: {
    monday: CalendarDayData;
    tuesday: CalendarDayData;
    // ... etc
  };
}

export function organizeByWeek(
  workouts: PlanWorkout[],
  notes: CalendarNote[],
  events: CalendarEvent[]
): WeekData[];
```

**Testing**:
- Test with various date ranges
- Test edge cases (leap years, year boundaries)
- Test Monday calculation for all days of week

### Phase 4: UI Components (Building Blocks)

**Goal**: Create reusable calendar components

**Tasks**:
1. `TabNavigation.tsx` - Tab switcher
2. `TrainingPlanList.tsx` - Plan list display
3. `TrainingPlanCard.tsx` - Individual plan card
4. `NoteCard.tsx` - Calendar note display
5. `EventCard.tsx` - Event display

**Deliverables**:
- 5 new components with Tailwind styling
- Accessibility attributes (aria-labels, keyboard navigation)
- Loading/empty states

**Testing**:
- Component tests with React Testing Library
- Accessibility tests
- Interaction tests (clicks, navigation)

### Phase 5: UI Components (Calendar Grid)

**Goal**: Build the calendar display

**Tasks**:
1. `PlanCalendar.tsx` - Main calendar container
2. `WeekRow.tsx` - Single week row
3. `DayCell.tsx` - Individual day cell
4. Integrate `WorkoutCard` (reuse existing component)

**Deliverables**:
- Calendar grid with responsive design
- Week/day organization using `dateUtils`
- Proper data flow from hooks to components

**Testing**:
- Test with various plan sizes (1 week, 20 weeks)
- Test with empty days
- Test with multiple items per day

### Phase 6: Integration (App.tsx)

**Goal**: Wire everything together in the main app

**Tasks**:
1. Add tab state management to `App.tsx`
2. Add training plan selection state
3. Conditional rendering based on active tab
4. Handle navigation between views

**Deliverables**:
```typescript
// App.tsx
const [activeTab, setActiveTab] = useState<'libraries' | 'plans'>('libraries');
const [selectedPlanId, setSelectedPlanId] = useState<number | null>(null);

// Render logic
{activeTab === 'libraries' ? (
  <LibraryView />
) : (
  <TrainingPlanView />
)}
```

**Testing**:
- E2E tests for full user flows
- Tab switching tests
- Navigation tests

---

## Risk Assessment

### High Risk Areas

#### 1. Workout Structure Compatibility

**Risk**: Plan workouts may have structure variations that break parsing

**Mitigation**:
- Reuse existing `LibraryItem` schema which already handles various structures
- Implement graceful degradation for unknown fields
- Log validation errors without breaking UI
- Display partial data when structure parsing fails

**Contingency**: If major incompatibilities found, create separate schema for plan workouts

#### 2. Unknown Workout Types

**Risk**: New workout types not in the mapping could break the UI

**Mitigation**:
- Implement fallback display for unknown types
- Show available metadata (type ID, name, metrics)
- Never throw errors on unknown types
- Log unknown types for future mapping updates

**Detection Strategy**:
```typescript
function getWorkoutTypeName(typeId: number): string {
  return WORKOUT_TYPE_MAP[typeId] ?? `Unknown Type ${typeId}`;
}
```

#### 3. Date Calculation Edge Cases

**Risk**: Incorrect week calculations due to timezone, DST, or edge cases

**Mitigation**:
- Always work in UTC for date comparisons
- Normalize all dates to midnight before calculations
- Extensive unit tests for edge cases
- Use `date-fns` library for reliable date math (if needed)

**Test Cases**:
- Plans spanning year boundaries
- Plans with DST transitions
- Plans starting on various days of week
- Single-week plans
- Multi-year plans

### Medium Risk Areas

#### 4. Performance with Large Plans

**Risk**: 20+ week plans with many workouts may cause UI lag

**Mitigation**:
- Implement virtual scrolling for calendar grid (if needed)
- Lazy load week rows on scroll
- Cache calculations in `useMemo`
- Profile with React DevTools

**Threshold**: If plan has >50 weeks, enable virtualization

#### 5. API Rate Limiting

**Risk**: Parallel requests for workouts/notes/events may hit rate limits

**Mitigation**:
- React Query automatically batches renders
- Use `staleTime` to reduce redundant requests
- Implement exponential backoff on 429 errors
- Cache responses aggressively (10 min for plans)

**Monitoring**: Log API response times and error rates

### Low Risk Areas

#### 6. Backwards Compatibility

**Risk**: Changes break existing library functionality

**Mitigation**:
- Zero changes to existing library components
- Tab navigation isolates new code
- Shared components (WorkoutCard) remain unchanged
- Feature flag for training plans (if needed)

**Verification**: Run full test suite on existing features

---

## Testing Approach

### Test Coverage Goals

- **Unit Tests**: 100% coverage for all new code
- **Integration Tests**: Key user flows (select plan, view calendar)
- **Component Tests**: All new UI components
- **E2E Tests**: Full tab switching and navigation

### Test Structure

#### Unit Tests

**Location**: `tests/unit/`

**Coverage**:
```
tests/unit/
├── schemas/
│   └── trainingPlan.schema.test.ts          # Zod validation
├── background/
│   └── api/
│       └── trainingPeaks.test.ts            # API functions
├── hooks/
│   ├── useTrainingPlans.test.ts             # Hook tests
│   ├── usePlanWorkouts.test.ts
│   ├── usePlanNotes.test.ts
│   └── usePlanEvents.test.ts
└── utils/
    └── dateUtils.test.ts                    # Week calculations
```

**Key Tests**:
1. **Schema Validation**: Test with real API responses from `TP_API_Responses/`
2. **API Functions**: Mock fetch, test error handling
3. **Hooks**: Test loading/error/success states
4. **Date Utils**: Edge cases (year boundaries, DST, etc.)

#### Component Tests

**Location**: `tests/components/`

**Coverage**:
```
tests/components/
├── TabNavigation.test.tsx
├── TrainingPlanList.test.tsx
├── TrainingPlanCard.test.tsx
├── PlanCalendar.test.tsx
├── WeekRow.test.tsx
├── DayCell.test.tsx
├── NoteCard.test.tsx
└── EventCard.test.tsx
```

**Key Tests**:
1. **Rendering**: Components render with valid data
2. **Interactions**: Clicks, navigation, tab switching
3. **Accessibility**: ARIA labels, keyboard navigation
4. **Edge Cases**: Empty states, loading states, errors

#### Integration Tests

**Location**: `tests/integration/`

**Coverage**:
```
tests/integration/
└── trainingPlans.test.tsx
```

**Key Flows**:
1. Load training plans list → select plan → view calendar
2. Calendar displays workouts/notes/events correctly
3. Navigate back to plans list
4. Switch between tabs (libraries ↔ plans)

#### Test Data

**Use Real Responses**: All tests use sample data from `TP_API_Responses/`

```typescript
import trainingPlansResponse from '@/../TP_API_Responses/training_plans_list.json';
import planWorkoutsResponse from '@/../TP_API_Responses/training_plans_workouts_624432.json';
// etc.
```

**Benefits**:
- Tests validate against actual API structure
- Catches schema drift early
- Realistic edge cases

### TDD Workflow

**Red-Green-Refactor Cycle**:

1. **Red**: Write failing test for new functionality
2. **Green**: Implement minimal code to pass test
3. **Refactor**: Clean up while keeping tests green

**Example** (useTrainingPlans hook):

```typescript
// 1. RED - Write test first
it('should fetch training plans', async () => {
  const { result } = renderHook(() => useTrainingPlans());

  await waitFor(() => {
    expect(result.current.data).toBeDefined();
    expect(result.current.data?.length).toBeGreaterThan(0);
  });
});

// 2. GREEN - Implement hook
export function useTrainingPlans() {
  return useQuery({
    queryKey: ['trainingPlans'],
    queryFn: async () => {
      // Implementation
    },
  });
}

// 3. REFACTOR - Add error handling, optimize
```

---

## Integration Considerations

### Shared Code Reuse

#### 1. WorkoutCard Component

**Current Usage**: Display library workouts

**New Usage**: Display plan workouts in calendar cells

**Changes Required**: None! Component already accepts `LibraryItem` which has same structure as `PlanWorkout` (for relevant fields)

**Strategy**: Create type alias or union type

```typescript
// In WorkoutCard.tsx
type WorkoutData = LibraryItem | PlanWorkout;

export function WorkoutCard({ workout }: { workout: WorkoutData }) {
  // Existing implementation works for both
}
```

#### 2. Workout Structure Parsing

**Current**: Library workouts have `structure` field with steps/targets/intensity

**Plan Workouts**: Use **exact same format** for `structure` field

**Reuse Opportunity**: Any future workout structure parsing/visualization can be shared

#### 3. Loading/Error Components

**Existing**: `LoadingSpinner`, `EmptyState` components

**Reuse**: Use in training plan views

```typescript
// In TrainingPlanList.tsx
if (isLoading) return <LoadingSpinner />;
if (error) return <ErrorMessage error={error} />;
if (!plans?.length) return <EmptyState message="No training plans found" />;
```

### Project Alignment

#### CLAUDE.md Patterns

**Path Aliases**: All imports use `@/` prefix

```typescript
import { useTrainingPlans } from '@/hooks/useTrainingPlans';
import { TrainingPlanSchema } from '@/schemas/trainingPlan.schema';
```

**Logging**: Use `logger` utility, not `console.log`

```typescript
import { logger } from '@/utils/logger';

logger.info('Fetched training plans:', plans.length);
logger.error('Failed to fetch plan workouts:', error);
```

**Type Safety**: Explicit return types, no `any`

```typescript
export async function fetchTrainingPlans(): Promise<ApiResponse<TrainingPlan[]>> {
  // Implementation
}
```

**Clean Code**:
- Services are pure functions
- Components are small and focused
- Separation of concerns (layered architecture)
- DRY: Reuse existing components/utilities

#### Existing Services Integration

**Auth Service**: Training plan hooks check authentication before fetching

```typescript
const { isAuthenticated } = useAuth();

const { data: plans } = useTrainingPlans({
  enabled: isAuthenticated, // Only fetch when authenticated
});
```

**Storage Service**: No changes needed (uses existing token storage)

**API Service**: Extend with new endpoints, follow existing patterns

```typescript
// Follows same pattern as fetchLibraries()
export async function fetchTrainingPlans(): Promise<ApiResponse<TrainingPlan[]>> {
  return apiRequest(
    '/plans/v1/plansWithAccess',
    TrainingPlansApiResponseSchema,
    'training plans'
  );
}
```

### React Query Configuration

**Existing Config** (`src/config/queryClient.ts`):
```typescript
staleTime: 5 * 60 * 1000, // 5 minutes default
gcTime: 10 * 60 * 1000,   // 10 minutes garbage collection
retry: 2,
```

**Training Plan Overrides**:
```typescript
// Plans change infrequently
useTrainingPlans: { staleTime: 10 * 60 * 1000 }

// Workouts/notes/events may update
usePlanWorkouts: { staleTime: 3 * 60 * 1000 }
usePlanNotes: { staleTime: 3 * 60 * 1000 }
usePlanEvents: { staleTime: 3 * 60 * 1000 }
```

### Chrome Extension Constraints

**Popup Lifecycle**: Popup can close/reopen frequently

**Solution**: React Query cache persists data in memory for `gcTime` (10 min)

**Benefit**: Reopening popup shows cached data instantly, revalidates in background

**Service Worker**: Background worker may sleep between requests

**Solution**: Each API call is stateless, no dependency on worker state

---

## Appendix: File Structure

### New Files Created

```
src/
├── schemas/
│   └── trainingPlan.schema.ts               # NEW - Zod schemas
├── hooks/
│   ├── useTrainingPlans.ts                  # NEW
│   ├── usePlanWorkouts.ts                   # NEW
│   ├── usePlanNotes.ts                      # NEW
│   └── usePlanEvents.ts                     # NEW
├── utils/
│   └── dateUtils.ts                         # NEW - Week calculations
└── popup/
    └── components/
        ├── TabNavigation.tsx                # NEW
        ├── TrainingPlanList.tsx             # NEW
        ├── TrainingPlanCard.tsx             # NEW
        ├── PlanCalendar.tsx                 # NEW
        ├── WeekRow.tsx                      # NEW
        ├── DayCell.tsx                      # NEW
        ├── NoteCard.tsx                     # NEW
        └── EventCard.tsx                    # NEW

tests/
├── unit/
│   ├── schemas/
│   │   └── trainingPlan.schema.test.ts     # NEW
│   ├── hooks/
│   │   ├── useTrainingPlans.test.ts        # NEW
│   │   ├── usePlanWorkouts.test.ts         # NEW
│   │   ├── usePlanNotes.test.ts            # NEW
│   │   └── usePlanEvents.test.ts           # NEW
│   └── utils/
│       └── dateUtils.test.ts               # NEW
└── components/
    ├── TabNavigation.test.tsx              # NEW
    ├── TrainingPlanList.test.tsx           # NEW
    ├── TrainingPlanCard.test.tsx           # NEW
    ├── PlanCalendar.test.tsx               # NEW
    ├── WeekRow.test.tsx                    # NEW
    ├── DayCell.test.tsx                    # NEW
    ├── NoteCard.test.tsx                   # NEW
    └── EventCard.test.tsx                  # NEW
```

### Modified Files

```
src/
├── types/
│   ├── index.ts                            # MODIFIED - Add message types
│   └── api.types.ts                        # MODIFIED - Export new types
├── background/
│   ├── api/trainingPeaks.ts                # MODIFIED - Add 4 API functions
│   └── messageHandler.ts                   # MODIFIED - Add 4 message handlers
├── utils/
│   └── constants.ts                        # MODIFIED - Add date range constant
└── popup/
    └── App.tsx                             # MODIFIED - Add tab state & routing
```

---

## Success Metrics

### Functional Metrics

- ✅ User can view training plans list
- ✅ User can select a plan and view calendar
- ✅ Calendar displays workouts, notes, and events correctly
- ✅ Week-based layout starts on Monday
- ✅ Date calculations accurate for all test plans
- ✅ Unknown workout types display gracefully
- ✅ Tab navigation works smoothly
- ✅ Existing library functionality unaffected

### Technical Metrics

- ✅ 100% test coverage on new code
- ✅ All tests pass
- ✅ No TypeScript errors
- ✅ No console errors in production
- ✅ Zod validates all API responses
- ✅ React Query caches properly
- ✅ Zero breaking changes to existing features

### Performance Metrics

- ✅ Popup opens in <200ms
- ✅ Tab switch in <50ms
- ✅ Calendar renders in <300ms (for 20-week plan)
- ✅ No janky scrolling
- ✅ API calls cached appropriately

---

## Next Steps

After this architecture is approved:

1. **Create GitHub Sub-Issues**: Break down implementation into atomic tasks
2. **Link to Parent Issue**: All sub-issues reference #52
3. **Assign Labels**: `enhancement`, `training-plans`, `subtask`
4. **Begin TDD Implementation**: Start with Phase 1 (Data Layer)
5. **Iterative Development**: Complete each phase, review, adjust
6. **Integration Testing**: Test with real TrainingPeaks account
7. **User Acceptance**: Validate with actual training plans

---

**End of Architecture Document**

*This document will be updated as implementation reveals new requirements or constraints.*
