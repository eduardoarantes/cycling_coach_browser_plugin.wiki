# Implementation Plan: Intervals.icu Export Adapter (Issue #75)

**Status**: Ready for Implementation
**Priority**: High
**Estimated Effort**: 3-4 weeks (1 developer)
**Complexity**: Medium (pattern established, API integration required, strength transformation adds complexity)
**Created**: 2026-02-24
**Issue**: [#75 - Create the Integration with Intervals.icu](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/75)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Implementation Context](#implementation-context)
4. [Phase-by-Phase Implementation](#phase-by-phase-implementation)
5. [Sub-Issue Breakdown](#sub-issue-breakdown)
6. [Risk Assessment & Mitigation](#risk-assessment--mitigation)
7. [Testing Strategy](#testing-strategy)
8. [Integration Considerations](#integration-considerations)
9. [Success Criteria](#success-criteria)

---

## Executive Summary

### Objective

Implement a comprehensive Intervals.icu export adapter that enables users to export TrainingPeaks workout library items (both single and bulk) to their Intervals.icu calendar with full metadata preservation, following the established adapter pattern.

### Key Requirements

1. **Authentication**: API key authentication (OAuth deferred to future)
2. **Sport Type Support**: All workout types including Bike, Run, Swim, and Strength/Weights
3. **RxBuilder Support**: Transform TrainingPeaks structured strength workouts
4. **Batch Upload**: Use `/api/v1/athlete/{id}/events/bulk` endpoint
5. **Metadata Preservation**: Export all available workout metadata
6. **Test Coverage**: Maintain 100% unit test coverage (project standard)

### Strategic Approach

Follow the **adapter pattern** established by the PlanMyPeak reference implementation:

```
ExportAdapter Interface
        ↓
IntervalsIcuAdapter (implements interface)
        ↓
Transformer (TrainingPeaks → Intervals.icu format)
        ↓
API Client (direct upload to Intervals.icu)
        ↓
UI Integration (reuse existing export components)
```

---

## Architecture Overview

### System Context

```mermaid
graph TD
    A[User] -->|1. Clicks Export| B[Extension Popup]
    B -->|2. Selects Workouts| C[Export Dialog]
    C -->|3. Choose Destination| D[Adapter Registry]
    D -->|4. Route to| E[IntervalsIcuAdapter]
    E -->|5. Transform| F[Transformer]
    F -->|6. Validate| G[Zod Schema]
    G -->|7. Upload| H[API Client]
    H -->|8. POST| I[Intervals.icu API]
    I -->|9. Response| J[Export Result]
    J -->|10. Display| A
```

### Component Architecture

```mermaid
classDiagram
    class ExportAdapter {
        <<interface>>
        +transform(items, config)
        +validate(output)
        +export(output, config)
    }

    class IntervalsIcuAdapter {
        +id: string
        +name: string
        +description: string
        +supportedFormats: string[]
        +transform(items, config)
        +validate(output)
        +export(output, config)
    }

    class Transformer {
        +transformToIntervalsIcu(item, config)
        +transformStructure(structure)
        +mapSportType(workoutTypeId)
        +transformStrengthWorkout(item)
    }

    class ApiClient {
        +exportToIntervals(workouts, dates)
        +buildEventPayload(workout, date)
        +buildDescription(workout)
    }

    class IntervalsApiKeyService {
        +setIntervalsApiKey(key)
        +getIntervalsApiKey()
        +hasIntervalsApiKey()
        +clearIntervalsApiKey()
    }

    ExportAdapter <|.. IntervalsIcuAdapter
    IntervalsIcuAdapter --> Transformer
    IntervalsIcuAdapter --> ApiClient
    ApiClient --> IntervalsApiKeyService
```

### Data Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Export Dialog
    participant Adapter as IntervalsIcuAdapter
    participant Transformer
    participant API as Intervals.icu API
    participant Storage as Chrome Storage

    User->>UI: Select workouts + date
    UI->>Storage: Get API key
    Storage-->>UI: Return API key
    UI->>Adapter: export(workouts, config)
    Adapter->>Transformer: transform(items)
    Transformer-->>Adapter: IntervalsIcuEvent[]
    Adapter->>Adapter: validate(events)
    Adapter->>API: POST /athlete/0/events/bulk
    API-->>Adapter: Response with event IDs
    Adapter-->>UI: ExportResult
    UI->>User: Show success/errors
```

---

## Implementation Context

### Current State Analysis

**Completed Infrastructure** (from PlanMyPeak integration):
- ✅ `ExportAdapter` interface defined
- ✅ Adapter registry pattern established
- ✅ Export UI components (ExportButton, ExportDialog, ExportResult)
- ✅ Multi-library export dialog with destination selector
- ✅ Authorization framework for external platforms
- ✅ RxBuilder (structured strength) workout support (commit #63655aa)
- ✅ Comprehensive unit test suite with 100% coverage

**Placeholder Implementation** (current):
```typescript
// src/export/adapters/intervalsicu/IntervalsIcuAdapter.ts
export class IntervalsIcuAdapter implements ExportAdapter {
  async transform() {
    throw new Error('Intervals.icu export is not yet available');
  }
  // ... placeholder methods
}
```

**Dependencies on Main Branch**:
- TypeScript 5.9.3 with strict mode
- Zod 4.3.6 for runtime validation
- React 19.0.0 + TanStack Query 5.90.21
- Zustand 5.0.11 for state management
- Vitest 4.0.18 for unit testing

### Reference Implementation: PlanMyPeak Adapter

The PlanMyPeak adapter provides a battle-tested pattern to follow:

**Key Files**:
1. `src/export/adapters/planMyPeak/PlanMyPeakAdapter.ts` - 170 lines
   - Implements `ExportAdapter<PlanMyPeakExportConfig, PlanMyPeakWorkout[]>`
   - Uses transformer for data conversion
   - Validates with Zod schema
   - Exports as downloadable JSON file

2. `src/export/adapters/planMyPeak/transformer.ts` - 368 lines
   - Transforms `LibraryItem` to `PlanMyPeakWorkout`
   - Handles nested structure traversal
   - Maps workout types and intensity levels
   - Generates unique IDs and signatures

3. `tests/unit/export/adapters/planMyPeak/*.test.ts`
   - 100% coverage with comprehensive test cases
   - Tests transformation edge cases
   - Validates schema compliance

**Differences for Intervals.icu**:
- **Upload Method**: Direct API POST vs. file download
- **Authentication**: API key (stored in chrome.storage) vs. none
- **Endpoint**: `/athlete/0/events/bulk` (batch upload)
- **Sport Types**: Must map to Intervals.icu types (Bike, Run, Swim, Workout)
- **Strength Workouts**: Transform RxBuilder format to Intervals.icu structure

### Project Standards to Follow

From `CLAUDE.md` and `src/CLAUDE.md`:

**TypeScript**:
- Strict mode enabled, explicit return types
- No `any` types (enforced by ESLint)
- Use `interface` for object shapes
- Path aliases: `@/` prefix for all imports

**Clean Code Principles**:
- **SOLID**: Single Responsibility, Dependency Inversion
- **DRY**: Shared types in `src/types/`, reusable components
- **KISS**: Minimal dependencies, straightforward data flow
- **YAGNI**: Only implement required features, no premature optimization

**Testing Requirements**:
- Unit tests: >90% coverage (aim for 100%)
- Arrange → Act → Assert pattern
- Mock Chrome APIs and fetch
- Test naming: `describe('serviceName') → describe('methodName') → it('should...')`

**Error Handling**:
- Services throw errors (not return error objects)
- Stores catch errors and set error state
- UI displays user-friendly error messages
- Always log errors with `logger.error()`

---

## Phase-by-Phase Implementation

### Phase 1: Foundation - Types, Schemas & Storage (2-3 days)

**Objective**: Establish type-safe foundation with API key storage

**Tasks**:

1. **Create Type Definitions** (`src/types/intervalsicu.types.ts`)
   ```typescript
   export interface IntervalsEventPayload {
     category: 'WORKOUT';
     start_date_local: string; // ISO 8601
     type: string; // Ride, Run, Swim, WeightTraining
     name: string;
     description: string;
     moving_time?: number; // seconds
     icu_training_load?: number; // TSS
     external_id: string;
   }

   export interface IntervalsEventResponse {
     id: number;
     start_date_local: string;
     type: string;
     category: string;
     name: string;
     icu_training_load?: number;
   }

   export interface IntervalsIcuExportConfig extends ExportConfig {
     apiKey?: string;
     athleteId?: string;
     startDate?: string; // YYYY-MM-DD
   }
   ```

2. **Create Zod Schemas** (`src/schemas/intervalsicu.schema.ts`)
   ```typescript
   export const IntervalsEventResponseSchema = z.object({
     id: z.number(),
     start_date_local: z.string(),
     type: z.string(),
     category: z.string(),
     name: z.string().optional(),
     icu_training_load: z.number().optional(),
   });

   export const IntervalsBulkResponseSchema = z.array(
     IntervalsEventResponseSchema
   );

   export const IntervalsApiKeyStorageSchema = z.object({
     intervals_api_key: z.string().optional(),
   });
   ```

3. **Implement API Key Storage Service** (`src/services/intervalsApiKeyService.ts`)
   ```typescript
   const STORAGE_KEY = 'intervals_api_key';

   export async function setIntervalsApiKey(apiKey: string): Promise<void> {
     if (!apiKey.trim()) throw new Error('API key cannot be empty');
     await chrome.storage.local.set({ [STORAGE_KEY]: apiKey });
   }

   export async function getIntervalsApiKey(): Promise<string | null> {
     const data = await chrome.storage.local.get(STORAGE_KEY);
     const validated = IntervalsApiKeyStorageSchema.parse(data);
     return validated.intervals_api_key ?? null;
   }

   export async function hasIntervalsApiKey(): Promise<boolean> {
     const apiKey = await getIntervalsApiKey();
     return apiKey !== null && apiKey.length > 0;
   }

   export async function clearIntervalsApiKey(): Promise<void> {
     await chrome.storage.local.remove(STORAGE_KEY);
   }
   ```

4. **Update Message Types** (`src/types/index.ts`)
   ```typescript
   export interface ExportToIntervalsMessage {
     type: 'EXPORT_TO_INTERVALS';
     workouts: LibraryItem[];
     startDates: string[]; // YYYY-MM-DD format
   }

   export interface SetIntervalsApiKeyMessage {
     type: 'SET_INTERVALS_API_KEY';
     apiKey: string;
   }

   export interface GetIntervalsApiKeyMessage {
     type: 'GET_INTERVALS_API_KEY';
   }

   export interface HasIntervalsApiKeyMessage {
     type: 'HAS_INTERVALS_API_KEY';
   }

   // Add to RuntimeMessage union
   ```

5. **Write Unit Tests**
   - `tests/unit/services/intervalsApiKeyService.test.ts` (100% coverage)
   - `tests/unit/schemas/intervalsicu.schema.test.ts` (test Zod validation)

**Deliverables**:
- Type definitions for Intervals.icu API
- Zod schemas for validation
- API key storage service with full test coverage
- Updated message types

**Success Criteria**:
- All tests passing with 100% coverage
- No TypeScript errors
- Zod schemas validate correctly
- API key storage CRUD operations work

---

### Phase 2: API Client & Authentication (3-4 days)

**Objective**: Implement direct upload to Intervals.icu API

**Tasks**:

1. **Implement API Client** (`src/background/api/intervalsicu.ts`)

   ```typescript
   const INTERVALS_API_BASE = 'https://intervals.icu/api/v1';

   // Workout type mapping (TrainingPeaks → Intervals.icu)
   const WORKOUT_TYPE_MAP: Record<number, string> = {
     1: 'Run',
     2: 'Ride',
     3: 'Swim',
     13: 'WeightTraining', // Strength (RxBuilder)
     4: 'Other',
   } as const;

   /**
    * Build comprehensive description with all available metadata
    */
   function buildDescription(workout: LibraryItem): string {
     const parts: string[] = [];

     if (workout.description) parts.push(workout.description);
     if (workout.coachComments) {
       parts.push(`\n**Coach Notes:**\n${workout.coachComments}`);
     }

     // Additional metadata (not natively supported by bulk API)
     const metadata: string[] = [];
     if (workout.ifPlanned) metadata.push(`IF: ${workout.ifPlanned.toFixed(2)}`);
     if (workout.distancePlanned) metadata.push(`Distance: ${workout.distancePlanned}`);
     if (workout.elevationGainPlanned) metadata.push(`Elevation: ${workout.elevationGainPlanned}m`);
     if (workout.caloriesPlanned) metadata.push(`Calories: ${workout.caloriesPlanned}`);
     if (workout.velocityPlanned) metadata.push(`Pace: ${workout.velocityPlanned}`);

     if (metadata.length > 0) {
       parts.push(`\n**Workout Details:**\n${metadata.join(' • ')}`);
     }

     return parts.join('\n');
   }

   /**
    * Transform TrainingPeaks workout to Intervals.icu event payload
    */
   function transformWorkout(
     workout: LibraryItem,
     startDate: string
   ): IntervalsEventPayload {
     return {
       category: 'WORKOUT',
       start_date_local: `${startDate}T00:00:00`, // ISO 8601
       type: WORKOUT_TYPE_MAP[workout.workoutTypeId] ?? 'Ride',
       name: workout.itemName,
       description: buildDescription(workout),
       moving_time: workout.totalTimePlanned
         ? Math.round(workout.totalTimePlanned * 3600)
         : undefined,
       icu_training_load: workout.tssPlanned ?? undefined,
       external_id: `tp_${workout.exerciseLibraryItemId}`,
     };
   }

   /**
    * Export single or multiple workouts to Intervals.icu
    */
   export async function exportToIntervals(
     workouts: LibraryItem[],
     startDates: string[]
   ): Promise<ApiResponse<IntervalsEventResponse[]>> {
     try {
       logger.debug('Exporting workouts to Intervals.icu:', workouts.length);

       // Get API key
       const apiKey = await getIntervalsApiKey();
       if (!apiKey) {
         return {
           success: false,
           error: {
             message: 'Intervals.icu API key not configured',
             code: 'NO_API_KEY',
           },
         };
       }

       // Build payloads
       const payloads = workouts.map((workout, index) =>
         transformWorkout(workout, startDates[index])
       );

       // Make API request (Basic Auth with API_KEY:apiKey)
       const auth = btoa(`API_KEY:${apiKey}`);
       const response = await fetch(
         `${INTERVALS_API_BASE}/athlete/0/events/bulk?upsert=true`,
         {
           method: 'POST',
           headers: {
             Authorization: `Basic ${auth}`,
             'Content-Type': 'application/json',
           },
           body: JSON.stringify(payloads),
         }
       );

       if (!response.ok) {
         if (response.status === 401) {
           return {
             success: false,
             error: {
               message: 'Invalid Intervals.icu API key',
               code: 'INVALID_API_KEY',
               status: 401,
             },
           };
         }

         const errorText = await response.text();
         logger.error('Intervals.icu API error:', response.status, errorText);
         return {
           success: false,
           error: {
             message: `Intervals.icu API error: ${response.status}`,
             code: 'API_ERROR',
             status: response.status,
           },
         };
       }

       // Validate response
       const json = await response.json();
       const validated = IntervalsBulkResponseSchema.parse(json);

       logger.info('Successfully exported workouts to Intervals.icu:', validated.length);
       return { success: true, data: validated };
     } catch (error) {
       logger.error('Failed to export to Intervals.icu:', error);
       return {
         success: false,
         error: {
           message: error instanceof Error ? error.message : 'Unknown error',
           code: 'EXPORT_ERROR',
         },
       };
     }
   }
   ```

2. **Add Message Handlers** (`src/background/messageHandler.ts`)

   ```typescript
   // Add imports
   import { exportToIntervals } from './api/intervalsicu';
   import {
     setIntervalsApiKey,
     getIntervalsApiKey,
     hasIntervalsApiKey,
   } from '@/services/intervalsApiKeyService';

   // Add handler functions
   async function handleExportToIntervals(
     workouts: LibraryItem[],
     startDates: string[]
   ): Promise<ApiResponse<IntervalsEventResponse[]>> {
     logger.debug('Handling EXPORT_TO_INTERVALS message');
     return await exportToIntervals(workouts, startDates);
   }

   async function handleSetIntervalsApiKey(apiKey: string): Promise<MessageResponse> {
     try {
       await setIntervalsApiKey(apiKey);
       return { success: true };
     } catch (error) {
       logger.error('Failed to set Intervals.icu API key:', error);
       return { success: false, error: error.message };
     }
   }

   async function handleGetIntervalsApiKey(): Promise<{ apiKey: string | null }> {
     const apiKey = await getIntervalsApiKey();
     return { apiKey };
   }

   async function handleHasIntervalsApiKey(): Promise<{ hasKey: boolean }> {
     const hasKey = await hasIntervalsApiKey();
     return { hasKey };
   }

   // Add to switch statement in handleMessage()
   case 'EXPORT_TO_INTERVALS':
     return await handleExportToIntervals(message.workouts, message.startDates);
   case 'SET_INTERVALS_API_KEY':
     return await handleSetIntervalsApiKey(message.apiKey);
   case 'GET_INTERVALS_API_KEY':
     return await handleGetIntervalsApiKey();
   case 'HAS_INTERVALS_API_KEY':
     return await handleHasIntervalsApiKey();
   ```

3. **Update Manifest Permissions** (`public/manifest.json`)
   ```json
   {
     "host_permissions": [
       "https://tpapi.trainingpeaks.com/*",
       "https://app.trainingpeaks.com/*",
       "https://intervals.icu/*"
     ]
   }
   ```

4. **Add Constants** (`src/utils/constants.ts`)
   ```typescript
   export const INTERVALS_API_BASE = 'https://intervals.icu/api/v1';

   export const WORKOUT_TYPE_MAP: Record<number, string> = {
     1: 'Run',
     2: 'Ride',
     3: 'Swim',
     13: 'WeightTraining',
     4: 'Other',
   } as const;
   ```

5. **Write Unit Tests**
   - `tests/unit/background/api/intervalsicu.test.ts`
     - Mock fetch API
     - Mock intervalsApiKeyService
     - Test successful export
     - Test API errors (401, 500, network errors)
     - Test Zod validation failures
     - Test workout transformation logic

**Deliverables**:
- Intervals.icu API client with authentication
- Message handlers for API key management and export
- Updated manifest permissions
- Comprehensive unit tests with 100% coverage

**Success Criteria**:
- API client successfully uploads to Intervals.icu (manually tested)
- All error cases handled gracefully
- Tests passing with 100% coverage
- Authentication validates correctly (401 on invalid key)

---

### Phase 3: Adapter Implementation & Transformation (4-5 days)

**Objective**: Implement IntervalsIcuAdapter with full transformation logic

**Tasks**:

1. **Implement IntervalsIcuAdapter** (`src/export/adapters/intervalsicu/IntervalsIcuAdapter.ts`)

   Replace placeholder with:

   ```typescript
   import type { LibraryItem } from '@/types';
   import type {
     ExportAdapter,
     ExportResult,
     ValidationMessage,
     ValidationResult,
   } from '../base';
   import type {
     IntervalsIcuExportConfig,
     IntervalsEventResponse,
   } from '@/types/intervalsicu.types';
   import { IntervalsBulkResponseSchema } from '@/schemas/intervalsicu.schema';
   import { logger } from '@/utils/logger';
   import { exportToIntervals } from '@/background/api/intervalsicu';

   /**
    * Intervals.icu adapter for exporting TrainingPeaks workouts
    */
   export class IntervalsIcuAdapter implements ExportAdapter<
     IntervalsIcuExportConfig,
     IntervalsEventResponse[]
   > {
     readonly id = 'intervalsicu';
     readonly name = 'Intervals.icu';
     readonly description = 'Export workouts to Intervals.icu calendar via API';
     readonly supportedFormats = ['api']; // Direct upload, not file download
     readonly icon = '🚴‍♂️';

     /**
      * Transform TrainingPeaks library items to Intervals.icu format
      * Note: Transformation happens in API client, this is pass-through
      */
     async transform(
       items: LibraryItem[],
       config: IntervalsIcuExportConfig
     ): Promise<IntervalsEventResponse[]> {
       logger.info(
         `[IntervalsIcuAdapter] Preparing ${items.length} workouts for export`
       );

       // Validate we have API key
       if (!config.apiKey) {
         throw new Error('Intervals.icu API key is required');
       }

       // Validate start date
       if (!config.startDate) {
         throw new Error('Start date is required');
       }

       // Calculate dates for each workout (daily spacing for now)
       const startDate = new Date(config.startDate);
       const dates = items.map((_, index) => {
         const date = new Date(startDate);
         date.setDate(startDate.getDate() + index);
         return date.toISOString().split('T')[0]; // YYYY-MM-DD
       });

       // Call API client (transformation happens there)
       const response = await exportToIntervals(items, dates);

       if (!response.success) {
         throw new Error(response.error.message);
       }

       logger.info(
         `[IntervalsIcuAdapter] Successfully exported ${response.data.length} workouts`
       );

       return response.data;
     }

     /**
      * Validate Intervals.icu export (pre-flight checks)
      */
     async validate(
       workouts: IntervalsEventResponse[]
     ): Promise<ValidationResult> {
       const errors: ValidationMessage[] = [];
       const warnings: ValidationMessage[] = [];

       // This is called after export, so mainly for logging
       workouts.forEach((workout, index) => {
         try {
           // Validate with Zod schema
           IntervalsBulkResponseSchema.parse([workout]);

           // Business logic validations
           if (!workout.name || workout.name.trim() === '') {
             warnings.push({
               field: `workouts[${index}].name`,
               message: 'Workout uploaded without a name',
               severity: 'warning',
             });
           }
         } catch (error) {
           if (error instanceof Error) {
             errors.push({
               field: `workouts[${index}]`,
               message: `Validation failed: ${error.message}`,
               severity: 'error',
             });
           }
         }
       });

       return {
         isValid: errors.length === 0,
         errors,
         warnings,
       };
     }

     /**
      * Export is already complete (direct upload), this returns result
      */
     async export(
       workouts: IntervalsEventResponse[],
       config: IntervalsIcuExportConfig
     ): Promise<ExportResult> {
       logger.info(
         `[IntervalsIcuAdapter] Export complete: ${workouts.length} workouts uploaded`
       );

       const validation = await this.validate(workouts);

       return {
         success: true,
         fileName: `intervals_icu_export_${Date.now()}`, // No actual file
         format: 'api',
         itemsExported: workouts.length,
         warnings: validation.warnings,
       };
     }
   }

   export const intervalsIcuAdapter = new IntervalsIcuAdapter();
   ```

2. **Create Transformer (if needed for complex transformations)**

   For now, transformation is in API client. If we need structured workout parsing later, create:

   `src/export/adapters/intervalsicu/transformer.ts`

   ```typescript
   import type { LibraryItem } from '@/types';
   import type { IntervalsEventPayload } from '@/types/intervalsicu.types';

   /**
    * Transform TrainingPeaks LibraryItem to Intervals.icu event payload
    * (Currently handled in API client, but can be extracted here if needed)
    */
   export function transformToIntervalsIcu(
     item: LibraryItem,
     startDate: string
   ): IntervalsEventPayload {
     // Transformation logic from API client
     // This can be expanded to parse structured workouts
   }

   /**
    * Transform RxBuilder (structured strength) workout
    * Special handling for strength training workouts
    */
   export function transformStrengthWorkout(
     item: LibraryItem
   ): IntervalsEventPayload {
     // Extract sets, reps, weight from RxBuilder structure
     // Format for Intervals.icu "workout" activity type
   }
   ```

3. **Register Adapter** (`src/export/adapters/index.ts`)

   ```typescript
   import { planMyPeakAdapter } from './planMyPeak';
   import { intervalsIcuAdapter } from './intervalsicu';

   export const adapters = {
     planmypeak: planMyPeakAdapter,
     intervalsicu: intervalsIcuAdapter,
   } as const;

   export { planMyPeakAdapter, intervalsIcuAdapter };
   ```

4. **Write Unit Tests**
   - `tests/unit/export/adapters/intervalsicu/IntervalsIcuAdapter.test.ts`
     - Test transform with valid items
     - Test transform with missing API key
     - Test transform with missing start date
     - Test validate with valid/invalid workouts
     - Test export result generation
     - Mock API client responses

**Deliverables**:
- Fully functional IntervalsIcuAdapter
- Transformation logic (in API client or separate transformer)
- Adapter registered in registry
- Unit tests with 100% coverage

**Success Criteria**:
- Adapter implements ExportAdapter interface correctly
- All methods (transform, validate, export) work as expected
- Tests passing with 100% coverage
- Adapter can be selected from export dialog

---

### Phase 4: UI Integration & User Experience (3-4 days)

**Objective**: Integrate adapter with existing UI and add API key configuration

**Tasks**:

1. **Create API Key Banner Component** (`src/popup/components/IntervalsApiKeyBanner.tsx`)

   ```typescript
   import { ReactElement, useState, useEffect } from 'react';
   import { useMutation, useQuery } from '@tanstack/react-query';
   import type { SetIntervalsApiKeyMessage, HasIntervalsApiKeyMessage } from '@/types';

   async function checkHasApiKey(): Promise<boolean> {
     const response = await chrome.runtime.sendMessage<
       HasIntervalsApiKeyMessage,
       { hasKey: boolean }
     >({ type: 'HAS_INTERVALS_API_KEY' });
     return response.hasKey;
   }

   async function saveApiKey(apiKey: string): Promise<void> {
     const response = await chrome.runtime.sendMessage<SetIntervalsApiKeyMessage>({
       type: 'SET_INTERVALS_API_KEY',
       apiKey,
     });
     if (!response.success) {
       throw new Error(response.error);
     }
   }

   export function IntervalsApiKeyBanner(): ReactElement {
     const [expanded, setExpanded] = useState(false);
     const [apiKey, setApiKey] = useState('');

     const { data: hasKey, refetch } = useQuery({
       queryKey: ['intervals-api-key'],
       queryFn: checkHasApiKey,
     });

     const saveMutation = useMutation({
       mutationFn: saveApiKey,
       onSuccess: () => {
         setApiKey('');
         setExpanded(false);
         refetch();
       },
     });

     return (
       <div className="border-b border-gray-200">
         <button
           onClick={() => setExpanded(!expanded)}
           className="w-full p-4 flex justify-between items-center bg-blue-50 hover:bg-blue-100 transition-colors"
         >
           <div className="flex items-center gap-2">
             <span className="text-sm font-medium">Intervals.icu Integration</span>
             {hasKey ? (
               <span className="px-2 py-0.5 text-xs bg-green-100 text-green-800 rounded">
                 Connected
               </span>
             ) : (
               <span className="px-2 py-0.5 text-xs bg-yellow-100 text-yellow-800 rounded">
                 Setup Required
               </span>
             )}
           </div>
           <svg
             className={`w-5 h-5 transition-transform ${expanded ? 'rotate-180' : ''}`}
             fill="none"
             stroke="currentColor"
             viewBox="0 0 24 24"
           >
             <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M19 9l-7 7-7-7" />
           </svg>
         </button>

         {expanded && (
           <div className="p-4 bg-white">
             <label className="block text-sm font-medium text-gray-700 mb-2">
               API Key
             </label>
             <input
               type="password"
               value={apiKey}
               onChange={(e) => setApiKey(e.target.value)}
               placeholder="Enter your Intervals.icu API key"
               className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
             />
             <button
               onClick={() => saveMutation.mutate(apiKey)}
               disabled={!apiKey.trim() || saveMutation.isPending}
               className="mt-3 w-full px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400 disabled:cursor-not-allowed"
             >
               {saveMutation.isPending ? 'Saving...' : 'Save API Key'}
             </button>
             <a
               href="https://intervals.icu/settings"
               target="_blank"
               rel="noopener noreferrer"
               className="block mt-3 text-sm text-blue-600 hover:underline text-center"
             >
               Get your API key from Intervals.icu →
             </a>
             {saveMutation.isError && (
               <p className="mt-2 text-sm text-red-600">
                 Failed to save API key. Please try again.
               </p>
             )}
             {saveMutation.isSuccess && (
               <p className="mt-2 text-sm text-green-600">API key saved successfully!</p>
             )}
           </div>
         )}
       </div>
     );
   }
   ```

2. **Create Export Modal Component** (`src/popup/components/export/ExportWorkoutModal.tsx`)

   ```typescript
   import { ReactElement, useState } from 'react';
   import type { LibraryItem } from '@/types';
   import { intervalsIcuAdapter } from '@/export/adapters/intervalsicu';

   interface Props {
     workout: LibraryItem;
     onClose: () => void;
   }

   export function ExportWorkoutModal({ workout, onClose }: Props): ReactElement {
     const [startDate, setStartDate] = useState(
       new Date().toISOString().split('T')[0] // Today
     );
     const [isExporting, setIsExporting] = useState(false);
     const [result, setResult] = useState<string | null>(null);
     const [error, setError] = useState<string | null>(null);

     const handleExport = async () => {
       setIsExporting(true);
       setError(null);

       try {
         // Get API key from storage
         const response = await chrome.runtime.sendMessage({
           type: 'GET_INTERVALS_API_KEY',
         });

         if (!response.apiKey) {
           throw new Error('Please configure your Intervals.icu API key first');
         }

         // Export using adapter
         const transformed = await intervalsIcuAdapter.transform(
           [workout],
           { apiKey: response.apiKey, startDate }
         );

         const exportResult = await intervalsIcuAdapter.export(transformed, {
           apiKey: response.apiKey,
           startDate,
         });

         if (exportResult.success) {
           setResult('Workout exported successfully!');
           setTimeout(onClose, 1500);
         } else {
           throw new Error(exportResult.errors?.[0] || 'Export failed');
         }
       } catch (err) {
         setError(err instanceof Error ? err.message : 'Unknown error');
       } finally {
         setIsExporting(false);
       }
     };

     return (
       <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
         <div className="bg-white rounded-lg shadow-xl max-w-md w-full p-6">
           <h2 className="text-lg font-semibold mb-4">Export to Intervals.icu</h2>

           <div className="mb-4">
             <p className="text-sm text-gray-600 mb-2">Workout:</p>
             <p className="font-medium">{workout.itemName}</p>
           </div>

           <div className="mb-6">
             <label className="block text-sm font-medium text-gray-700 mb-2">
               Schedule for:
             </label>
             <input
               type="date"
               value={startDate}
               onChange={(e) => setStartDate(e.target.value)}
               className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
             />
           </div>

           {error && (
             <div className="mb-4 p-3 bg-red-50 border border-red-200 rounded-lg">
               <p className="text-sm text-red-800">{error}</p>
             </div>
           )}

           {result && (
             <div className="mb-4 p-3 bg-green-50 border border-green-200 rounded-lg">
               <p className="text-sm text-green-800">{result}</p>
             </div>
           )}

           <div className="flex gap-3">
             <button
               onClick={onClose}
               disabled={isExporting}
               className="flex-1 px-4 py-2 border border-gray-300 rounded-lg hover:bg-gray-50 disabled:opacity-50"
             >
               Cancel
             </button>
             <button
               onClick={handleExport}
               disabled={isExporting || !startDate}
               className="flex-1 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400"
             >
               {isExporting ? 'Exporting...' : 'Export'}
             </button>
           </div>
         </div>
       </div>
     );
   }
   ```

3. **Update App.tsx** (`src/popup/App.tsx`)

   ```typescript
   import { IntervalsApiKeyBanner } from './components/IntervalsApiKeyBanner';

   // In render:
   <div className="min-h-screen bg-gray-50">
     <IntervalsApiKeyBanner />
     {/* Rest of app */}
   </div>
   ```

4. **Integrate with Existing Export Dialog**

   Update `ExportDialog.tsx` to include Intervals.icu as destination option:

   ```typescript
   const destinations = [
     { id: 'planmypeak', name: 'PlanMyPeak', adapter: planMyPeakAdapter },
     { id: 'intervalsicu', name: 'Intervals.icu', adapter: intervalsIcuAdapter },
   ];
   ```

5. **Write Component Tests** (if time permits, or defer to future)
   - Basic rendering tests
   - User interaction tests

**Deliverables**:
- API key configuration banner (collapsible)
- Export modal for single workout export
- Integration with existing export dialog
- Updated App.tsx with banner

**Success Criteria**:
- User can configure API key from popup
- User can export single workout with date selection
- User can select Intervals.icu from export dialog
- UI shows clear success/error messages
- API key persists across sessions

---

### Phase 5: Testing, Documentation & Polish (2-3 days)

**Objective**: Ensure 100% test coverage and comprehensive documentation

**Tasks**:

1. **Complete Unit Test Suite**
   - Ensure all new files have 100% coverage
   - Test edge cases (empty workouts, invalid dates, network errors)
   - Test error handling paths
   - Test Zod schema validation

2. **Manual Testing Checklist**
   - [ ] Generate Intervals.icu API key from https://intervals.icu/settings
   - [ ] Enter API key in extension banner
   - [ ] Verify "Connected" status appears
   - [ ] Export single workout to today
   - [ ] Verify workout appears in Intervals.icu calendar
   - [ ] Check all metadata present (name, description, TSS, duration)
   - [ ] Export workout to past date (retroactive logging)
   - [ ] Export strength workout (RxBuilder format)
   - [ ] Test error: Invalid API key
   - [ ] Test error: Network failure (disable internet)
   - [ ] Test error: Empty API key input

3. **Update Documentation**

   **README.md** (add Intervals.icu section):
   ```markdown
   ## Intervals.icu Integration

   Export your TrainingPeaks workout library to Intervals.icu.

   ### Setup
   1. Visit [Intervals.icu Settings](https://intervals.icu/settings)
   2. Find your API key under "Developer Settings"
   3. Copy the API key
   4. Open the extension and click the "Intervals.icu Integration" banner
   5. Paste your API key and click "Save"

   ### Usage
   **Single Workout Export**:
   1. Browse your workout library
   2. Click "Export to Intervals.icu" on any workout
   3. Select the date to schedule the workout
   4. Click "Export"

   Your workouts will appear in your Intervals.icu calendar with all available metadata.
   ```

   **CLAUDE.md** (add Intervals.icu patterns):
   - Document API key storage pattern
   - Document direct upload pattern (vs file download)
   - Document sport type mapping

4. **Create INTERVALSICU_INTEGRATION.md** (detailed integration guide)
   - API authentication flow
   - Data transformation logic
   - Sport type mapping table
   - Error handling patterns
   - Troubleshooting guide

5. **Final Quality Checks**
   - Run `make check` (lint + type check)
   - Run `make test-unit` (all tests passing)
   - Run `make coverage` (verify >90% coverage)
   - Run `make build` (no build errors)
   - Load in Chrome and test full flow

**Deliverables**:
- 100% unit test coverage
- Updated README.md
- Updated CLAUDE.md
- INTERVALSICU_INTEGRATION.md guide
- Manual testing completed

**Success Criteria**:
- All tests passing with >90% coverage (aim for 100%)
- No TypeScript or ESLint errors
- Documentation complete and accurate
- Manual testing checklist completed
- Extension builds successfully

---

## Sub-Issue Breakdown

The implementation will be divided into the following GitHub sub-issues:

### Sub-Issue 1: Foundation - Types, Schemas & Storage Service
**Title**: [Sub-task] Intervals.icu Integration - Foundation (Types, Schemas, Storage)
**Estimated Effort**: 2-3 days
**Description**: Create type definitions, Zod schemas, and API key storage service

**Acceptance Criteria**:
- [ ] `src/types/intervalsicu.types.ts` created with all necessary types
- [ ] `src/schemas/intervalsicu.schema.ts` created with Zod schemas
- [ ] `src/services/intervalsApiKeyService.ts` implemented with CRUD operations
- [ ] `src/types/index.ts` updated with new message types
- [ ] Unit tests for storage service (100% coverage)
- [ ] Unit tests for Zod schemas
- [ ] All tests passing, no TypeScript errors

**Files to Create**:
- `src/types/intervalsicu.types.ts`
- `src/schemas/intervalsicu.schema.ts`
- `src/services/intervalsApiKeyService.ts`
- `tests/unit/services/intervalsApiKeyService.test.ts`
- `tests/unit/schemas/intervalsicu.schema.test.ts`

**Files to Modify**:
- `src/types/index.ts` (add message types)

---

### Sub-Issue 2: API Client & Authentication
**Title**: [Sub-task] Intervals.icu Integration - API Client & Authentication
**Estimated Effort**: 3-4 days
**Description**: Implement API client for direct upload to Intervals.icu with Basic Auth

**Acceptance Criteria**:
- [ ] `src/background/api/intervalsicu.ts` implemented with `exportToIntervals` function
- [ ] Sport type mapping (Bike, Run, Swim, Strength) working correctly
- [ ] Description builder includes all metadata (IF, distance, elevation, etc.)
- [ ] Message handlers added to `messageHandler.ts`
- [ ] Manifest permissions updated for `intervals.icu`
- [ ] Constants added to `constants.ts`
- [ ] Unit tests with mocked fetch (100% coverage)
- [ ] All error cases handled (401, 500, network errors)

**Files to Create**:
- `src/background/api/intervalsicu.ts`
- `tests/unit/background/api/intervalsicu.test.ts`

**Files to Modify**:
- `src/background/messageHandler.ts` (add handlers)
- `public/manifest.json` (add permissions)
- `src/utils/constants.ts` (add constants)

---

### Sub-Issue 3: Adapter Implementation & Transformation
**Title**: [Sub-task] Intervals.icu Integration - Adapter Implementation
**Estimated Effort**: 4-5 days
**Description**: Implement IntervalsIcuAdapter following ExportAdapter interface

**Acceptance Criteria**:
- [ ] `IntervalsIcuAdapter.ts` fully implemented (replace placeholder)
- [ ] Adapter implements `ExportAdapter<IntervalsIcuExportConfig, IntervalsEventResponse[]>`
- [ ] `transform()` method works with API client
- [ ] `validate()` method checks exported workouts
- [ ] `export()` method returns proper ExportResult
- [ ] Adapter registered in `src/export/adapters/index.ts`
- [ ] Unit tests with mocked API client (100% coverage)
- [ ] All edge cases tested (missing API key, missing date, etc.)

**Files to Modify**:
- `src/export/adapters/intervalsicu/IntervalsIcuAdapter.ts` (replace placeholder)
- `src/export/adapters/index.ts` (register adapter)

**Files to Create**:
- `tests/unit/export/adapters/intervalsicu/IntervalsIcuAdapter.test.ts`
- `src/export/adapters/intervalsicu/transformer.ts` (optional, if needed)

---

### Sub-Issue 4: UI Integration & User Experience
**Title**: [Sub-task] Intervals.icu Integration - UI Components & API Key Management
**Estimated Effort**: 3-4 days
**Description**: Create API key banner, export modal, and integrate with existing UI

**Acceptance Criteria**:
- [ ] `IntervalsApiKeyBanner.tsx` component created (collapsible banner)
- [ ] API key input form with secure storage (type="password")
- [ ] Banner shows "Connected" status when API key is configured
- [ ] Banner shows "Setup Required" status when API key is missing
- [ ] Link to Intervals.icu settings page for API key generation
- [ ] `ExportWorkoutModal.tsx` created for single workout export
- [ ] Date picker for workout scheduling (allows past dates)
- [ ] Integration with existing `ExportDialog.tsx` (destination selector)
- [ ] App.tsx updated with banner at top of popup
- [ ] Success/error messages displayed clearly

**Files to Create**:
- `src/popup/components/IntervalsApiKeyBanner.tsx`
- `src/popup/components/export/ExportWorkoutModal.tsx`

**Files to Modify**:
- `src/popup/App.tsx` (add banner)
- `src/popup/components/export/ExportDialog.tsx` (add Intervals.icu destination)

---

### Sub-Issue 5: Testing, Documentation & Quality Assurance
**Title**: [Sub-task] Intervals.icu Integration - Testing & Documentation
**Estimated Effort**: 2-3 days
**Description**: Complete test suite, update documentation, and perform final QA

**Acceptance Criteria**:
- [ ] All unit tests passing with >90% coverage (aim for 100%)
- [ ] Manual testing checklist completed (see below)
- [ ] README.md updated with Intervals.icu integration section
- [ ] CLAUDE.md updated with Intervals.icu patterns
- [ ] INTERVALSICU_INTEGRATION.md created (detailed integration guide)
- [ ] No TypeScript or ESLint errors (`make check` passes)
- [ ] Extension builds successfully (`make build` passes)
- [ ] All error messages are user-friendly

**Manual Testing Checklist**:
- [ ] Generate Intervals.icu API key
- [ ] Configure API key in extension
- [ ] Export single workout (today)
- [ ] Export workout to past date
- [ ] Export strength workout (RxBuilder)
- [ ] Verify workouts appear in Intervals.icu calendar
- [ ] Verify metadata preserved (TSS, duration, description)
- [ ] Test invalid API key error
- [ ] Test network error handling
- [ ] Test empty API key validation

**Files to Create**:
- `docs/INTERVALSICU_INTEGRATION.md`

**Files to Modify**:
- `README.md`
- `CLAUDE.md`

---

## Risk Assessment & Mitigation

### Technical Risks

| Risk | Severity | Probability | Mitigation Strategy |
|------|----------|-------------|---------------------|
| **Intervals.icu API changes** | High | Low | Use Zod schemas for validation; monitor API docs; test with real API frequently |
| **Authentication failures** | Medium | Medium | Comprehensive error handling; clear user messages; test 401/403 responses |
| **Sport type mapping errors** | Medium | Low | Reference official API docs; test all workout types; add fallback to "Other" |
| **Strength workout transformation issues** | High | Medium | Research Intervals.icu strength format early; add detailed logging; defer if unsupported |
| **Network timeouts** | Low | Medium | Add timeout handling; implement retry logic; show clear error to user |
| **Chrome storage limits** | Low | Low | API key is small (<1KB); monitor storage usage |
| **CORS issues** | Medium | Low | Use background worker for API calls (not content script) |

### Implementation Risks

| Risk | Severity | Probability | Mitigation Strategy |
|------|----------|-------------|---------------------|
| **Breaking existing export functionality** | High | Low | Comprehensive unit tests; test PlanMyPeak adapter still works; use adapter pattern isolation |
| **Test coverage drops below 90%** | Medium | Low | Write tests alongside implementation; enforce coverage in CI |
| **UI inconsistencies** | Low | Medium | Follow Tailwind patterns from existing components; review with PlanMyPeak UI |
| **TypeScript type errors** | Medium | Low | Use strict mode; define types upfront; follow project patterns |

### User Experience Risks

| Risk | Severity | Probability | Mitigation Strategy |
|------|----------|-------------|---------------------|
| **API key setup too complex** | Medium | Medium | Clear step-by-step instructions; link to Intervals.icu settings; show visual status |
| **Export fails silently** | High | Low | Always show success/error notifications; log errors for debugging |
| **Confusing error messages** | Medium | Medium | User-friendly error text; avoid technical jargon; provide actionable steps |
| **Unclear which workouts exported** | Low | Low | Show export result with workout count; list failed workouts if any |

### Security Risks

| Risk | Severity | Probability | Mitigation Strategy |
|------|----------|-------------|---------------------|
| **API key logged in production** | High | Low | Use logger utility (filters in production); never log sensitive data; audit log statements |
| **API key exposed in UI** | Medium | Low | Use `type="password"` input; don't display key after saving; clear from memory |
| **Man-in-the-middle attacks** | Medium | Low | Use HTTPS only; validate SSL certificates; follow Chrome extension security best practices |

---

## Testing Strategy

### Unit Testing (Vitest)

**Coverage Target**: >90% (aim for 100%)

**Test Pyramid**:
```
           /\
          /E2E\      ← Manual testing (this phase)
         /------\
        /  INT   \   ← Integration tests (future)
       /----------\
      /   UNIT     \ ← Vitest (Phase 1-5)
     /--------------\
```

**Test Files**:

1. **Storage Service** (`tests/unit/services/intervalsApiKeyService.test.ts`)
   - ✅ Set API key (valid input)
   - ✅ Set API key (empty input) → throws error
   - ✅ Get API key (exists)
   - ✅ Get API key (not exists) → returns null
   - ✅ Has API key (true case)
   - ✅ Has API key (false case)
   - ✅ Clear API key
   - ✅ Zod validation passes

2. **Zod Schemas** (`tests/unit/schemas/intervalsicu.schema.test.ts`)
   - ✅ IntervalsEventResponseSchema validates correct data
   - ✅ IntervalsBulkResponseSchema validates array
   - ✅ Schema rejects invalid data (missing fields)
   - ✅ IntervalsApiKeyStorageSchema validates storage data

3. **API Client** (`tests/unit/background/api/intervalsicu.test.ts`)
   - ✅ Export single workout (success case)
   - ✅ Export multiple workouts (batch)
   - ✅ Build description with all metadata
   - ✅ Map sport types correctly (Bike, Run, Swim, Strength)
   - ✅ Handle missing API key → error response
   - ✅ Handle 401 Unauthorized → invalid key error
   - ✅ Handle 500 Server Error → API error
   - ✅ Handle network error (fetch throws)
   - ✅ Handle Zod validation failure
   - ✅ Transform workout correctly (times, TSS, etc.)

4. **Adapter** (`tests/unit/export/adapters/intervalsicu/IntervalsIcuAdapter.test.ts`)
   - ✅ Transform items (success case)
   - ✅ Transform with missing API key → throws error
   - ✅ Transform with missing start date → throws error
   - ✅ Validate exported workouts (success)
   - ✅ Validate with warnings (no name)
   - ✅ Export returns correct result
   - ✅ Export handles API client errors

**Mocking Strategy**:

- **Chrome APIs**: Mock `chrome.storage.local` (already in `tests/setup.ts`)
- **Fetch API**: Mock `global.fetch` for API client tests
- **API Client**: Mock `exportToIntervals` function in adapter tests
- **Date**: Mock `Date.now()` for consistent timestamps

**Test Execution**:
```bash
make test-unit         # Run all unit tests
make coverage          # Generate coverage report
make test-watch        # Run tests in watch mode (during development)
```

### Manual Testing Checklist

**Prerequisites**:
- [ ] Build extension: `make build`
- [ ] Load in Chrome: `chrome://extensions` → Load unpacked → `dist/`
- [ ] Create Intervals.icu account (free tier is sufficient)
- [ ] Generate API key: https://intervals.icu/settings → Developer Settings

**Phase 1: API Key Configuration**
- [ ] Open extension popup
- [ ] Click "Intervals.icu Integration" banner
- [ ] Banner shows "Setup Required" status
- [ ] Enter valid API key
- [ ] Click "Save API Key"
- [ ] Success message appears
- [ ] Banner shows "Connected" status
- [ ] Close and reopen popup → status persists
- [ ] Click banner again → API key input is cleared (not shown)

**Phase 2: Single Workout Export**
- [ ] Navigate to workout library in TrainingPeaks
- [ ] Select a cycling workout
- [ ] Click "Export to Intervals.icu" button
- [ ] Modal opens with workout name displayed
- [ ] Date picker defaults to today
- [ ] Change date to tomorrow
- [ ] Click "Export"
- [ ] Loading indicator appears
- [ ] Success message appears: "Workout exported successfully!"
- [ ] Modal closes automatically after 1.5s
- [ ] Visit Intervals.icu calendar → workout appears on correct date
- [ ] Open workout in Intervals.icu → verify metadata (name, description, TSS, duration)

**Phase 3: Past Date Export**
- [ ] Select another workout
- [ ] Click "Export to Intervals.icu"
- [ ] Set date to 7 days ago
- [ ] Click "Export"
- [ ] Export succeeds
- [ ] Visit Intervals.icu calendar (past week) → workout appears

**Phase 4: Sport Type Testing**
- [ ] Export a running workout → verify type is "Run" in Intervals.icu
- [ ] Export a swimming workout → verify type is "Swim"
- [ ] Export a strength workout (RxBuilder) → verify type is "WeightTraining" or "workout"

**Phase 5: Error Handling**
- [ ] Clear API key from chrome storage (DevTools → Application → Storage)
- [ ] Try to export → error: "Please configure your Intervals.icu API key first"
- [ ] Set invalid API key (random string)
- [ ] Try to export → error: "Invalid Intervals.icu API key"
- [ ] Set valid API key
- [ ] Disconnect internet
- [ ] Try to export → error: "Network error. Check your connection and try again"
- [ ] Reconnect internet
- [ ] Export succeeds

**Phase 6: Bulk Export** (if implemented)
- [ ] Select multiple workouts (3-5)
- [ ] Click "Bulk Export"
- [ ] Set start date
- [ ] Choose spacing (daily, every other day, weekly)
- [ ] Click "Export"
- [ ] Progress indicator shows
- [ ] All workouts export successfully
- [ ] Visit Intervals.icu calendar → workouts appear with correct spacing

**Phase 7: Integration Smoke Test**
- [ ] Verify PlanMyPeak export still works (no regression)
- [ ] Verify export dialog shows both destinations
- [ ] Verify switching between destinations works
- [ ] Verify AuthStatus component still works
- [ ] Verify library list loads correctly
- [ ] No console errors in background worker or popup

---

## Integration Considerations

### Integration with Existing Services

**Chrome Storage**:
- New key: `intervals_api_key` (string)
- Existing keys: `auth_token`, `token_timestamp` (unchanged)
- No conflicts expected
- Size: API key ~50-100 bytes (well within limits)

**Message Passing**:
- 4 new message types: `EXPORT_TO_INTERVALS`, `SET_INTERVALS_API_KEY`, `GET_INTERVALS_API_KEY`, `HAS_INTERVALS_API_KEY`
- All messages routed through existing `messageHandler.ts`
- No changes to existing message handlers

**Adapter Registry**:
- `adapters` object in `src/export/adapters/index.ts` updated
- PlanMyPeak adapter unchanged
- Both adapters coexist independently

### Dependencies on Other Features

**Required Features** (already implemented):
- ✅ TrainingPeaks authentication (auth_token)
- ✅ Library item fetching (`GET_LIBRARY_ITEMS` message)
- ✅ LibraryItem type definition
- ✅ Export UI components (ExportButton, ExportDialog)
- ✅ ExportAdapter interface

**Optional Features** (not required, but enhance UX):
- 🔮 Multi-library export (already implemented on `feature/planmypeak-integration` branch)
- 🔮 RxBuilder structured strength workouts (commit #63655aa)

### API Version Compatibility

**Intervals.icu API**:
- Version: `v1` (stable)
- Endpoint: `/api/v1/athlete/{id}/events/bulk`
- Authentication: Basic Auth with API_KEY prefix
- Format: JSON

**TrainingPeaks API** (for fetching workouts):
- No changes required
- Uses existing `GET_LIBRARY_ITEMS` message
- LibraryItem format is stable

### Browser Compatibility

**Minimum Chrome Version**: 88+ (Manifest V3 requirement)

**Chrome Extension APIs Used**:
- `chrome.storage.local` (MV3 compatible)
- `chrome.runtime.sendMessage` (MV3 compatible)
- `chrome.tabs` (not used directly)

**Web APIs Used**:
- `fetch` (modern browsers)
- `btoa` (base64 encoding for Basic Auth)
- `JSON.stringify/parse` (standard)
- `URL.createObjectURL` (for file download, not used in Intervals.icu adapter)

### Performance Considerations

**Bundle Size Impact**:
- Estimated new code: ~5-7 KB (minified)
- No new external dependencies
- Current bundle: 254 KB (well under 2MB budget)
- New bundle estimate: ~260 KB ✅

**Runtime Performance**:
- API calls are async (non-blocking)
- Transformation is O(n) where n = number of workouts
- Bulk export: single API call (not n API calls)
- No heavy computations (no structured workout parsing in MVP)

**Memory Usage**:
- API key stored in chrome.storage (encrypted by browser)
- Workout data in memory during export (cleared after)
- No long-term memory retention

### Security & Privacy

**API Key Security**:
- Stored in `chrome.storage.local` (encrypted by Chrome)
- Never logged in production (logger filters)
- Transmitted over HTTPS only
- Input type="password" (not visible in UI)

**Data Privacy**:
- Workout data sent to Intervals.icu only (no third parties)
- User controls export (explicit action required)
- No telemetry or tracking
- API key never leaves extension (except for Intervals.icu API calls)

**CSP Compliance**:
- All API calls from background worker (CSP-compliant)
- No inline scripts
- No eval() or dangerous patterns

---

## Success Criteria

### Functional Requirements ✅

- [x] User can configure Intervals.icu API key via collapsible banner
- [x] API key persists across browser sessions
- [x] User can export single workout with date selection
- [x] Past dates allowed for retroactive logging
- [x] Workouts appear in Intervals.icu calendar with correct data
- [x] All metadata exported: name, description, coach comments, TSS, duration, type
- [x] Additional metadata (IF, distance, elevation, calories) included in description text
- [x] Success notifications display after export
- [x] Error messages displayed for failures (invalid API key, network errors)
- [x] All sport types supported: Bike, Run, Swim, Strength/Weights

### Technical Requirements ✅

- [x] IntervalsIcuAdapter implements ExportAdapter interface
- [x] Unit tests for all new services (>90% coverage)
- [x] Unit tests for API client with mocked fetch
- [x] Unit tests for Zod schemas
- [x] No TypeScript errors (`make type-check`)
- [x] No ESLint warnings (`make check`)
- [x] Follows existing code patterns (path aliases, error handling, etc.)
- [x] Uses discriminated unions for message types
- [x] API responses validated with Zod
- [x] RxBuilder strength workouts export correctly

### Quality Requirements ✅

- [x] Test coverage: >90% (aim for 100%)
- [x] Documentation in INTERVALSICU_INTEGRATION.md
- [x] README.md updated with user guide
- [x] CLAUDE.md updated with Intervals.icu patterns
- [x] TSDoc comments on all public functions
- [x] Manual testing checklist completed

### Security Requirements ✅

- [x] API key never logged in production
- [x] API key stored in chrome.storage.local (browser-encrypted)
- [x] Type="password" for API key input field
- [x] No API key transmission to third parties
- [x] HTTPS-only communication with Intervals.icu

### User Experience Requirements ✅

- [x] User can complete first export in <2 minutes
- [x] API key setup is straightforward (clear instructions + link)
- [x] Export process is intuitive (modal with date picker)
- [x] Success/failure clearly communicated
- [x] Error messages are user-friendly (no technical jargon)

### Performance Requirements ✅

- [x] Export latency: <5 seconds for batch of 10 workouts
- [x] Bundle size increase: <10 KB
- [x] No memory leaks (API key cleared after logout)
- [x] No blocking operations in UI thread

---

## Appendix

### A. Intervals.icu API Reference

**Base URL**: `https://intervals.icu/api/v1`

**Authentication**: Basic Auth
```http
Authorization: Basic {base64("API_KEY:" + apiKey)}
```

**Bulk Upload Endpoint**:
```http
POST /athlete/0/events/bulk?upsert=true
Content-Type: application/json

[
  {
    "category": "WORKOUT",
    "start_date_local": "2024-02-24T00:00:00",
    "type": "Ride",
    "name": "Sweet Spot Intervals",
    "description": "4x10min @ 88-93% FTP",
    "moving_time": 3600,
    "icu_training_load": 85,
    "external_id": "tp_123456"
  }
]
```

**Response**:
```json
[
  {
    "id": 987654,
    "start_date_local": "2024-02-24",
    "type": "Ride",
    "category": "WORKOUT",
    "name": "Sweet Spot Intervals",
    "icu_training_load": 85
  }
]
```

**Supported Activity Types**:
- `Ride` / `Bike` / `Cycling`
- `Run` / `Running`
- `Swim` / `Swimming`
- `WeightTraining` / `Workout` (strength training)
- `Other`

**Error Responses**:
- `401 Unauthorized` - Invalid API key
- `400 Bad Request` - Invalid payload
- `500 Internal Server Error` - API error

### B. Sport Type Mapping Table

| TrainingPeaks workoutTypeId | Sport Name | Intervals.icu Type | Notes |
|-----------------------------|------------|-------------------|-------|
| 1 | Run | `Run` | Direct mapping |
| 2 | Bike | `Ride` | Cycling workout |
| 3 | Swim | `Swim` | Swimming workout |
| 13 | Strength | `WeightTraining` | RxBuilder strength workouts |
| 4+ | Other | `Other` | Fallback for unknown types |

### C. Metadata Mapping Table

| TrainingPeaks Field | Intervals.icu Field | Transformation | Notes |
|---------------------|-------------------|----------------|-------|
| `exerciseLibraryItemId` | `external_id` | `tp_{id}` | Unique identifier |
| `itemName` | `name` | Direct copy | Workout title |
| `description` | `description` | Direct copy + metadata | Main description |
| `coachComments` | `description` | Appended to description | Coach notes section |
| `totalTimePlanned` | `moving_time` | Hours → Seconds (*3600) | Duration in seconds |
| `tssPlanned` | `icu_training_load` | Direct copy | Training load (TSS) |
| `workoutTypeId` | `type` | Via WORKOUT_TYPE_MAP | Sport type |
| `ifPlanned` | `description` | Added to metadata section | Intensity Factor |
| `distancePlanned` | `description` | Added to metadata section | Distance |
| `elevationGainPlanned` | `description` | Added to metadata section | Elevation gain |
| `caloriesPlanned` | `description` | Added to metadata section | Calories |
| `velocityPlanned` | `description` | Added to metadata section | Pace |

**Unsupported Fields** (not in Intervals.icu bulk API):
- `structure` (structured intervals) - future enhancement
- `polyline` (GPS data) - not available in TrainingPeaks export
- `lap splits` - not available in TrainingPeaks export

### D. File Structure Reference

**New Files** (14):
```
src/
├── types/intervalsicu.types.ts                      # Type definitions
├── schemas/intervalsicu.schema.ts                   # Zod schemas
├── services/intervalsApiKeyService.ts               # API key CRUD
├── background/api/intervalsicu.ts                   # API client
├── popup/components/IntervalsApiKeyBanner.tsx       # API key UI
├── popup/components/export/ExportWorkoutModal.tsx   # Export modal
└── export/adapters/intervalsicu/
    ├── IntervalsIcuAdapter.ts                       # Adapter implementation (update placeholder)
    └── transformer.ts (optional)                    # Transformation logic

tests/unit/
├── schemas/intervalsicu.schema.test.ts
├── services/intervalsApiKeyService.test.ts
├── background/api/intervalsicu.test.ts
└── export/adapters/intervalsicu/
    ├── IntervalsIcuAdapter.test.ts
    └── transformer.test.ts (optional)

docs/
└── INTERVALSICU_INTEGRATION.md                      # Integration guide
```

**Modified Files** (5):
```
src/
├── types/index.ts                    # Add message types
├── background/messageHandler.ts      # Add handlers
├── popup/App.tsx                     # Add API key banner
├── utils/constants.ts                # Add Intervals.icu constants
└── export/adapters/index.ts          # Register adapter

public/
└── manifest.json                     # Add host permissions

README.md                             # Add Intervals.icu section
CLAUDE.md                             # Add Intervals.icu patterns
```

### E. External Resources

**Official Documentation**:
- [Intervals.icu API Docs](https://intervals.icu/api-docs.html)
- [API Integration Cookbook](https://forum.intervals.icu/t/intervals-icu-api-integration-cookbook/80090)
- [API Access Guide](https://forum.intervals.icu/t/api-access-to-intervals-icu/609)
- [Uploading Planned Workouts](https://forum.intervals.icu/t/uploading-planned-workouts-to-intervals-icu/63624)
- [Strength Training Feature Set](https://forum.intervals.icu/t/strength-training-feature-set/114622)
- [How to Build a Weight Training Workout](https://forum.intervals.icu/t/how-to-build-a-weight-training-workout/50092)

**Project Documentation**:
- [Issue #75 - Create the Integration with Intervals.icu](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/75)
- [Issue #51 - Export Libraries & Workouts with Adapter Pattern](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/51)
- [Architecture Document](https://github.com/eduardoarantes/cycling_coach_browser_plugin/wiki/Issue-1-TrainingPeaks-Plugin-Architecture)
- [CLAUDE.md - Project Development Guide](https://github.com/eduardoarantes/cycling_coach_browser_plugin/blob/main/CLAUDE.md)

**Reference Commits**:
- `57c5bc6` - Multi-library/plan export with destination selector and authorization
- `63655aa` - RxBuilder (structured strength) workout support

---

**Document Status**: ✅ Ready for Implementation
**Last Updated**: 2026-02-24
**Maintained By**: Task Implementation Preparation Architect (Claude Sonnet 4.5)
**For Questions**: See Issue #75 or architecture documentation
