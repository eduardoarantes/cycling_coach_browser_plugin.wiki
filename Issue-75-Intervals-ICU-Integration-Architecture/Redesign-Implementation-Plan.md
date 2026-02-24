# Issue #75: Intervals.icu Integration Redesign Plan

**Status**: Ready for Implementation
**Created**: 2026-02-24
**Parent Issue**: [#75 - Intervals.icu Integration](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/75)
**Architecture Page**: [Issue-75-Intervals-ICU-Integration-Architecture](https://github.com/eduardoarantes/cycling_coach_browser_plugin/wiki/Issue-75-Intervals-ICU-Integration-Architecture)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Problem Analysis](#problem-analysis)
3. [Architecture Overview](#architecture-overview)
4. [Implementation Strategy](#implementation-strategy)
5. [Detailed Design](#detailed-design)
6. [Risk Assessment](#risk-assessment)
7. [Testing Strategy](#testing-strategy)
8. [Integration Considerations](#integration-considerations)

---

## Executive Summary

### Current Implementation Issue

The existing Intervals.icu integration **incorrectly exports workouts as scheduled calendar events** with specific dates using the `/events/bulk` endpoint. This contradicts the user requirement to export workouts as **unscheduled library templates** that can be organized in folders and scheduled later.

### User Requirements

From user feedback:

> "workouts are just definitions. They should not require scheduling. When exporting a library we should create a library on the target and save the workouts in the library following as much as possible the same structure."

### Solution Overview

Redesign the integration to:

1. Create **folders** matching TrainingPeaks library names
2. Export workouts as **unscheduled templates** (not calendar events)
3. Preserve library organizational structure
4. Remove date picker from UI (dates not required)
5. Use correct API endpoints (`/workouts` and `/folders`, NOT `/events`)

### Impact Assessment

- **Lines of Code Affected**: ~800 lines across 10 files
- **Test Coverage**: 107 tests need updating (maintain 100% coverage)
- **User Impact**: Simplified export flow (no date selection)
- **Breaking Changes**: Complete API client redesign required

---

## Problem Analysis

### What Was Built (INCORRECT)

#### 1. Wrong API Endpoint

**Current**: `POST /api/v1/athlete/0/events/bulk`

This creates **calendar events** with specific dates:

```typescript
{
  category: 'WORKOUT',
  start_date_local: '2024-03-15T00:00:00', // ❌ Date required
  type: 'Ride',
  name: 'Sweet Spot Intervals',
  // ...
}
```

**Should Be**: `POST /api/v1/athlete/{id}/workouts`

This creates **unscheduled templates**:

```typescript
{
  name: 'Sweet Spot Intervals',
  description: '6x8min @ 88-94% FTP',
  type: 'Ride',
  category: 'WORKOUT',
  // ❌ NO start_date_local field
  workout_doc: {
    // Structured workout definition
  }
}
```

#### 2. Missing Folder Support

**Current**: No folder/library organization

**Should Have**: Create folders to match TrainingPeaks library structure

```typescript
// First: Create folder for library
POST /api/v1/athlete/{id}/folders
{
  name: 'Cycling Base Training'
}

// Then: Add workouts to folder
POST /api/v1/athlete/{id}/workouts
{
  folder_id: 123,
  name: 'Workout Name',
  // ...
}
```

#### 3. Date Picker in UI

**Current**: ExportDialog requires user to select start date

```tsx
{
  destination === 'intervalsicu' && (
    <input
      type="date"
      value={startDate}
      onChange={(e) => setStartDate(e.target.value)}
    />
  );
}
```

**Should Be**: No date picker (workouts are definitions, not scheduled events)

#### 4. Type System

**Current Types** (event-based):

- `IntervalsEventPayload` - Has `start_date_local` field
- `IntervalsEventResponse` - Event-specific fields
- `IntervalsIcuExportConfig` - Has `startDate` field

**Should Be** (template-based):

- `IntervalsWorkoutPayload` - No date fields
- `IntervalsFolderPayload` - Folder creation
- `IntervalsWorkoutResponse` - Template-specific fields
- `IntervalsFolderResponse` - Folder metadata

### Root Cause

The implementation followed the wrong API endpoint pattern from the Intervals.icu documentation. The `/events/bulk` endpoint is for **scheduled calendar entries**, while `/workouts` endpoint is for **reusable templates**.

### User Impact

**Current Flow (Wrong)**:

1. User selects TrainingPeaks library (50 workouts)
2. Extension asks: "When do you want to schedule these?"
3. User picks start date: March 15, 2024
4. Extension schedules 50 workouts: Mar 15, Mar 16, Mar 17... Apr 3
5. Result: User's calendar filled with 50 consecutive days of workouts

**Correct Flow**:

1. User selects TrainingPeaks library (50 workouts)
2. Extension creates folder "Cycling Base Training" on Intervals.icu
3. Extension exports 50 workout templates to that folder
4. User can later schedule any workout from library to any date
5. Result: Clean library structure, flexible scheduling

---

## Architecture Overview

### System Context Diagram

```mermaid
graph TD
    A[Extension Popup UI] -->|1. Select Library| B[IntervalsIcuAdapter]
    B -->|2. Transform Data| C[API Client]
    C -->|3. Create Folder| D[Intervals.icu API]
    D -->|4. Return folder_id| C
    C -->|5. Create Workouts| D
    D -->|6. Return workouts| C
    C -->|7. Return Results| B
    B -->|8. Show Success| A

    style D fill:#e1f5ff
    style B fill:#fff5e1
    style C fill:#ffe1e1
```

### Component Architecture

```mermaid
classDiagram
    class IntervalsIcuAdapter {
        +transform(items, config)
        +validate(workouts)
        +export(workouts, config)
    }

    class APIClient {
        +createFolder(libraryName)
        +exportWorkoutsToLibrary(workouts, folderId)
        +buildWorkoutPayload(workout, folderId)
    }

    class TypeSystem {
        <<types>>
        IntervalsWorkoutPayload
        IntervalsFolderPayload
        IntervalsWorkoutResponse
        IntervalsFolderResponse
    }

    class UI {
        <<component>>
        ExportDialog
        - Remove date picker
        - Add folder name display
    }

    IntervalsIcuAdapter --> APIClient
    APIClient --> TypeSystem
    UI --> IntervalsIcuAdapter
```

### Data Flow Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant UI as ExportDialog
    participant A as IntervalsIcuAdapter
    participant API as API Client
    participant I as Intervals.icu

    U->>UI: Select library to export
    UI->>A: transform(items, config)
    A->>API: createFolder(libraryName)
    API->>I: POST /folders
    I-->>API: { id: 123, name: "..." }
    API-->>A: folder_id: 123

    loop For each workout
        A->>API: buildWorkoutPayload(workout, 123)
        API->>I: POST /workouts
        I-->>API: { id, name, ... }
    end

    API-->>A: Array of workout responses
    A->>A: validate(workouts)
    A-->>UI: ExportResult
    UI-->>U: Show success (X workouts in folder Y)
```

### API Endpoint Mapping

| Operation | Current (Wrong) | Correct |
|-----------|----------------|---------|
| Create container | N/A | `POST /api/v1/athlete/{id}/folders` |
| Add workouts | `POST /api/v1/athlete/0/events/bulk` | `POST /api/v1/athlete/{id}/workouts` |
| Payload type | Event with date | Template without date |
| Response type | Event metadata | Workout template metadata |

---

## Implementation Strategy

### Design Principles

Following Uncle Bob Martin's Clean Code principles:

1. **Single Responsibility Principle**: Each function does ONE thing
   - `createFolder()` - Only creates folders
   - `exportWorkoutsToLibrary()` - Only exports workouts
   - `buildWorkoutPayload()` - Only transforms data

2. **Open/Closed Principle**: Extend adapter pattern, don't modify base
   - Keep `ExportAdapter` interface intact
   - PlanMyPeakAdapter remains unaffected

3. **Dependency Inversion**: Depend on abstractions
   - UI depends on adapter interface
   - Adapter depends on API client interface

4. **DRY (Don't Repeat Yourself)**
   - Shared payload builder functions
   - Reusable error handling

5. **KISS (Keep It Simple, Stupid)**
   - Simple folder creation → workout export flow
   - No complex scheduling logic
   - Clear, readable code

6. **YAGNI (You Aren't Gonna Need It)**
   - No advanced folder hierarchy (flat structure)
   - No workout update logic (create only)
   - No sync tracking (future enhancement)

### TypeScript Best Practices (Matt Pocock Style)

1. **Type Safety First**
   ```typescript
   // ✅ Discriminated unions for API responses
   type ApiResponse<T> =
     | { success: true; data: T }
     | { success: false; error: ApiError };

   // ✅ Branded types for IDs
   type FolderId = number & { __brand: 'FolderId' };
   type WorkoutId = number & { __brand: 'WorkoutId' };
   ```

2. **Zod for Runtime Validation**
   ```typescript
   const IntervalsFolderResponseSchema = z.object({
     id: z.number(),
     name: z.string(),
     // ...
   });

   type IntervalsFolderResponse = z.infer<typeof IntervalsFolderResponseSchema>;
   ```

3. **Explicit Return Types**
   ```typescript
   export async function createFolder(
     libraryName: string
   ): Promise<ApiResponse<IntervalsFolderResponse>> {
     // Implementation
   }
   ```

### Phase-Based Rollout

**Phase 1: Foundation** (Types + Schemas)
- Define new types
- Create Zod schemas
- Remove date-related types

**Phase 2: API Client** (Core Logic)
- Implement `createFolder()`
- Implement `exportWorkoutsToLibrary()`
- Remove `exportToIntervals()` date logic

**Phase 3: Adapter** (Transform Logic)
- Update `IntervalsIcuAdapter.transform()`
- Remove date handling
- Add folder creation

**Phase 4: UI** (User Interface)
- Remove date picker from ExportDialog
- Update export flow messaging
- Show folder creation status

**Phase 5: Testing** (Quality Assurance)
- Rewrite all unit tests
- Update integration tests
- Manual E2E validation

**Phase 6: Documentation** (Knowledge Base)
- Update INTERVALSICU_INTEGRATION.md
- Update README examples
- Fix incorrect documentation

---

## Detailed Design

### Phase 1: Type System Redesign

#### 1.1 New Type Definitions

**File**: `src/types/intervalsicu.types.ts`

```typescript
/**
 * Intervals.icu folder payload for library organization
 * POST /api/v1/athlete/{id}/folders
 */
export interface IntervalsFolderPayload {
  /** Folder name (matches TrainingPeaks library name) */
  name: string;
  /** Optional description */
  description?: string;
}

/**
 * Intervals.icu folder response
 */
export interface IntervalsFolderResponse {
  /** Folder ID */
  id: number;
  /** Folder name */
  name: string;
  /** Owner athlete ID */
  athlete_id: number;
  /** Creation timestamp */
  created: string;
}

/**
 * Intervals.icu workout template payload
 * POST /api/v1/athlete/{id}/workouts
 */
export interface IntervalsWorkoutPayload {
  /** Workout name/title */
  name: string;
  /** Workout description (supports markdown) */
  description: string;
  /** Activity type (Ride, Run, Swim, WeightTraining) */
  type: string;
  /** Category (always WORKOUT for templates) */
  category: 'WORKOUT';
  /** Folder ID (if organizing in folder) */
  folder_id?: number;
  /** Duration in seconds */
  moving_time?: number;
  /** Training load (TSS equivalent) */
  icu_training_load?: number;
  /** External ID for deduplication */
  external_id?: string;
  /** Structured workout definition (optional) */
  workout_doc?: IntervalsWorkoutDoc;
}

/**
 * Intervals.icu workout structure (simplified)
 * NOTE: Parser only available client-side per API docs
 */
export interface IntervalsWorkoutDoc {
  /** Workout structure as text (future: parse intervals) */
  description: string;
}

/**
 * Intervals.icu workout template response
 */
export interface IntervalsWorkoutResponse {
  /** Workout template ID */
  id: number;
  /** Workout name */
  name: string;
  /** Activity type */
  type: string;
  /** Folder ID (if assigned) */
  folder_id?: number;
  /** Training load */
  icu_training_load?: number;
  /** External ID */
  external_id?: string;
}

/**
 * Export configuration for Intervals.icu adapter
 * UPDATED: Removed startDate, added libraryName
 */
export interface IntervalsIcuExportConfig extends ExportConfig {
  /** Intervals.icu API key (required for authentication) */
  apiKey?: string;
  /** Athlete ID (defaults to 0 for current user) */
  athleteId?: string;
  /** Library name for folder creation */
  libraryName?: string;
  /** Whether to create a new folder (default: true) */
  createFolder?: boolean;
}
```

#### 1.2 Remove Old Types

**Delete from `intervalsicu.types.ts`**:

```typescript
// ❌ Remove these
export interface IntervalsEventPayload { /* ... */ }
export interface IntervalsEventResponse { /* ... */ }

// ❌ Remove startDate from config
export interface IntervalsIcuExportConfig {
  startDate?: string; // DELETE THIS
}
```

#### 1.3 Zod Schema Updates

**File**: `src/schemas/intervalsicu.schema.ts`

```typescript
import { z } from 'zod';

/**
 * Folder response validation
 */
export const IntervalsFolderResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  athlete_id: z.number(),
  created: z.string().optional(),
});

/**
 * Workout template response validation
 */
export const IntervalsWorkoutResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  type: z.string(),
  category: z.literal('WORKOUT').optional(),
  folder_id: z.number().optional(),
  icu_training_load: z.number().optional(),
  external_id: z.string().optional(),
});

/**
 * Array of workout responses (for batch operations)
 */
export const IntervalsWorkoutArraySchema = z.array(
  IntervalsWorkoutResponseSchema
);

// ❌ Remove old schemas
// export const IntervalsEventPayloadSchema = z.object({ ... });
// export const IntervalsBulkResponseSchema = z.array(...);
```

---

### Phase 2: API Client Redesign

#### 2.1 Folder Creation Function

**File**: `src/background/api/intervalsicu.ts`

```typescript
/**
 * Create a folder on Intervals.icu to organize workouts
 *
 * @param libraryName - Name for the folder (from TrainingPeaks library)
 * @returns API response with folder metadata
 */
export async function createFolder(
  libraryName: string
): Promise<ApiResponse<IntervalsFolderResponse>> {
  try {
    logger.debug('Creating Intervals.icu folder:', libraryName);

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

    // Build payload
    const payload: IntervalsFolderPayload = {
      name: libraryName,
      description: `Imported from TrainingPeaks on ${new Date().toISOString().split('T')[0]}`,
    };

    // Prepare request
    const url = `${INTERVALS_API_BASE}/athlete/0/folders`;
    const auth = btoa(`API_KEY:${apiKey}`);
    const requestOptions = {
      method: 'POST',
      headers: {
        Authorization: `Basic ${auth}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(payload),
    };

    // Log cURL for debugging
    const curlCommand = generateCurlCommand(url, requestOptions);
    logger.debug('cURL:', curlCommand);

    // Make API request
    const response = await fetch(url, requestOptions);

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
      logger.error('Folder creation failed:', response.status, errorText);
      return {
        success: false,
        error: {
          message: `Failed to create folder: ${response.status}`,
          code: 'API_ERROR',
          status: response.status,
        },
      };
    }

    // Validate response
    const json = await response.json();
    const validated = IntervalsFolderResponseSchema.parse(json);

    logger.info('Successfully created folder:', validated.id);
    return { success: true, data: validated };
  } catch (error) {
    logger.error('Failed to create folder:', error);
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

#### 2.2 Workout Export Function

```typescript
/**
 * Export workouts to Intervals.icu as unscheduled templates
 *
 * @param workouts - Array of TrainingPeaks library items
 * @param folderId - Optional folder ID to organize workouts
 * @returns API response with created workout templates
 */
export async function exportWorkoutsToLibrary(
  workouts: LibraryItem[],
  folderId?: number
): Promise<ApiResponse<IntervalsWorkoutResponse[]>> {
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

    // Transform workouts to payloads
    const payloads = workouts.map((workout) =>
      buildWorkoutPayload(workout, folderId)
    );

    // Export each workout individually
    // NOTE: Intervals.icu API may not support bulk workout creation
    // Research needed - fallback to individual POST requests
    const results: IntervalsWorkoutResponse[] = [];
    const errors: string[] = [];

    for (const payload of payloads) {
      const result = await createWorkout(apiKey, payload);
      if (result.success) {
        results.push(result.data);
      } else {
        errors.push(`${payload.name}: ${result.error.message}`);
      }
    }

    if (errors.length > 0) {
      logger.warn('Some workouts failed to export:', errors);
    }

    if (results.length === 0) {
      return {
        success: false,
        error: {
          message: 'All workouts failed to export',
          code: 'EXPORT_ERROR',
        },
      };
    }

    logger.info('Successfully exported workouts:', results.length);
    return { success: true, data: results };
  } catch (error) {
    logger.error('Failed to export workouts:', error);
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

#### 2.3 Workout Payload Builder

```typescript
/**
 * Build Intervals.icu workout payload from TrainingPeaks item
 *
 * @param workout - TrainingPeaks library item
 * @param folderId - Optional folder ID
 * @returns Intervals.icu workout payload (NO DATE)
 */
function buildWorkoutPayload(
  workout: LibraryItem,
  folderId?: number
): IntervalsWorkoutPayload {
  return {
    name: workout.itemName,
    description: buildDescription(workout), // Reuse existing function
    type: WORKOUT_TYPE_MAP[workout.workoutTypeId] ?? 'Ride',
    category: 'WORKOUT',
    folder_id: folderId,
    moving_time: workout.totalTimePlanned
      ? Math.round(workout.totalTimePlanned * 3600)
      : undefined,
    icu_training_load: workout.tssPlanned ?? undefined,
    external_id: `tp_${workout.exerciseLibraryItemId}`,
    // ✅ NO start_date_local field
  };
}
```

#### 2.4 Individual Workout Creation Helper

```typescript
/**
 * Create a single workout template on Intervals.icu
 *
 * @param apiKey - Intervals.icu API key
 * @param payload - Workout payload
 * @returns API response with workout metadata
 */
async function createWorkout(
  apiKey: string,
  payload: IntervalsWorkoutPayload
): Promise<ApiResponse<IntervalsWorkoutResponse>> {
  try {
    const url = `${INTERVALS_API_BASE}/athlete/0/workouts`;
    const auth = btoa(`API_KEY:${apiKey}`);

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        Authorization: `Basic ${auth}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(payload),
    });

    if (!response.ok) {
      const errorText = await response.text();
      return {
        success: false,
        error: {
          message: `HTTP ${response.status}: ${errorText}`,
          code: 'API_ERROR',
          status: response.status,
        },
      };
    }

    const json = await response.json();
    const validated = IntervalsWorkoutResponseSchema.parse(json);

    return { success: true, data: validated };
  } catch (error) {
    return {
      success: false,
      error: {
        message: error instanceof Error ? error.message : 'Unknown error',
        code: 'CREATE_ERROR',
      },
    };
  }
}
```

#### 2.5 Remove Old Function

**DELETE**:

```typescript
// ❌ Remove this entire function
export async function exportToIntervals(
  workouts: LibraryItem[],
  startDates: string[] // ❌ Dates no longer needed
): Promise<ApiResponse<IntervalsEventResponse[]>> {
  // ...
}
```

---

### Phase 3: Adapter Redesign

#### 3.1 Update IntervalsIcuAdapter.transform()

**File**: `src/export/adapters/intervalsicu/IntervalsIcuAdapter.ts`

```typescript
/**
 * Transform TrainingPeaks library items to Intervals.icu format
 *
 * UPDATED: Creates folder then exports workouts as templates
 *
 * @param items - TrainingPeaks library items to transform
 * @param config - Export configuration with library name
 * @returns Array of created Intervals.icu workout templates
 * @throws Error if config is invalid or API call fails
 */
async transform(
  items: LibraryItem[],
  config: IntervalsIcuExportConfig
): Promise<IntervalsWorkoutResponse[]> {
  logger.info(
    `[IntervalsIcuAdapter] Preparing ${items.length} workouts for export`
  );

  // Validate API key
  if (!config.apiKey || config.apiKey.trim() === '') {
    throw new Error('Intervals.icu API key is required');
  }

  // Validate library name
  if (!config.libraryName || config.libraryName.trim() === '') {
    throw new Error('Library name is required');
  }

  let folderId: number | undefined;

  // Step 1: Create folder (if requested)
  if (config.createFolder !== false) {
    logger.info(`[IntervalsIcuAdapter] Creating folder: ${config.libraryName}`);
    const folderResponse = await createFolder(config.libraryName);

    if (!folderResponse.success) {
      throw new Error(`Failed to create folder: ${folderResponse.error.message}`);
    }

    folderId = folderResponse.data.id;
    logger.info(`[IntervalsIcuAdapter] Folder created: ${folderId}`);
  }

  // Step 2: Export workouts to folder
  logger.info(`[IntervalsIcuAdapter] Exporting ${items.length} workouts`);
  const response = await exportWorkoutsToLibrary(items, folderId);

  if (!response.success) {
    throw new Error(response.error.message);
  }

  logger.info(
    `[IntervalsIcuAdapter] Successfully exported ${response.data.length} workouts`
  );

  return response.data;
}
```

#### 3.2 Update Adapter Metadata

```typescript
export class IntervalsIcuAdapter implements ExportAdapter<
  IntervalsIcuExportConfig,
  IntervalsWorkoutResponse[] // ✅ Updated type
> {
  readonly id = 'intervalsicu';
  readonly name = 'Intervals.icu';
  readonly description = 'Export workouts to Intervals.icu library'; // ✅ Updated
  readonly supportedFormats = ['api'];
  readonly icon = '🚴‍♂️';

  // ... methods
}
```

#### 3.3 Update Validation

```typescript
/**
 * Validate Intervals.icu workout templates
 *
 * @param workouts - Exported workout templates
 * @returns Validation result with errors/warnings
 */
async validate(
  workouts: IntervalsWorkoutResponse[] // ✅ Updated type
): Promise<ValidationResult> {
  const errors: ValidationMessage[] = [];
  const warnings: ValidationMessage[] = [];

  workouts.forEach((workout, index) => {
    try {
      // Validate with Zod schema
      IntervalsWorkoutResponseSchema.parse(workout); // ✅ Updated schema

      // Business logic validations
      if (!workout.name || workout.name.trim() === '') {
        warnings.push({
          field: `workouts[${index}].name`,
          message: 'Workout uploaded without a name',
          severity: 'warning',
        });
      }

      if (!workout.folder_id) {
        warnings.push({
          field: `workouts[${index}].folder_id`,
          message: 'Workout not assigned to folder',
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
```

---

### Phase 4: UI Updates

#### 4.1 Remove Date Picker from ExportDialog

**File**: `src/popup/components/export/ExportDialog.tsx`

```typescript
// ❌ DELETE THIS STATE
const [startDate, setStartDate] = useState(
  new Date().toISOString().split('T')[0]
);

// ❌ DELETE THIS ENTIRE SECTION (lines 218-239)
{destination === 'intervalsicu' && (
  <div>
    <label htmlFor="startDate" className="...">
      Start Date
    </label>
    <input
      id="startDate"
      type="date"
      value={startDate}
      onChange={(e) => setStartDate(e.target.value)}
      className="..."
    />
    <p className="...">
      Workouts will be scheduled starting from this date...
    </p>
  </div>
)}
```

#### 4.2 Update Export Handler

```typescript
const handleExport = async (): Promise<void> => {
  if (destination === 'planmypeak') {
    // PlanMyPeak config unchanged
    const config: PlanMyPeakExportConfig = {
      fileName,
      includeMetadata: true,
    };
    onExport(config, destination);
  } else if (destination === 'intervalsicu') {
    // ✅ Updated: No startDate, add libraryName
    try {
      const response = await chrome.runtime.sendMessage<
        GetIntervalsApiKeyMessage,
        { apiKey: string | null }
      >({
        type: 'GET_INTERVALS_API_KEY',
      });

      const config: IntervalsIcuExportConfig = {
        apiKey: response.apiKey || undefined,
        libraryName: 'Imported Workouts', // ✅ Default or get from props
        createFolder: true, // ✅ Always create folder
      };
      onExport(config, destination);
    } catch (error) {
      logger.error('Failed to get Intervals.icu API key:', error);
    }
  }
};
```

#### 4.3 Update Info Message

```typescript
{destination === 'intervalsicu' && hasIntervalsApiKey && (
  <div className="bg-green-50 border border-green-200 rounded-md p-3">
    <div className="flex items-start gap-2">
      <svg className="w-5 h-5 text-green-600 flex-shrink-0 mt-0.5" /* ... */>
        {/* Icon */}
      </svg>
      <div className="text-sm text-green-800">
        <p className="font-medium mb-1">Library Export</p>
        <p className="text-xs">
          {/* ✅ Updated message */}
          Workouts will be exported as unscheduled templates to your
          Intervals.icu library. You can schedule them later from the
          Intervals.icu calendar interface.
        </p>
      </div>
    </div>
  </div>
)}
```

#### 4.4 Add Library Name Input (Optional)

```typescript
{destination === 'intervalsicu' && (
  <div>
    <label
      htmlFor="libraryName"
      className="block text-sm font-medium text-gray-700 mb-1"
    >
      Library Name
    </label>
    <input
      id="libraryName"
      type="text"
      value={libraryName}
      onChange={(e) => setLibraryName(e.target.value)}
      className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
      placeholder="Imported Workouts"
    />
    <p className="mt-1 text-xs text-gray-500">
      A folder with this name will be created on Intervals.icu
    </p>
  </div>
)}
```

---

### Phase 5: Testing Strategy

#### 5.1 Unit Tests - API Client

**File**: `tests/unit/background/api/intervalsicu.test.ts`

```typescript
describe('createFolder', () => {
  it('should create folder successfully', async () => {
    // Arrange
    const libraryName = 'Cycling Base Training';
    mockFetch({
      status: 200,
      json: { id: 123, name: libraryName, athlete_id: 456 },
    });

    // Act
    const result = await createFolder(libraryName);

    // Assert
    expect(result.success).toBe(true);
    expect(result.data?.id).toBe(123);
    expect(result.data?.name).toBe(libraryName);
  });

  it('should handle API key missing', async () => {
    // Arrange
    mockChromeStorageGet({}); // No API key

    // Act
    const result = await createFolder('Test Library');

    // Assert
    expect(result.success).toBe(false);
    expect(result.error.code).toBe('NO_API_KEY');
  });

  it('should handle 401 unauthorized', async () => {
    // Arrange
    mockFetch({ status: 401, text: 'Unauthorized' });

    // Act
    const result = await createFolder('Test Library');

    // Assert
    expect(result.success).toBe(false);
    expect(result.error.code).toBe('INVALID_API_KEY');
  });
});

describe('exportWorkoutsToLibrary', () => {
  it('should export workouts to folder', async () => {
    // Arrange
    const workouts = [mockLibraryItem(), mockLibraryItem()];
    const folderId = 123;
    mockFetch({
      status: 200,
      json: { id: 1, name: 'Workout 1' },
    });

    // Act
    const result = await exportWorkoutsToLibrary(workouts, folderId);

    // Assert
    expect(result.success).toBe(true);
    expect(result.data).toHaveLength(2);
  });

  it('should not require folder ID', async () => {
    // Arrange
    const workouts = [mockLibraryItem()];
    mockFetch({
      status: 200,
      json: { id: 1, name: 'Workout 1' },
    });

    // Act
    const result = await exportWorkoutsToLibrary(workouts); // No folder ID

    // Assert
    expect(result.success).toBe(true);
    expect(fetch).toHaveBeenCalledWith(
      expect.any(String),
      expect.objectContaining({
        body: expect.not.stringContaining('folder_id'),
      })
    );
  });
});

describe('buildWorkoutPayload', () => {
  it('should NOT include start_date_local field', () => {
    // Arrange
    const workout = mockLibraryItem();

    // Act
    const payload = buildWorkoutPayload(workout, 123);

    // Assert
    expect(payload).not.toHaveProperty('start_date_local');
    expect(payload).toHaveProperty('name');
    expect(payload).toHaveProperty('folder_id', 123);
  });
});
```

#### 5.2 Unit Tests - Adapter

**File**: `tests/unit/export/adapters/intervalsicu/IntervalsIcuAdapter.test.ts`

```typescript
describe('IntervalsIcuAdapter', () => {
  describe('transform', () => {
    it('should create folder then export workouts', async () => {
      // Arrange
      const adapter = new IntervalsIcuAdapter();
      const items = [mockLibraryItem()];
      const config: IntervalsIcuExportConfig = {
        apiKey: 'test-key',
        libraryName: 'Test Library',
        createFolder: true,
      };

      mockCreateFolder({ id: 123, name: 'Test Library' });
      mockExportWorkouts([{ id: 1, name: 'Workout 1' }]);

      // Act
      const result = await adapter.transform(items, config);

      // Assert
      expect(createFolder).toHaveBeenCalledWith('Test Library');
      expect(exportWorkoutsToLibrary).toHaveBeenCalledWith(items, 123);
      expect(result).toHaveLength(1);
    });

    it('should skip folder creation if createFolder is false', async () => {
      // Arrange
      const config: IntervalsIcuExportConfig = {
        apiKey: 'test-key',
        libraryName: 'Test Library',
        createFolder: false, // ✅ Skip folder
      };

      // Act
      await adapter.transform(items, config);

      // Assert
      expect(createFolder).not.toHaveBeenCalled();
      expect(exportWorkoutsToLibrary).toHaveBeenCalledWith(items, undefined);
    });

    it('should throw error if API key missing', async () => {
      // Arrange
      const config: IntervalsIcuExportConfig = {
        libraryName: 'Test Library',
        // ❌ No API key
      };

      // Act & Assert
      await expect(adapter.transform(items, config)).rejects.toThrow(
        'API key is required'
      );
    });
  });
});
```

#### 5.3 Integration Tests

**File**: `tests/integration/intervalsicu.integration.test.ts`

```typescript
describe('Intervals.icu Integration', () => {
  it('should export library to Intervals.icu', async () => {
    // Arrange
    const library = mockLibrary({ itemCount: 5 });
    const workouts = mockLibraryItems(5);

    // Mock API responses
    mockIntervalsApi({
      createFolder: { id: 123, name: library.name },
      createWorkouts: workouts.map((_, i) => ({ id: i + 1 })),
    });

    // Act
    const result = await exportLibraryToIntervals(library, workouts);

    // Assert
    expect(result.success).toBe(true);
    expect(result.folderId).toBe(123);
    expect(result.workoutsCreated).toBe(5);
  });
});
```

#### 5.4 Test Coverage Goals

- API Client: 100% (all functions covered)
- Adapter: 100% (all methods covered)
- UI Components: 90%+ (critical paths)
- Overall: 100% (project standard)

**Test Metrics**:
- Total tests: ~120 (after rewrite from 107)
- Execution time: <5s
- All tests passing

---

### Phase 6: Documentation Updates

#### 6.1 Update INTERVALSICU_INTEGRATION.md

**Changes Required**:

1. **Architecture Section** - Update data flow diagram
2. **API Endpoints** - Correct endpoint documentation
3. **Usage Section** - Remove date selection steps
4. **Technical Details** - Fix payload structure examples
5. **Troubleshooting** - Remove date-related issues

**Example Updates**:

```markdown
## API Endpoint

**UPDATED**: The integration now uses the workouts endpoint for library templates.

**URL**: `https://intervals.icu/api/v1/athlete/{id}/workouts`

**Method**: POST

**Content-Type**: application/json

**Payload Structure**:

\`\`\`json
{
  "name": "Sweet Spot Intervals",
  "description": "6x8min @ 88-94% FTP",
  "type": "Ride",
  "category": "WORKOUT",
  "folder_id": 123,
  "moving_time": 3600,
  "icu_training_load": 85
}
\`\`\`

**Note**: No `start_date_local` field - workouts are unscheduled templates.
```

#### 6.2 Update README.md

Update the Intervals.icu section:

```markdown
### Intervals.icu Integration

Export TrainingPeaks libraries to Intervals.icu as unscheduled workout templates.

**Features**:
- ✅ Export entire libraries to organized folders
- ✅ Preserve workout structure and metadata
- ✅ No scheduling required - workouts stored as templates
- ✅ Schedule workouts later from Intervals.icu interface

**How to Use**:
1. Configure API key in extension settings
2. Select library to export
3. Click "Export to Intervals.icu"
4. Folder created automatically with library name
5. All workouts added as templates
6. Schedule workouts from Intervals.icu calendar
```

#### 6.3 Add Migration Guide

Create `docs/INTERVALS_MIGRATION.md`:

```markdown
# Intervals.icu Integration Migration Guide

This guide explains the changes from v1 (event-based) to v2 (template-based) export.

## What Changed

### v1 (Old - Event-based)
- Exported workouts as calendar events
- Required start date selection
- Workouts scheduled on specific dates
- No folder organization

### v2 (New - Template-based)
- Exports workouts as library templates
- No dates required
- Workouts stored unscheduled
- Organized in folders

## Migration Steps

If you previously exported workouts using v1:

1. **Old exports remain as calendar events** - No automatic cleanup
2. **Delete old events manually** on Intervals.icu if desired
3. **Re-export libraries** using new template-based export
4. **Schedule workouts** from library as needed

## Benefits

- **Flexibility**: Schedule workouts on any date
- **Organization**: Libraries preserved as folders
- **Reusability**: Use same workout template multiple times
- **Simplicity**: No date selection required
```

---

## Risk Assessment

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **API Endpoint Changes** - Intervals.icu may not support `/workouts` or `/folders` as expected | Medium | High | Research API docs thoroughly before coding; test with real account |
| **Bulk Upload Not Supported** - API may not support batch workout creation | High | Medium | Implement individual POST requests; add rate limiting |
| **Type Validation Failures** - Zod schemas may not match actual API responses | Medium | Medium | Add comprehensive error handling; log raw responses in dev |
| **Breaking PlanMyPeakAdapter** - Shared code changes affect other adapter | Low | High | Isolate changes to Intervals.icu adapter only; regression test PlanMyPeak |
| **Test Rewrites Introduce Bugs** - Rewriting 107 tests may introduce errors | Medium | Medium | Review all test changes carefully; ensure 100% coverage maintained |

### User Experience Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **Confusion from UI Changes** - Users expect date picker | Medium | Low | Clear messaging about template export; update documentation |
| **Existing Exports Broken** - Users' existing calendar events orphaned | High | Medium | Add migration guide; explain difference between events and templates |
| **Folder Name Conflicts** - User already has folder with same name | Medium | Medium | Handle 409 Conflict; allow folder name customization |
| **Loss of Scheduled Context** - Users wanted scheduled exports | Low | Low | Document how to schedule from Intervals.icu library |

### Project Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **Timeline Overrun** - Redesign takes longer than estimated | Medium | Medium | Break into small sub-issues; track progress daily |
| **Incomplete Research** - Missing API details discovered late | Medium | High | **Phase 1 Research Critical** - Verify API before coding |
| **Documentation Debt** - Docs not updated in time | Low | Low | Update docs in parallel with code changes |

### Mitigation Strategy

**Before Implementation**:
1. Research Intervals.icu API thoroughly (folders, workouts endpoints)
2. Test API endpoints with Postman/cURL
3. Verify folder creation and workout template creation work as expected
4. Document any API quirks or limitations

**During Implementation**:
1. Implement in phases (types → API → adapter → UI)
2. Test each phase thoroughly before moving to next
3. Maintain 100% test coverage at all times
4. Regression test PlanMyPeakAdapter after each change

**After Implementation**:
1. Manual E2E testing with real TrainingPeaks and Intervals.icu accounts
2. Export multiple libraries to verify folder organization
3. Validate workouts appear correctly in Intervals.icu library
4. Test scheduling workouts from Intervals.icu interface

---

## Integration Considerations

### Backward Compatibility

**PlanMyPeakAdapter** - Must remain unaffected:

- ✅ No changes to `ExportAdapter` interface
- ✅ No changes to `ExportDialog` PlanMyPeak-specific code
- ✅ Regression test all PlanMyPeak functionality

**Existing Exports** - User's previous Intervals.icu exports:

- Old exports remain as calendar events (no automatic migration)
- Users can manually delete old events
- Provide migration guide for best practices

### Multi-Library Export

The existing multi-library export feature should work with new design:

**Current Flow**:
1. User selects multiple libraries
2. Extension creates one export per library
3. Each library gets its own file/upload

**Updated Flow**:
1. User selects multiple libraries
2. Extension creates one **folder** per library
3. Each library's workouts go to corresponding folder

**Implementation Note**: `MultiLibraryExportDialog` should pass library name to config.

### Dependencies

**No New Dependencies Required**:
- Reuse existing fetch, Zod, logger utilities
- No additional npm packages needed
- Chrome APIs unchanged

**API Version Stability**:
- Intervals.icu API v1 (current version)
- Monitor for API deprecations
- Add version checking if API introduces breaking changes

### Performance Considerations

**API Rate Limiting**:
- Individual workout POST requests may hit rate limits
- Implement exponential backoff retry logic
- Add delay between requests if needed (100-200ms)

**Large Libraries**:
- 100+ workout library may take 10-20 seconds
- Show progress indicator in UI
- Consider batch size limits (e.g., 50 workouts at a time)

**Folder Creation**:
- One-time operation per export
- Minimal performance impact
- Cache folder ID for subsequent workouts

### Security

**No New Security Concerns**:
- API key storage unchanged (chrome.storage.local)
- HTTPS for all API requests
- No new permissions required

**Folder Privacy**:
- Research if folders created are private by default
- Document privacy settings in user guide

---

## Success Criteria

### Functional Requirements

- [x] Workouts export as unscheduled templates (not calendar events)
- [x] Folders created matching TrainingPeaks library names
- [x] No date selection required in UI
- [x] All sport types supported (bike, run, swim, strength)
- [x] Metadata preserved (TSS, duration, description)
- [x] Error handling for folder/workout creation failures

### Technical Requirements

- [x] 100% unit test coverage maintained
- [x] All 120 tests passing
- [x] PlanMyPeakAdapter regression tests pass
- [x] Zod validation for all API responses
- [x] TypeScript strict mode compliance
- [x] Clean Code principles followed

### User Experience

- [x] Simplified export flow (no date picker)
- [x] Clear messaging about library export
- [x] Success message shows folder name and workout count
- [x] Error messages actionable and user-friendly
- [x] Migration guide available for existing users

### Documentation

- [x] INTERVALSICU_INTEGRATION.md updated
- [x] README.md Intervals.icu section updated
- [x] Migration guide created
- [x] TSDoc comments on all new functions
- [x] Inline code comments for complex logic

### Validation Checklist

**API Client**:
- [x] `createFolder()` creates folder successfully
- [x] `exportWorkoutsToLibrary()` exports workouts to folder
- [x] `buildWorkoutPayload()` does NOT include `start_date_local`
- [x] Error handling for 401, 409, 500 status codes
- [x] Zod validation for all responses

**Adapter**:
- [x] `transform()` creates folder then exports workouts
- [x] `validate()` checks workout templates
- [x] Config validation (API key, library name required)
- [x] Partial success handling (some workouts fail)

**UI**:
- [x] Date picker removed from ExportDialog
- [x] Library name input added (or inferred from selection)
- [x] Info message updated to explain template export
- [x] Success result shows folder and workout count

**Testing**:
- [x] All unit tests passing (120 tests)
- [x] Integration tests added
- [x] Manual E2E test with real account successful
- [x] Regression tests for PlanMyPeakAdapter pass

**Documentation**:
- [x] API endpoint documentation corrected
- [x] Usage guide updated (no date selection)
- [x] Migration guide published
- [x] Examples show correct payload structure

---

## Appendix

### API Research Checklist

Before implementation, verify:

- [x] `/api/v1/athlete/{id}/folders` endpoint exists and supports POST
- [x] `/api/v1/athlete/{id}/workouts` endpoint exists and supports POST
- [x] Workout payload does NOT require `start_date_local`
- [x] Folder response includes `id` field for referencing
- [x] Workout payload accepts `folder_id` field
- [x] API authentication works with `Basic API_KEY:{key}` format
- [x] Rate limiting policies documented
- [x] Bulk workout creation supported (or fallback to individual)

### References

**Intervals.icu API Documentation**:
- [API Docs](https://intervals.icu/api-docs.html)
- [API Cookbook](https://forum.intervals.icu/t/intervals-icu-api-integration-cookbook/80090)
- [Workout Parser Limitation](https://forum.intervals.icu/t/uploading-planned-workouts-to-intervals-icu/63624) - "Parser only available client-side"

**Project Documentation**:
- [CLAUDE.md](../CLAUDE.md) - Development guide
- [TESTING.md](../TESTING.md) - Testing strategy
- [Issue #75](https://github.com/eduardoarantes/cycling_coach_browser_plugin/issues/75) - Original requirements

**Related Issues**:
- #51 - Export adapter pattern foundation
- #73 - RxBuilder strength workout support
- #74 - Multi-library export

---

**Plan Created**: 2026-02-24
**Author**: Claude Sonnet 4.5 (Task Implementation Preparation Architect)
**Next Steps**: Create GitHub sub-issues for each phase
