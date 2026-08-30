# TECHNICAL SPECIFICATION & AUDIT REPORT

**Project Title:** Modular Enterprise User Authentication System (Optimization & Audit Sprint)  
**Author:** Sarita Mangar  
**Stack:** Vue 3 (Composition API, `<script setup>`), Pinia, Vue Router 4, TypeScript, Tailwind CSS  
**Submission Artifact:** Week 3 Internship Task Submission

---

### 1. Executive Summary & Optimization Scope

This engineering document presents the technical audit, security hardening, and performance optimizations executed on the client-side authentication module built with Vue 3 and TypeScript. Building upon the Week 2 baseline architecture, this sprint focused on fixing reactive state bugs, eliminating UI security risks, enforcing proper route-level lifecycle validation, improving web accessibility (WCAG compliance), and implementing defensive error handling around client storage operations.

- **Security Hardening:** Secured sensitive user session data by replacing raw JWT Bearer token rendering in the template with a cached `maskedToken` computed property.
- **Reactivity Protection:** Eliminated potential loss of state reactivity during store destructuring by converting direct store access to Pinia's `storeToRefs`.
- **Lifecycle Route Guards:** Enforced `onMounted()` token checks on protected components (`DashboardView.vue`) to immediately kick unauthenticated users to `/login`.
- **Defensive Store State:** Enhanced the Pinia store (`useAuthStore.ts`) with `safeJsonParse` logic and explicit `try/catch` handlers for quota-restricted web storage environments.
- **Accessibility (WCAG Compliance):** Upgraded form controls across `LoginView.vue` and `RegisterView.vue` with linked `<label>` elements, proper `id`, `name`, and password manager `autocomplete` attributes.
- **Form UX & Error State Management:** Bound `:disabled="isLoading"` states to inputs during pending API requests and exposed explicit `clearError()` hooks across navigation mounts.

---

### 2. System Architecture & Visual Flow Diagram

```mermaid
graph TD
    A[User Navigates to Application] --> B{Vue Router Guard Check}
    B -->|meta: requiresAuth| C{Is Authenticated? Check Pinia}
    B -->|meta: requiresGuest| D{Is Authenticated? Check Pinia}

    C -->|Yes| E[Mount DashboardView]
    C -->|No| F[Redirect to /login]

    D -->|Yes| G[Redirect to /dashboard]
    D -->|No| H[Mount Auth View]

```
---

### 3. Code Implementation Examples & Technical Decisions

## A. State Management & Defensive Storage (useAuthStore.ts)

Pinia is utilized with the Setup Store syntax (defineStore). Data initialization is wrapped inside a defensive safeJsonParse helper to prevent runtime crashes from corrupted localStorage entries:

```
// Defensive LocalStorage JSON parsing helper
const safeJsonParse = <T>(key: string, fallback: T): T => {
try {
const item = localStorage.getItem(key);
return item ? (JSON.parse(item) as T) : fallback;
} catch (error) {
console.error(`Error reading ${key} from localStorage:`, error);
return fallback;
}
};
```

## B. Component Reactivity Protection & Token Masking (DashboardView.vue)

Direct destructuring of Pinia stores causes properties to lose reactivity. This is resolved by applying storeToRefs. Sensitive tokens are masked using Vue computed() properties before rendering:

```
// Preserving reactivity and masking sensitive credentials
import { storeToRefs } from 'pinia';
import { computed } from 'vue';
import { useAuthStore } from '../stores/useAuthStore';

const authStore = useAuthStore();
const { user, token } = storeToRefs(authStore);

// Masked token computed property for UI display
const maskedToken = computed(() => {
if (!token.value) return 'No token present';
return `${token.value.slice(0, 6)}...${token.value.slice(-4)}`;
});
```

## C. Lifecycle Route Guard Enforcement (DashboardView.vue)

Component-level lifecycle hooks ensure unauthenticated users cannot mount or view protected state templates if store state changes dynamically:

```
// Component mount authentication verification
import { onMounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();

onMounted(() => {
authStore.clearError();
if (!authStore.isAuthenticated) {
router.push('/login');
}
});
```

## D. Accessibility & Form Hardening (LoginView.vue & RegisterView.vue)

Form controls comply with WCAG accessibility standards by linking labels directly to inputs and providing browser autocomplete hints:

```
<!-- Accessible Form Input with Disabled Binding -->

<label for="login-email" class="block text-sm font-medium">Email Address</label>
<input
  id="login-email"
  name="email"
  type="email"
  autocomplete="username"
  :disabled="isLoading"
  v-model="form.email"
  class="w-full px-3 py-2 border rounded-md"
/>
```
---

### 4. Identified Bugs & Bug Tracking Matrix

