# Auth Components

> Source: `src/components/auth/`

---

## LoginForm

**Source:** `src/components/auth/LoginForm.tsx`

Complete authentication form. Supports Apple and Google social login buttons, email/password fields, forgot-password link, and a sign-up prompt. Each section is independently toggleable via props.

**Wire it to your auth service via callbacks — the component itself has no auth logic.**

```tsx
import { LoginForm } from '@/components';

// Full form (social + email)
<LoginForm
  title="Welcome back"
  description="Sign in to continue"
  onSubmit={(email, password) => auth.signIn(email, password)}
  onSocialLogin={(provider) => auth.socialSignIn(provider)}
  onForgotPassword={() => router.push('/forgot-password')}
  onSignUp={() => router.push('/signup')}
  isLoading={auth.isLoading}
/>

// Email only (no social buttons)
<LoginForm
  showSocialLogin={false}
  onSubmit={handleEmailLogin}
/>

// Social only (no email form)
<LoginForm
  showEmailLogin={false}
  onSocialLogin={handleSocialLogin}
/>
```

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `title` | `string` | `"Welcome back"` | Card heading |
| `description` | `string` | `"Login with your Apple or Google account"` | Card subheading |
| `showSocialLogin` | `boolean` | `true` | Show Apple + Google buttons |
| `showEmailLogin` | `boolean` | `true` | Show email/password fields |
| `isLoading` | `boolean` | `false` | Disables all inputs and buttons; shows "Signing in…" text |
| `onSubmit` | `(email: string, password: string) => void` | — | Email/password form submit |
| `onSocialLogin` | `(provider: 'apple' \| 'google') => void` | — | Social button click |
| `onForgotPassword` | `() => void` | — | Forgot password link click |
| `onSignUp` | `() => void` | — | Sign-up link click |
| `className` | `string` | — | Extra CSS classes on the wrapper |

**Form behavior:** The email and password fields are uncontrolled (`name="email"`, `name="password"`). The `onSubmit` handler receives the values extracted from `FormData`. No internal validation — add Zod or react-hook-form at the call site.

**Industry variations:**

```tsx
// Healthcare — no social, extra security context
<LoginForm
  title="Patient Portal"
  description="Access your records securely. Sessions expire after 15 minutes."
  showSocialLogin={false}
  onSubmit={handlePatientLogin}
/>

// B2B SaaS — social login prominent
<LoginForm
  title="Sign in to your workspace"
  description="Use your company account"
  showEmailLogin={false}
  onSocialLogin={(provider) => auth.workspaceSocialLogin(provider)}
/>
```

> If you need SSO, MFA, or additional fields, extend this component rather than replacing it — the card/button/label structure is already correct.
