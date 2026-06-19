# Accounts & Auth Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build user registration, login, email verification, session management, and saved servers — covering both player accounts and the foundation for owner accounts.

**Architecture:** Better Auth handles sessions and email/password auth. Email verification uses Resend. Role field (`PLAYER`/`OWNER`/`ADMIN`) lives on the User model and gates owner tools in later plans. Saved servers are a simple join table queried server-side. All auth routes are already wired in Plan 01; this plan builds the UI pages and server actions.

**Tech Stack:** Better Auth 1.x, Resend, Next.js 15 App Router (server actions), Tailwind CSS, shadcn/ui

**Prerequisite:** Plan 01 (Foundation) complete.

---

## File Structure

```
apps/web/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── signup/
│   │   │   └── page.tsx
│   │   ├── verify-email/
│   │   │   └── page.tsx          # token verification landing
│   │   └── layout.tsx            # centered card layout
│   ├── account/
│   │   ├── page.tsx              # account profile
│   │   └── saved/
│   │       └── page.tsx          # saved servers list
│   └── api/
│       └── auth/
│           └── [...all]/
│               └── route.ts      # already exists from Plan 01
├── lib/
│   ├── auth.ts                   # already exists — add Resend emailVerification
│   ├── auth-client.ts            # already exists
│   ├── email.ts                  # Resend wrapper
│   └── session.ts                # getSession() server helper
└── components/
    └── auth-guard.tsx            # redirect to /login if no session
```

---

### Task 1: Email Helper

**Files:**
- Create: `apps/web/lib/email.ts`

- [ ] **Step 1: Install Resend**

```bash
cd apps/web && npm install resend
```

- [ ] **Step 2: Create apps/web/lib/email.ts**

```typescript
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY!);
const FROM = process.env.RESEND_FROM_EMAIL ?? "noreply@example.com";

export async function sendVerificationEmail(to: string, url: string): Promise<void> {
  await resend.emails.send({
    from: FROM,
    to,
    subject: "Verify your Haven Server List account",
    html: `
      <p>Click the link below to verify your email address:</p>
      <p><a href="${url}">${url}</a></p>
      <p>This link expires in 24 hours.</p>
    `,
  });
}
```

- [ ] **Step 3: Commit**

```bash
git add apps/web/lib/email.ts apps/web/package.json
git commit -m "feat(web): add Resend email helper"
```

---

### Task 2: Wire Email Verification Into Better Auth

**Files:**
- Modify: `apps/web/lib/auth.ts`

- [ ] **Step 1: Update apps/web/lib/auth.ts to add emailVerification**

Replace the file content:

```typescript
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { db } from "@haven/db";
import { sendVerificationEmail } from "./email";

export const auth = betterAuth({
  database: prismaAdapter(db, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
    requireEmailVerification: true,
  },
  emailVerification: {
    sendVerificationEmail: async ({ user, url }) => {
      await sendVerificationEmail(user.email, url);
    },
    sendOnSignUp: true,
    expiresIn: 60 * 60 * 24, // 24 hours
  },
  session: {
    expiresIn: 60 * 60 * 24 * 30,
    updateAge: 60 * 60 * 24,
  },
  user: {
    additionalFields: {
      role: {
        type: "string",
        defaultValue: "PLAYER",
      },
      suspended: {
        type: "boolean",
        defaultValue: false,
      },
      trustScore: {
        type: "number",
        defaultValue: 0,
      },
    },
  },
});

export type Session = typeof auth.$Infer.Session;
```

- [ ] **Step 2: Typecheck**

```bash
cd apps/web && npm run typecheck
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add apps/web/lib/auth.ts
git commit -m "feat(web): wire Resend email verification into Better Auth"
```

---

### Task 3: Session Helper

**Files:**
- Create: `apps/web/lib/session.ts`
- Create: `apps/web/lib/session.test.ts`

- [ ] **Step 1: Write the failing test**

Create `apps/web/lib/session.test.ts`:

