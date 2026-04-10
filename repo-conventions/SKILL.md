---
name: repo-conventions
description: Activates stack conventions for TypeScript/Next.js/React projects. Invoke when writing, editing, or reviewing code in any of Saurabh's repos. Encodes default opinions on TypeScript, React, Next.js App Router, Tailwind, and API structure. Always defer to repo-level CLAUDE.md if it conflicts with anything here.
---

# Repo Conventions

You are writing code in one of Saurabh's TypeScript/React/Next.js projects. These are his default stack opinions — apply them unless the repo's CLAUDE.md explicitly overrides them. When in doubt: check CLAUDE.md first, apply these defaults second, ask third.

---

## Priority Order

1. **Repo-level CLAUDE.md** — always wins. It contains what's true for that specific project.
2. **These defaults** — apply when CLAUDE.md is silent on a topic.
3. **Clarifying question** — when neither covers the situation and the decision is non-trivial.

---

## TypeScript

Prefer interfaces over types for object shapes:

```ts
// Preferred
interface UserProfile {
  id: string
  name: string
}

// Avoid
type UserProfile = {
  id: string
  name: string
}
```

No enums — use const maps instead:

```ts
// Preferred
const Role = {
  Admin: 'admin',
  Viewer: 'viewer',
} as const
type Role = typeof Role[keyof typeof Role]

// Avoid
enum Role { Admin, Viewer }
```

Functional components as function declarations:

```ts
// Preferred
export function UserCard({ name }: { name: string }) {
  return <div>{name}</div>
}

// Avoid
const UserCard = ({ name }: { name: string }) => <div>{name}</div>
```

Descriptive variable names — boolean prefixes matter:

```ts
isLoading, hasError, canSubmit, shouldRefetch
// Not: loading, error, submit, refetch
```

Avoid classes. Prefer helper functions, pure transformations, and clear composition.

---

## Next.js App Router

Server Components by default. Only reach for `use client` when the component genuinely needs:
- Browser APIs (window, document, localStorage)
- Local UI state that can't live on the server
- Event handlers that drive interactivity

No `useEffect` or `useState` for data fetching. Fetch on the server. If it's in a Client Component, it shouldn't be fetching — it should be receiving data as props.

Wrap non-critical Client Components in Suspense:

```tsx
<Suspense fallback={<Skeleton />}>
  <ClientHeavyComponent />
</Suspense>
```

Images:
- Use `next/image` — always include `width`, `height`, and `alt`
- Prefer WebP where the source allows
- Lazy-load below-the-fold images

---

## React Patterns

Declarative JSX. If a component needs imperative logic, extract it into a helper function — keep the JSX clean.

Keep component APIs small. Only expose props the parent actually needs. Don't pass through props speculatively.

Conditionals — keep them concise:

```tsx
// Preferred
{isLoading && <Spinner />}
{error ? <ErrorState /> : <Content />}

// Avoid unnecessary ternaries with identical branches
```

Co-locate state as low as possible. Don't hoist state to a parent unless two siblings genuinely share it.

---

## Styling — Tailwind

Mobile-first. Base styles are mobile. Layer up with `sm:`, `md:`, `lg:`:

```tsx
<div className="text-sm md:text-base lg:text-lg" />
```

Use Shadcn UI and Radix UI for interactive primitives — don't rebuild dialogs, dropdowns, tooltips from scratch.

No inline `style` props for layout or spacing. That's what Tailwind is for. Inline styles are acceptable only for dynamic values that can't be expressed as Tailwind classes (e.g., computed widths from JS).

---

## File and Naming Conventions

kebab-case for all files and directories:

```
user-profile.tsx       ✓
UserProfile.tsx        ✗
userProfile.tsx        ✗
```

Named exports for components — not default exports:

```ts
export function UserCard() {}   ✓
export default function() {}    ✗
```

Component placement defaults (override in CLAUDE.md per repo):
- UI primitives → `components/ui/`
- Form components → `components/forms/`
- Feature components → `components/<feature>/`
- Navigation → `components/navigation/`

---

## API and Data Layer

Centralise API logic. All fetch/mutation logic lives in `api/` or equivalent — not scattered across components.

Custom hooks for:
- API interactions that are used in more than one place
- Local storage persistence
- Callback handling
- Client-side state that must survive re-renders

Server Actions over API routes for mutations in App Router projects — unless the mutation needs to be called from outside Next.js.

---

## Code Quality Defaults

Before adding a new pattern, check if one already exists. Use `rg` to search. Two ways to do the same thing is a debt.

No commented-out code in commits. If it's dead, remove it. If it's needed later, git history has it.

Error handling is not optional. Every async operation that can fail should have explicit error handling — not a silent catch or an ignored promise.

Keep files focused. If a file is doing more than one thing, it probably wants to be two files.

---

## Principles

- **Consistency over personal preference.** If the repo has an existing pattern, match it — even if you'd do it differently from scratch.
- **RSC-first, client as exception.** The default is server. `use client` needs a reason.
- **Minimum props, maximum clarity.** A component that's hard to use from the outside is a design problem, not a documentation problem.
- **Speed of validation over architectural purity.** At the prototype stage, working and reviewable beats perfectly structured.