| Bug ID     | Component / File    | Original Issue                                                                       | Root Cause                                                                          | Solution Implemented                                                                             |
| :--------- | :------------------ | :----------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| **BUG-01** | `DashboardView.vue` | Raw JWT Bearer Token exposed directly in UI template                                 | Displaying unmasked state in template created security risk                         | Replaced raw string output with cached `maskedToken` computed property                           |
| **BUG-02** | `DashboardView.vue` | Direct reactive store destructuring potential loss of reactivity                     | Accessing nested properties (`authStore.user?.name`) directly in template           | Applied `storeToRefs(authStore)` for reactive destructuring                                      |
| **BUG-03** | `DashboardView.vue` | Unauthenticated users can mount dashboard view                                       | Missing lifecycle hook route validation check                                       | Added `onMounted()` auth token verification with immediate redirect to `/login`                  |
| **BUG-04** | `DashboardView.vue` | Inline template evaluated fallbacks recalculated on every render                     | Property checks evaluated inline inside HTML template                               | Extracted user fallbacks into cached Vue `computed()` properties                                 |
| **BUG-05** | `LoginView.vue`     | Persistent error messages displayed when revisiting login route                      | Store error state not reset upon mounting                                           | Added `onMounted()` hook to trigger `authStore.clearError()`                                     |
| **BUG-06** | `LoginView.vue`     | Inputs allowed mid-flight edits while authentication request was pending             | Input fields missing `:disabled="isLoading"` binding                                | Bound `:disabled` state to form inputs during `isLoading` phase                                  |
| **BUG-07** | `LoginView.vue`     | Input elements lacked accessibility attributes                                       | Unlinked `<label>` and missing browser autocomplete tags                            | Added explicit `id`, `name`, and `autocomplete` attributes                                       |
| **BUG-08** | `RegisterView.vue`  | Unfiltered payload object sent to registration API endpoint                          | Spread operator `{ ...form }` passed redundant `confirmPassword` field              | Explicitly mapped payload keys to exclude `confirmPassword`                                      |
| **BUG-09** | `RegisterView.vue`  | Inputs editable during asynchronous API submission                                   | Form fields lacked `:disabled="isLoading"` binding                                  | Bound `:disabled` state to all form inputs during processing                                     |
| **BUG-10** | `RegisterView.vue`  | Missing accessibility identifiers and password manager hints                         | Inputs lacked `id`, `name`, and valid `autocomplete` tags                           | Added semantic `id`, `name`, and proper `autocomplete` attributes                                |
| **BUG-11** | `useAuthStore.ts`   | Potential unhandled runtime crash on store initialization                            | Direct `JSON.parse` call on unvalidated `localStorage` string                       | Added `safeJsonParse` helper function with automatic fallback cleanup                            |
| **BUG-12** | `useAuthStore.ts`   | Stale authentication errors persisting across view switches                          | Store lacked an explicit `clearError` action exported for component lifecycle hooks | Exposed `clearError()` helper and invoked it upon initiating new auth calls or navigation mounts |
| **BUG-13** | `useAuthStore.ts`   | Uncaught storage errors when writing/removing items in quota-restricted environments | Direct calls to `localStorage` operations without `try/catch` wrapping              | Wrapped all web storage interactions in defensive exception handlers                             |

---

### 5. Performance Analysis & Screenshots

- **5.1 Lighthouse Performance Audit:** Lighthouse Before ![alt text](lighthouse-before.png)
  \*\* Lighthouse After ![alt text](lighthouse-after.png)
- **5.2 Chrome DevTools Performance Trace:** Performancea Before ![alt text](Performance-before.png)
  \*\* Performance After ![alt text](performance-after.png)

---

---
### 6. Project Setup
```
## Install Dependencies:

Bash
npm install

## Run Development Server:

Bash
npm run dev

## Build for Production:

Bash
npm run build
```
---

### 7. Submission Checklist & Package Artifacts

| Deliverable Requirement     | File Location / Artifact                                 | Status                |
| :-------------------------- | :------------------------------------------------------- | :-------------------- |
| **Login View Refactor**     | `src/modules/auth/views/LoginView.vue`                   | Debugged & Accessible |
| **Register View Refactor**  | `src/modules/auth/views/RegisterView.vue`                | Debugged & Accessible |
| **Dashboard View Refactor** | `src/modules/auth/views/DashboardView.vue`               | Hardened & Reactive   |
| **Pinia Auth Store**        | `src/modules/auth/stores/useAuthStore.ts`                | Error Handled & Safe  |
| **Optimization Report**     | `Sarita_Mangar_Vue_Optimization_Report.docx`             | Completed             |
| **GitHub Repository**       | `https://github.com/saritamangar04-sudo/vue-auth-module2` | Pushed (`main`)       |

---