```typescript
import { describe, it, expect, vi } from "vitest";
import { getSession, requireSession } from "./session";

vi.mock("./auth", () => ({
  auth: {
    api: {
      getSession: vi.fn(),
    },
  },
}));

vi.mock("next/headers", () => ({
  headers: vi.fn(() => new Map()),
}));

import { auth } from "./auth";

describe("getSession", () => {
  it("returns null if no session", async () => {
    vi.mocked(auth.api.getSession).mockResolvedValueOnce(null);
    const result = await getSession();
    expect(result).toBeNull();
  });

  it("returns session when authenticated", async () => {
    const fakeSession = { user: { id: "u1", email: "a@b.com" }, session: {} };
    vi.mocked(auth.api.getSession).mockResolvedValueOnce(fakeSession as any);
    const result = await getSession();
    expect(result?.user.id).toBe("u1");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/session.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/session.ts**

```typescript
import { headers } from "next/headers";
import { auth, type Session } from "./auth";
import { redirect } from "next/navigation";

export async function getSession(): Promise<Session | null> {
  return auth.api.getSession({ headers: await headers() });
}

export async function requireSession(): Promise<Session> {
  const session = await getSession();
  if (!session) redirect("/login");
  return session;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
cd apps/web && npx vitest run lib/session.test.ts
```

Expected: 2 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/session.ts apps/web/lib/session.test.ts
git commit -m "feat(web): add getSession/requireSession server helpers"
```

---

### Task 4: Auth Layout + Login Page

**Files:**
- Create: `apps/web/app/(auth)/layout.tsx`
- Create: `apps/web/app/(auth)/login/page.tsx`

- [ ] **Step 1: Create apps/web/app/(auth)/layout.tsx**

```tsx
export default function AuthLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen flex items-center justify-center bg-muted/30 p-4">
      <div className="w-full max-w-sm">{children}</div>
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/(auth)/login/page.tsx**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import Link from "next/link";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";
import { signIn } from "@/lib/auth-client";

export default function LoginPage() {
  const router = useRouter();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);
    const { error } = await signIn.email({ email, password });
    setLoading(false);
    if (error) {
      setError(error.message ?? "Login failed");
    } else {
      router.push("/servers");
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>Sign in</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          {error && (
            <p className="text-sm text-destructive">{error}</p>
          )}
          <div>
            <label className="text-sm font-medium">Email</label>
            <Input
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              className="mt-1"
            />
          </div>
          <div>
            <label className="text-sm font-medium">Password</label>
            <Input
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
              className="mt-1"
            />
          </div>
          <Button type="submit" className="w-full" disabled={loading}>
            {loading ? "Signing in..." : "Sign in"}
          </Button>
        </form>
      </CardContent>
      <CardFooter className="text-sm text-muted-foreground">
        No account?{" "}
        <Link href="/signup" className="underline ml-1">Sign up</Link>
      </CardFooter>
    </Card>
  );
}
```

- [ ] **Step 3: Commit**

```bash
git add apps/web/app/(auth)/
git commit -m "feat(web): add auth layout and login page"
```

---

### Task 5: Signup Page

**Files:**
- Create: `apps/web/app/(auth)/signup/page.tsx`

- [ ] **Step 1: Create apps/web/app/(auth)/signup/page.tsx**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import Link from "next/link";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";
import { signUp } from "@/lib/auth-client";

export default function SignupPage() {
  const router = useRouter();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [done, setDone] = useState(false);
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);
    const { error } = await signUp.email({ email, password, name });
    setLoading(false);
    if (error) {
      setError(error.message ?? "Signup failed");
    } else {
      setDone(true);
    }
  }

  if (done) {
    return (
      <Card>
        <CardHeader>
          <CardTitle>Check your email</CardTitle>
        </CardHeader>
        <CardContent>
          <p className="text-sm text-muted-foreground">
            We sent a verification link to <strong>{email}</strong>. Click it to activate your account.
          </p>
        </CardContent>
      </Card>
    );
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>Create account</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          {error && <p className="text-sm text-destructive">{error}</p>}
          <div>
            <label className="text-sm font-medium">Display name</label>
            <Input value={name} onChange={(e) => setName(e.target.value)} required className="mt-1" />
          </div>
          <div>
            <label className="text-sm font-medium">Email</label>
            <Input type="email" value={email} onChange={(e) => setEmail(e.target.value)} required className="mt-1" />
          </div>
          <div>
            <label className="text-sm font-medium">Password</label>
            <Input type="password" value={password} onChange={(e) => setPassword(e.target.value)} required minLength={8} className="mt-1" />
          </div>
          <Button type="submit" className="w-full" disabled={loading}>
            {loading ? "Creating account..." : "Create account"}
          </Button>
        </form>
      </CardContent>
      <CardFooter className="text-sm text-muted-foreground">
        Already have an account?{" "}
        <Link href="/login" className="underline ml-1">Sign in</Link>
      </CardFooter>
    </Card>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/(auth)/signup/
git commit -m "feat(web): add signup page with email verification confirmation"
```

---

### Task 6: Email Verification Landing

**Files:**
- Create: `apps/web/app/(auth)/verify-email/page.tsx`

- [ ] **Step 1: Create apps/web/app/(auth)/verify-email/page.tsx**

```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import Link from "next/link";

interface Props {
  searchParams: Promise<{ error?: string }>;
}

export default async function VerifyEmailPage({ searchParams }: Props) {
  const { error } = await searchParams;

  if (error) {
    return (
      <Card>
        <CardHeader><CardTitle>Verification failed</CardTitle></CardHeader>
        <CardContent className="space-y-4">
          <p className="text-sm text-muted-foreground">
            The verification link is invalid or has expired.
          </p>
          <Button asChild className="w-full">
            <Link href="/signup">Try again</Link>
          </Button>
        </CardContent>
      </Card>
    );
  }

  return (
    <Card>
      <CardHeader><CardTitle>Email verified</CardTitle></CardHeader>
      <CardContent className="space-y-4">
        <p className="text-sm text-muted-foreground">
          Your account is now active.
        </p>
        <Button asChild className="w-full">
          <Link href="/login">Sign in</Link>
        </Button>
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/(auth)/verify-email/
git commit -m "feat(web): add email verification landing page"
```

---

### Task 7: Account Profile Page

**Files:**
- Create: `apps/web/app/account/page.tsx`

- [ ] **Step 1: Create apps/web/app/account/page.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import Link from "next/link";

export default async function AccountPage() {
  const session = await requireSession();
  const { user } = session;

  return (
    <div className="max-w-xl mx-auto p-6 space-y-6">
      <Card>
        <CardHeader>
          <CardTitle>Your account</CardTitle>
        </CardHeader>
        <CardContent className="space-y-3 text-sm">
          <div>
            <span className="text-muted-foreground">Display name</span>
            <p className="font-medium">{user.name ?? "—"}</p>
          </div>
          <div>
            <span className="text-muted-foreground">Email</span>
            <p className="font-medium">{user.email}</p>
          </div>
          <div>
            <span className="text-muted-foreground">Role</span>
            <p className="font-medium capitalize">{(user as any).role?.toLowerCase() ?? "player"}</p>
          </div>
        </CardContent>
      </Card>

      <div className="flex gap-2">
        <Button variant="outline" asChild>
          <Link href="/account/saved">Saved servers</Link>
        </Button>
        <form action="/api/auth/signout" method="POST">
          <Button variant="ghost" type="submit">Sign out</Button>
        </form>
      </div>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/account/page.tsx
git commit -m "feat(web): add account profile page"
```

---

### Task 8: Saved Servers

**Files:**
- Create: `apps/web/app/account/saved/page.tsx`
- Create: `apps/web/app/api/servers/[id]/save/route.ts`

- [ ] **Step 1: Create apps/web/app/api/servers/[id]/save/route.ts**

```typescript
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";

export async function POST(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id: serverId } = await params;

  const existing = await db.savedServer.findUnique({
    where: { userId_serverId: { userId: session.user.id, serverId } },
  });

  if (existing) {
    await db.savedServer.delete({
      where: { userId_serverId: { userId: session.user.id, serverId } },
    });
    return NextResponse.json({ saved: false });
  }

  await db.savedServer.create({
    data: { userId: session.user.id, serverId },
  });
  return NextResponse.json({ saved: true });
}
```

- [ ] **Step 2: Create apps/web/app/account/saved/page.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { db } from "@haven/db";
import Link from "next/link";
import { Badge } from "@/components/ui/badge";

export default async function SavedServersPage() {
  const session = await requireSession();

  const saved = await db.savedServer.findMany({
    where: { userId: session.user.id },
    include: {
      server: {
        select: {
          id: true, name: true, slug: true, tagline: true, status: true,
          onlinePlayers: true, maxPlayers: true, edition: true,
        },
      },
    },
    orderBy: { savedAt: "desc" },
  });

  return (
    <div className="max-w-2xl mx-auto p-6">
      <h1 className="text-xl font-bold mb-4">Saved servers</h1>

      {saved.length === 0 ? (
        <p className="text-muted-foreground text-sm">
          No saved servers yet.{" "}
          <Link href="/servers" className="underline">Browse the directory</Link>.
        </p>
      ) : (
        <div className="border rounded-lg divide-y">
          {saved.map(({ server }) => (
            <div key={server.id} className="flex items-center gap-3 px-4 py-3">
              <div className="flex-1 min-w-0">
                <Link href={`/servers/${server.slug}`} className="font-medium hover:underline">
                  {server.name}
                </Link>
                {server.tagline && (
                  <p className="text-sm text-muted-foreground truncate">{server.tagline}</p>
                )}
              </div>
              <Badge variant={server.status === "ONLINE" ? "default" : "secondary"}>
                {server.status === "ONLINE"
                  ? `${server.onlinePlayers}/${server.maxPlayers}`
                  : server.status.toLowerCase()}
              </Badge>
              <Badge variant="outline">{server.edition}</Badge>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 3: Typecheck**

```bash
cd apps/web && npm run typecheck
```

Expected: no errors.

- [ ] **Step 4: Commit**

```bash
git add apps/web/app/account/ apps/web/app/api/servers/
git commit -m "feat(web): add saved servers list and toggle API route"
```

---

### Task 9: Auth Guard Component

**Files:**
- Create: `apps/web/components/auth-guard.tsx`

- [ ] **Step 1: Create apps/web/components/auth-guard.tsx**

```tsx
import { getSession } from "@/lib/session";
import { redirect } from "next/navigation";

interface Props {
  children: React.ReactNode;
  redirectTo?: string;
}

export async function AuthGuard({ children, redirectTo = "/login" }: Props) {
  const session = await getSession();
  if (!session) redirect(redirectTo);
  return <>{children}</>;
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/components/auth-guard.tsx
git commit -m "feat(web): add AuthGuard server component"
```

---

## Self-Review

**Spec coverage:**
- User account creation ✓ (signup page)
- Email verification ✓ (Resend + Better Auth emailVerification, landing page)
- Login/logout ✓ (login page, account page sign out)
- Saved servers ✓ (saved page + save/unsave toggle API)
- Account profile ✓ (account page)
- Session management (30-day, auto-refresh) ✓ (auth.ts config)
- `requireSession` helper for protected pages ✓

**Gaps:** Vote history page listed in spec — implemented as part of Plan 05 (Voting). Owner account tools (dashboard, listing management) — Plan 05/06.

**Type consistency:** `session.user` typed through Better Auth's `$Infer.Session`. `requireSession` returns `Session` type. `db.savedServer` uses Prisma-generated types consistently.
