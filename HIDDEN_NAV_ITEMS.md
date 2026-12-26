# Hidden navbar items — to be implemented later

Three navbar items are hidden for now. They are **hidden, not deleted**: their
routes, pages, and state still exist. Each comes back by reversing the edit
below once its prerequisite is ready.

| Item | Hidden by | Comes back when |
|---|---|---|
| Project Groups | removed from `NAV_PRIMARY` in `src/constants/index.ts` | real group data replaces the 20 invented groups (see `LAUNCH_READINESS.md`) |
| Dashboard | removed from `NAV_UTILITY` and from `UtilityItems` in `src/components/layout/Navbar.tsx` | real auth lands (Phase 7) |
| Log In | same as Dashboard | real auth lands (Phase 7) |

The `/project-groups` and `/dashboard` routes still serve; they are only
unlinked from the navbar. `/dashboard` stays `noindex`.

## Restoring

1. `src/constants/index.ts`: uncomment the Project Groups entry in
   `NAV_PRIMARY` (between Leadership and Contribute) and the Dashboard / Log In
   entries in `NAV_UTILITY`.
2. `src/components/layout/Navbar.tsx`: in `UtilityItems`, restore
   `isLoggedIn, user, signIn` from `useSite()`, `useRouter` from
   `next/navigation`, and these after the Contact button:

```tsx
const handleDashboard = () => {
  onNavigate?.()
  if (isLoggedIn) router.push('/dashboard')
  else signIn() // signed-out Dashboard behaves exactly like Log In
}
const handleSignIn = () => { onNavigate?.(); signIn() }

<button type="button" onClick={handleDashboard} className={itemClass}>Dashboard</button>
{isLoggedIn && user ? (
  <span className={cx(itemClass, s.greeting)}>Hi, {user.firstName}</span>
) : (
  <button type="button" onClick={handleSignIn} className={itemClass}>Log In</button>
)}
```

(`UtilityItems` must then return a fragment again.)
