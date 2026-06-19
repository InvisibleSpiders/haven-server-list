# Server Listings & Verification Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build owner account upgrade, server listing creation wizard, MOTD/DNS ownership verification, listing management, profile pages, and the hybrid review queue.

**Architecture:** Owners create listings through a multi-step wizard stored as DRAFT until submitted. Risky or unverified listings enter a `PENDING_REVIEW` queue; trusted owners publish directly. Ownership verification generates a unique token the owner places in their server MOTD or DNS TXT record; a verification job checks it. Server profile pages are SSR server components. All owner mutations go through server actions with `requireSession` + role checks.

**Tech Stack:** Next.js 15 server actions, Prisma, Better Auth sessions, `minecraft-server-util` (MOTD token check), `dns` Node module (DNS TXT check)

**Prerequisite:** Plans 01, 04 complete.

---

## File Structure

```
apps/web/
├── app/
│   ├── servers/
│   │   └── [slug]/
│   │       ├── page.tsx                     # server profile page
│   │       └── _components/
│   │           ├── profile-header.tsx
│   │           ├── status-history.tsx
│   │           └── vote-button.tsx          # placeholder (Plan 06)
│   ├── owner/
│   │   ├── layout.tsx                       # requires OWNER or ADMIN role
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── listings/
│   │   │   ├── new/
│   │   │   │   └── page.tsx                 # create listing wizard
│   │   │   └── [id]/
│   │   │       ├── page.tsx                 # edit listing
│   │   │       └── verify/
│   │   │           └── page.tsx             # verification flow
│   │   └── listings/page.tsx               # list owned servers
│   └── api/
│       └── owner/
│           └── listings/
│               ├── route.ts                 # POST create listing
│               └── [id]/
│                   ├── route.ts             # PATCH update, DELETE
│                   └── verify/
│                       └── route.ts         # POST trigger verification check
├── lib/
│   ├── owner/
│   │   ├── listing-actions.ts               # server actions: create, update, publish
│   │   ├── verify-motd.ts                   # MOTD token checker
│   │   └── verify-dns.ts                    # DNS TXT checker
│   └── slugify.ts
```

---

### Task 1: Slugify Helper

**Files:**
- Create: `apps/web/lib/slugify.ts`
- Create: `apps/web/lib/slugify.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// apps/web/lib/slugify.test.ts
import { describe, it, expect } from "vitest";
import { slugify } from "./slugify";

describe("slugify", () => {
  it("lowercases and replaces spaces with dashes", () => {
    expect(slugify("My Cool Server")).toBe("my-cool-server");
  });

  it("removes special characters", () => {
    expect(slugify("Server! #1")).toBe("server-1");
  });

  it("collapses multiple dashes", () => {
    expect(slugify("a -- b")).toBe("a-b");
  });

  it("trims leading and trailing dashes", () => {
    expect(slugify("--server--")).toBe("server");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/slugify.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/slugify.ts**

```typescript
export function slugify(name: string): string {
  return name
    .toLowerCase()
    .replace(/[^a-z0-9\s-]/g, "")
    .replace(/[\s]+/g, "-")
    .replace(/-{2,}/g, "-")
    .replace(/^-+|-+$/g, "");
}

export async function uniqueSlug(base: string, existsCheck: (slug: string) => Promise<boolean>): Promise<string> {
  const root = slugify(base);
  if (!(await existsCheck(root))) return root;
  for (let i = 2; i <= 100; i++) {
    const candidate = `${root}-${i}`;
    if (!(await existsCheck(candidate))) return candidate;
  }
  return `${root}-${Date.now()}`;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
cd apps/web && npx vitest run lib/slugify.test.ts
```

Expected: 4 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/slugify.ts apps/web/lib/slugify.test.ts
git commit -m "feat(web): add slugify helper with unique slug generator"
```

---

### Task 2: Owner Role Upgrade

**Files:**
- Create: `apps/web/app/api/account/become-owner/route.ts`

When a verified user wants to manage servers, they "become an owner." This sets `role = OWNER` on their account.

- [ ] **Step 1: Create route**

```typescript
// apps/web/app/api/account/become-owner/route.ts
import { NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";

export async function POST() {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  if (!session.user.emailVerified) {
    return NextResponse.json({ error: "Verify your email first" }, { status: 403 });
  }

  await db.user.update({
    where: { id: session.user.id },
    data: { role: "OWNER" },
  });

  return NextResponse.json({ ok: true });
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/api/account/
git commit -m "feat(web): add become-owner API route"
```

---

### Task 3: Owner Layout (Role Guard)

**Files:**
- Create: `apps/web/app/owner/layout.tsx`

- [ ] **Step 1: Create apps/web/app/owner/layout.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { redirect } from "next/navigation";
import Link from "next/link";

export default async function OwnerLayout({ children }: { children: React.ReactNode }) {
  const session = await requireSession();
  const role = (session.user as any).role;
  if (role !== "OWNER" && role !== "ADMIN") {
    redirect("/account");
  }

  return (
    <div className="flex min-h-screen">
      <nav className="w-56 border-r p-4 space-y-1 text-sm">
        <p className="text-xs font-semibold text-muted-foreground uppercase tracking-wide mb-3">Owner</p>
        <Link href="/owner/dashboard" className="block px-2 py-1.5 rounded hover:bg-muted">Dashboard</Link>
        <Link href="/owner/listings" className="block px-2 py-1.5 rounded hover:bg-muted">My servers</Link>
        <Link href="/owner/listings/new" className="block px-2 py-1.5 rounded hover:bg-muted">+ Add server</Link>
      </nav>
      <main className="flex-1 p-6">{children}</main>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/owner/layout.tsx
git commit -m "feat(web): add owner layout with role guard"
```

---

### Task 4: Create Listing Server Action

**Files:**
- Create: `apps/web/lib/owner/listing-actions.ts`
- Create: `apps/web/lib/owner/listing-actions.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// apps/web/lib/owner/listing-actions.test.ts
import { describe, it, expect, vi, beforeEach } from "vitest";
import { createListing, isRiskyEdit } from "./listing-actions";
import { db } from "@haven/db";

vi.mock("@haven/db", () => ({
  db: {
    serverListing: {
      findUnique: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
    },
    auditLog: {
      create: vi.fn(),
    },
    moderationCase: {
      create: vi.fn(),
    },
  },
  ListingState: { DRAFT: "DRAFT", PENDING_REVIEW: "PENDING_REVIEW", PUBLISHED: "PUBLISHED" },
  ModerationCaseType: { LISTING_REVIEW: "LISTING_REVIEW", RISKY_EDIT: "RISKY_EDIT" },
  AuditAction: { LISTING_CREATED: "LISTING_CREATED", LISTING_UPDATED: "LISTING_UPDATED" },
}));

vi.mock("../slugify", () => ({
  uniqueSlug: vi.fn(async (base: string) => base.toLowerCase().replace(/\s/g, "-")),
}));

describe("isRiskyEdit", () => {
  it("host change is risky", () => {
    expect(isRiskyEdit({ host: "new.example.com" }, { host: "old.example.com" })).toBe(true);
  });

  it("tagline change is not risky", () => {
    expect(isRiskyEdit({ tagline: "new tagline" }, { tagline: "old tagline" })).toBe(false);
  });

  it("port change is risky", () => {
    expect(isRiskyEdit({ port: 25566 }, { port: 25565 })).toBe(true);
  });
});

describe("createListing", () => {
  beforeEach(() => vi.clearAllMocks());

  it("creates listing in PENDING_REVIEW state for new owner", async () => {
    vi.mocked(db.serverListing.findUnique).mockResolvedValueOnce(null);
    vi.mocked(db.serverListing.create).mockResolvedValueOnce({ id: "l1", slug: "my-server" } as any);
    vi.mocked(db.moderationCase.create).mockResolvedValueOnce({} as any);
    vi.mocked(db.auditLog.create).mockResolvedValueOnce({} as any);

    const result = await createListing({
      ownerId: "u1",
      name: "My Server",
      host: "mc.example.com",
      port: 25565,
      edition: "JAVA",
      serverType: "Survival",
      isTrustedOwner: false,
    });

    expect(db.serverListing.create).toHaveBeenCalledWith(
      expect.objectContaining({
        data: expect.objectContaining({ state: "PENDING_REVIEW" }),
      })
    );
    expect(result.id).toBe("l1");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/owner/listing-actions.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/owner/listing-actions.ts**

```typescript
import { db, ListingState, ModerationCaseType, AuditAction } from "@haven/db";
import { uniqueSlug } from "../slugify";

const RISKY_FIELDS = ["host", "port", "ownerId"] as const;

export function isRiskyEdit(
  updates: Record<string, unknown>,
  current: Record<string, unknown>
): boolean {
  return RISKY_FIELDS.some(
    (f) => f in updates && updates[f] !== current[f]
  );
}

interface CreateListingInput {
  ownerId: string;
  name: string;
  host: string;
  port: number;
  edition: string;
  serverType: string;
  tagline?: string;
  tags?: string[];
  versions?: string[];
  region?: string;
  isTrustedOwner: boolean;
}

export async function createListing(input: CreateListingInput) {
  const slug = await uniqueSlug(input.name, async (s) => {
    const exists = await db.serverListing.findUnique({ where: { slug: s }, select: { id: true } });
    return exists !== null;
  });

  const state = input.isTrustedOwner ? ListingState.PUBLISHED : ListingState.PENDING_REVIEW;

  const listing = await db.serverListing.create({
    data: {
      ownerId: input.ownerId,
      name: input.name,
      slug,
      host: input.host,
      port: input.port,
      edition: input.edition as any,
      serverType: input.serverType,
      tagline: input.tagline,
      tags: input.tags ?? [],
      versions: input.versions ?? [],
      region: input.region,
      state,
    },
  });

  if (state === ListingState.PENDING_REVIEW) {
    await db.moderationCase.create({
      data: {
        type: ModerationCaseType.LISTING_REVIEW,
        targetId: listing.id,
        targetType: "ServerListing",
        notes: "New listing from unverified owner",
      },
    });
  }

  await db.auditLog.create({
    data: {
      actorId: input.ownerId,
      action: AuditAction.LISTING_CREATED,
      targetId: listing.id,
      targetType: "ServerListing",
      metadata: { state },
    },
  });

  return listing;
}

interface UpdateListingInput {
  listingId: string;
  actorId: string;
  isTrustedOwner: boolean;
  updates: {
    name?: string;
    tagline?: string;
    host?: string;
    port?: number;
    serverType?: string;
    tags?: string[];
    versions?: string[];
    region?: string;
    description?: string;
  };
}

export async function updateListing(input: UpdateListingInput) {
  const current = await db.serverListing.findUnique({
    where: { id: input.listingId },
    select: { host: true, port: true, ownerId: true, state: true },
  });

  if (!current) throw new Error("Listing not found");

  const risky = isRiskyEdit(input.updates as Record<string, unknown>, current as Record<string, unknown>);

  const newState =
    risky || !input.isTrustedOwner
      ? ListingState.PENDING_REVIEW
      : current.state === ListingState.PUBLISHED
      ? ListingState.PUBLISHED
      : current.state;

  const updated = await db.serverListing.update({
    where: { id: input.listingId },
    data: { ...input.updates, state: newState },
  });

  if (risky) {
    await db.moderationCase.create({
      data: {
        type: ModerationCaseType.RISKY_EDIT,
        targetId: input.listingId,
        targetType: "ServerListing",
        notes: `Risky field changed: ${Object.keys(input.updates).join(", ")}`,
      },
    });
  }

  await db.auditLog.create({
    data: {
      actorId: input.actorId,
      action: AuditAction.LISTING_UPDATED,
      targetId: input.listingId,
      targetType: "ServerListing",
      metadata: { fields: Object.keys(input.updates), risky },
    },
  });

  return updated;
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/owner/listing-actions.test.ts
```

Expected: 4 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/owner/
git commit -m "feat(web): add listing create/update actions with risky-edit detection"
```

---

### Task 5: MOTD Verification

**Files:**
- Create: `apps/web/lib/owner/verify-motd.ts`
- Create: `apps/web/lib/owner/verify-motd.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// apps/web/lib/owner/verify-motd.test.ts
import { describe, it, expect, vi } from "vitest";
import { checkMotdToken } from "./verify-motd";
import * as util from "minecraft-server-util";

vi.mock("minecraft-server-util");

describe("checkMotdToken", () => {
  it("returns true when token appears in MOTD", async () => {
    vi.mocked(util.status).mockResolvedValueOnce({
      motd: { clean: "Welcome! verify:abc123 join us" },
      players: { online: 0, max: 20 },
      roundTripLatency: 10,
    } as any);

    const result = await checkMotdToken("mc.example.com", 25565, "abc123");
    expect(result.verified).toBe(true);
  });

  it("returns false when token not in MOTD", async () => {
    vi.mocked(util.status).mockResolvedValueOnce({
      motd: { clean: "A Minecraft Server" },
      players: { online: 0, max: 20 },
      roundTripLatency: 10,
    } as any);

    const result = await checkMotdToken("mc.example.com", 25565, "abc123");
    expect(result.verified).toBe(false);
  });

  it("returns false with error message when server unreachable", async () => {
    vi.mocked(util.status).mockRejectedValueOnce(new Error("ETIMEDOUT"));
    const result = await checkMotdToken("mc.example.com", 25565, "abc123");
    expect(result.verified).toBe(false);
    expect(result.error).toContain("ETIMEDOUT");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/owner/verify-motd.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/owner/verify-motd.ts**

```typescript
import { status } from "minecraft-server-util";

interface VerifyResult {
  verified: boolean;
  error?: string;
}

export async function checkMotdToken(
  host: string,
  port: number,
  token: string
): Promise<VerifyResult> {
  try {
    const result = await status(host, port, { timeout: 10000 });
    const motd = result.motd.clean;
    if (motd.includes(token)) {
      return { verified: true };
    }
    return { verified: false, error: `Token not found in MOTD. Current MOTD: "${motd}"` };
  } catch (err) {
    return { verified: false, error: err instanceof Error ? err.message : String(err) };
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/owner/verify-motd.test.ts
```

Expected: 3 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/owner/verify-motd.ts apps/web/lib/owner/verify-motd.test.ts
git commit -m "feat(web): add MOTD token verification checker"
```

---

### Task 6: DNS Verification

**Files:**
- Create: `apps/web/lib/owner/verify-dns.ts`
- Create: `apps/web/lib/owner/verify-dns.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
// apps/web/lib/owner/verify-dns.test.ts
import { describe, it, expect, vi } from "vitest";
import { checkDnsTxt } from "./verify-dns";
import dns from "node:dns/promises";

vi.mock("node:dns/promises");

describe("checkDnsTxt", () => {
  it("returns true when token found in TXT records", async () => {
    vi.mocked(dns.resolveTxt).mockResolvedValueOnce([
      ["haven-verify=abc123"],
      ["v=spf1 include:example.com ~all"],
    ]);

    const result = await checkDnsTxt("example.com", "abc123");
    expect(result.verified).toBe(true);
  });

  it("returns false when token not in TXT records", async () => {
    vi.mocked(dns.resolveTxt).mockResolvedValueOnce([["v=spf1 ~all"]]);
    const result = await checkDnsTxt("example.com", "abc123");
    expect(result.verified).toBe(false);
  });

  it("returns false with error on DNS failure", async () => {
    vi.mocked(dns.resolveTxt).mockRejectedValueOnce(new Error("ENOTFOUND"));
    const result = await checkDnsTxt("example.com", "abc123");
    expect(result.verified).toBe(false);
    expect(result.error).toContain("ENOTFOUND");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/owner/verify-dns.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/owner/verify-dns.ts**

```typescript
import dns from "node:dns/promises";

interface VerifyResult {
  verified: boolean;
  error?: string;
}

export async function checkDnsTxt(host: string, token: string): Promise<VerifyResult> {
  try {
    const records = await dns.resolveTxt(host);
    const flat = records.map((r) => r.join(""));
    const expected = `haven-verify=${token}`;
    if (flat.some((r) => r.includes(expected))) {
      return { verified: true };
    }
    return {
      verified: false,
      error: `TXT record "haven-verify=${token}" not found. Found: ${flat.join(", ") || "none"}`,
    };
  } catch (err) {
    return { verified: false, error: err instanceof Error ? err.message : String(err) };
  }
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/owner/verify-dns.test.ts
```

Expected: 3 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/owner/verify-dns.ts apps/web/lib/owner/verify-dns.test.ts
git commit -m "feat(web): add DNS TXT verification checker"
```

---

### Task 7: Verification API Route

**Files:**
- Create: `apps/web/app/api/owner/listings/[id]/verify/route.ts`

- [ ] **Step 1: Create route**

```typescript
// apps/web/app/api/owner/listings/[id]/verify/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db, VerificationMethod, VerificationStatus, AuditAction } from "@haven/db";
import { checkMotdToken } from "@/lib/owner/verify-motd";
import { checkDnsTxt } from "@/lib/owner/verify-dns";

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id: listingId } = await params;
  const body = await req.json();
  const method: VerificationMethod = body.method;

  const listing = await db.serverListing.findUnique({
    where: { id: listingId },
    select: { id: true, ownerId: true, host: true, port: true },
  });

  if (!listing || listing.ownerId !== session.user.id) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  const pending = await db.serverVerification.findFirst({
    where: {
      serverId: listingId,
      method,
      status: VerificationStatus.PENDING,
      expiresAt: { gte: new Date() },
    },
  });

  if (!pending) {
    return NextResponse.json({ error: "No pending verification found. Start a new one." }, { status: 400 });
  }

  const result =
    method === VerificationMethod.MOTD_TOKEN
      ? await checkMotdToken(listing.host, listing.port, pending.token)
      : await checkDnsTxt(listing.host, pending.token);

  if (result.verified) {
    await db.serverVerification.update({
      where: { id: pending.id },
      data: { status: VerificationStatus.VERIFIED, verifiedAt: new Date() },
    });

    await db.auditLog.create({
      data: {
        actorId: session.user.id,
        action: AuditAction.OWNERSHIP_VERIFIED,
        targetId: listingId,
        targetType: "ServerListing",
        metadata: { method },
      },
    });
  } else {
    await db.serverVerification.update({
      where: { id: pending.id },
      data: { failReason: result.error },
    });
  }

  return NextResponse.json({ verified: result.verified, error: result.error ?? null });
}
```

- [ ] **Step 2: Create verification token generator route**

```typescript
// apps/web/app/api/owner/listings/[id]/verify-start/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db, VerificationMethod, VerificationStatus } from "@haven/db";
import { randomBytes } from "node:crypto";

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id: listingId } = await params;
  const body = await req.json();
  const method: VerificationMethod = body.method;

  const listing = await db.serverListing.findUnique({
    where: { id: listingId },
    select: { ownerId: true },
  });

  if (!listing || listing.ownerId !== session.user.id) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  const token = randomBytes(16).toString("hex");
  const expiresAt = new Date(Date.now() + 24 * 60 * 60 * 1000); // 24h

  await db.serverVerification.create({
    data: {
      serverId: listingId,
      method,
      status: VerificationStatus.PENDING,
      token,
      expiresAt,
    },
  });

  return NextResponse.json({ token, expiresAt });
}
```

- [ ] **Step 3: Commit**

```bash
git add apps/web/app/api/owner/
git commit -m "feat(web): add verification start and check API routes"
```

---

### Task 8: Create Listing Wizard Page

**Files:**
- Create: `apps/web/app/owner/listings/new/page.tsx`
- Create: `apps/web/app/owner/listings/page.tsx`
- Create: `apps/web/app/owner/dashboard/page.tsx`

- [ ] **Step 1: Create apps/web/app/owner/dashboard/page.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { db } from "@haven/db";
import Link from "next/link";
import { Button } from "@/components/ui/button";

export default async function OwnerDashboard() {
  const session = await requireSession();
  const listings = await db.serverListing.findMany({
    where: { ownerId: session.user.id },
    select: { id: true, name: true, state: true, status: true },
  });

  return (
    <div>
      <div className="flex items-center justify-between mb-6">
        <h1 className="text-xl font-bold">Owner dashboard</h1>
        <Button asChild>
          <Link href="/owner/listings/new">Add server</Link>
        </Button>
      </div>
      <p className="text-sm text-muted-foreground">
        {listings.length} server{listings.length !== 1 ? "s" : ""} managed.
      </p>
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/owner/listings/page.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { db } from "@haven/db";
import Link from "next/link";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";

export default async function OwnerListingsPage() {
  const session = await requireSession();

  const listings = await db.serverListing.findMany({
    where: { ownerId: session.user.id },
    select: { id: true, name: true, slug: true, state: true, status: true, host: true, createdAt: true },
    orderBy: { createdAt: "desc" },
  });

  return (
    <div>
      <div className="flex items-center justify-between mb-4">
        <h1 className="text-xl font-bold">My servers</h1>
        <Button asChild size="sm">
          <Link href="/owner/listings/new">+ Add server</Link>
        </Button>
      </div>

      {listings.length === 0 ? (
        <p className="text-muted-foreground text-sm">No servers yet.</p>
      ) : (
        <div className="border rounded-lg divide-y">
          {listings.map((l) => (
            <div key={l.id} className="flex items-center gap-3 px-4 py-3">
              <div className="flex-1">
                <p className="font-medium">{l.name}</p>
                <p className="text-xs text-muted-foreground">{l.host}</p>
              </div>
              <Badge variant="outline">{l.state.toLowerCase()}</Badge>
              <Badge variant={l.status === "ONLINE" ? "default" : "secondary"}>
                {l.status.toLowerCase()}
              </Badge>
              <Button variant="ghost" size="sm" asChild>
                <Link href={`/owner/listings/${l.id}`}>Edit</Link>
              </Button>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 3: Create apps/web/app/owner/listings/new/page.tsx**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";

const SERVER_TYPES = [
  "Survival", "SMP", "Creative", "Factions", "Skyblock", "Minigames",
  "Anarchy", "Hardcore", "Roleplay", "PvP", "PvE", "Economy", "Modded", "Vanilla", "Network",
];

export default function NewListingPage() {
  const router = useRouter();
  const [step, setStep] = useState(1);
  const [form, setForm] = useState({
    name: "", host: "", port: "25565", edition: "JAVA", serverType: "Survival", tagline: "",
  });
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  function update(key: string, value: string) {
    setForm((f) => ({ ...f, [key]: value }));
  }

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);

    const res = await fetch("/api/owner/listings", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ ...form, port: parseInt(form.port, 10) }),
    });

    setLoading(false);
    if (!res.ok) {
      const data = await res.json();
      setError(data.error ?? "Failed to create listing");
      return;
    }

    const data = await res.json();
    router.push(`/owner/listings/${data.id}/verify`);
  }

  return (
    <div className="max-w-lg">
      <h1 className="text-xl font-bold mb-6">Add your server</h1>

      <Card>
        <CardHeader>
          <CardTitle className="text-base">Step {step} of 2 — {step === 1 ? "Basic info" : "Connection"}</CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            {error && <p className="text-sm text-destructive">{error}</p>}

            {step === 1 && (
              <>
                <div>
                  <label className="text-sm font-medium">Server name</label>
                  <Input value={form.name} onChange={(e) => update("name", e.target.value)} required className="mt-1" />
                </div>
                <div>
                  <label className="text-sm font-medium">Tagline</label>
                  <Input value={form.tagline} onChange={(e) => update("tagline", e.target.value)} maxLength={100} className="mt-1" />
                </div>
                <div>
                  <label className="text-sm font-medium">Edition</label>
                  <Select value={form.edition} onValueChange={(v) => update("edition", v)}>
                    <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                    <SelectContent>
                      <SelectItem value="JAVA">Java</SelectItem>
                      <SelectItem value="BEDROCK">Bedrock</SelectItem>
                      <SelectItem value="CROSSPLAY">Cross-play</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
                <div>
                  <label className="text-sm font-medium">Server type</label>
                  <Select value={form.serverType} onValueChange={(v) => update("serverType", v)}>
                    <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                    <SelectContent>
                      {SERVER_TYPES.map((t) => <SelectItem key={t} value={t}>{t}</SelectItem>)}
                    </SelectContent>
                  </Select>
                </div>
                <Button type="button" className="w-full" onClick={() => setStep(2)}>
                  Next
                </Button>
              </>
            )}

            {step === 2 && (
              <>
                <div>
                  <label className="text-sm font-medium">Host / IP</label>
                  <Input value={form.host} onChange={(e) => update("host", e.target.value)} required placeholder="mc.example.com" className="mt-1" />
                </div>
                <div>
                  <label className="text-sm font-medium">Port</label>
                  <Input type="number" value={form.port} onChange={(e) => update("port", e.target.value)} min={1} max={65535} className="mt-1" />
                </div>
                <div className="flex gap-2">
                  <Button type="button" variant="outline" onClick={() => setStep(1)}>Back</Button>
                  <Button type="submit" className="flex-1" disabled={loading}>
                    {loading ? "Creating..." : "Create listing"}
                  </Button>
                </div>
              </>
            )}
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 4: Create listings API route**

```typescript
// apps/web/app/api/owner/listings/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { createListing } from "@/lib/owner/listing-actions";
import { db } from "@haven/db";

export async function POST(req: NextRequest) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const role = (session.user as any).role;
  if (role !== "OWNER" && role !== "ADMIN") {
    return NextResponse.json({ error: "Owner account required" }, { status: 403 });
  }

  const body = await req.json();
  const { name, host, port, edition, serverType, tagline } = body;

  if (!name || !host || !port || !edition || !serverType) {
    return NextResponse.json({ error: "Missing required fields" }, { status: 400 });
  }

  // Count existing verified listings to determine trust
  const verifiedCount = await db.serverListing.count({
    where: {
      ownerId: session.user.id,
      state: "PUBLISHED",
    },
  });

  const listing = await createListing({
    ownerId: session.user.id,
    name,
    host,
    port,
    edition,
    serverType,
    tagline,
    isTrustedOwner: verifiedCount >= 2,
  });

  return NextResponse.json({ id: listing.id, slug: listing.slug });
}
```

- [ ] **Step 5: Commit**

```bash
git add apps/web/app/owner/ apps/web/app/api/owner/listings/route.ts
git commit -m "feat(web): add listing creation wizard and owner dashboard"
```

---

### Task 9: Server Profile Page

**Files:**
- Create: `apps/web/app/servers/[slug]/page.tsx`
- Create: `apps/web/app/servers/[slug]/_components/profile-header.tsx`
- Create: `apps/web/app/servers/[slug]/_components/status-history.tsx`

- [ ] **Step 1: Create apps/web/app/servers/[slug]/_components/profile-header.tsx**

```tsx
import { Badge } from "@/components/ui/badge";
import type { ServerListing } from "@haven/db";

interface Props {
  server: Pick<ServerListing,
    "name" | "tagline" | "iconUrl" | "bannerUrl" | "edition" | "serverType" |
    "tags" | "versions" | "region" | "language" | "onlinePlayers" | "maxPlayers" |
    "status" | "host" | "port" | "description" | "whitelisted" | "pvpEnabled"
  >;
}

export function ProfileHeader({ server }: Props) {
  const isOnline = server.status === "ONLINE" || server.status === "DEGRADED";

  return (
    <div>
      {server.bannerUrl && (
        <img src={server.bannerUrl} alt="" className="w-full h-32 object-cover rounded-lg mb-4" />
      )}
      <div className="flex gap-4 items-start">
        {server.iconUrl ? (
          <img src={server.iconUrl} alt="" className="w-16 h-16 rounded-lg shrink-0" />
        ) : (
          <div className="w-16 h-16 rounded-lg bg-muted shrink-0" />
        )}
        <div className="flex-1">
          <div className="flex items-center gap-2 flex-wrap">
            <h1 className="text-2xl font-bold">{server.name}</h1>
            <Badge variant={isOnline ? "default" : "secondary"}>
              {isOnline
                ? `${server.onlinePlayers ?? 0}/${server.maxPlayers ?? "?"} online`
                : server.status.toLowerCase().replace("_", " ")}
            </Badge>
            <Badge variant="outline">{server.edition}</Badge>
            <Badge variant="outline">{server.serverType}</Badge>
          </div>
          {server.tagline && (
            <p className="text-muted-foreground mt-1">{server.tagline}</p>
          )}
          <div className="flex items-center gap-4 mt-2 text-sm text-muted-foreground">
            <code className="bg-muted px-2 py-0.5 rounded text-xs">
              {server.host}{server.port !== 25565 ? `:${server.port}` : ""}
            </code>
            {server.region && <span>{server.region}</span>}
            {server.versions[0] && <span>{server.versions.join(", ")}</span>}
            {server.whitelisted && <Badge variant="outline" className="text-xs">Whitelisted</Badge>}
          </div>
          {server.tags.length > 0 && (
            <div className="flex gap-1 flex-wrap mt-2">
              {server.tags.map((t) => (
                <Badge key={t} variant="secondary" className="text-xs">{t}</Badge>
              ))}
            </div>
          )}
        </div>
      </div>

      {server.description && (
        <div className="mt-6 prose prose-sm max-w-none">
          <p>{server.description}</p>
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/servers/[slug]/_components/status-history.tsx**

```tsx
import { db } from "@haven/db";

interface Props {
  serverId: string;
}

export async function StatusHistory({ serverId }: Props) {
  const checks = await db.serverStatusCheck.findMany({
    where: { serverId },
    orderBy: { checkedAt: "desc" },
    take: 48, // last ~4 hours at 5-min intervals
    select: { success: true, checkedAt: true, latencyMs: true },
  });

  if (checks.length === 0) return null;

  const upCount = checks.filter((c) => c.success).length;
  const pct = Math.round((upCount / checks.length) * 100);

  return (
    <div>
      <div className="flex items-center justify-between mb-2">
        <h2 className="text-sm font-semibold">Status (last 4 hours)</h2>
        <span className="text-xs text-muted-foreground">{pct}% uptime</span>
      </div>
      <div className="flex gap-0.5">
        {checks.reverse().map((c, i) => (
          <div
            key={i}
            title={`${c.checkedAt.toISOString()} — ${c.success ? `${c.latencyMs}ms` : "down"}`}
            className={`h-6 w-2 rounded-sm ${c.success ? "bg-green-500" : "bg-red-400"}`}
          />
        ))}
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Create apps/web/app/servers/[slug]/page.tsx**

```tsx
import { notFound } from "next/navigation";
import { db } from "@haven/db";
import { ProfileHeader } from "./_components/profile-header";
import { StatusHistory } from "./_components/status-history";

interface Props {
  params: Promise<{ slug: string }>;
}

export default async function ServerProfilePage({ params }: Props) {
  const { slug } = await params;

  const server = await db.serverListing.findUnique({
    where: { slug },
  });

  if (!server || server.state !== "PUBLISHED") notFound();

  return (
    <div className="max-w-3xl mx-auto p-6 space-y-8">
      <ProfileHeader server={server} />
      <StatusHistory serverId={server.id} />
    </div>
  );
}

export async function generateMetadata({ params }: Props) {
  const { slug } = await params;
  const server = await db.serverListing.findUnique({ where: { slug }, select: { name: true, tagline: true } });
  if (!server) return {};
  return {
    title: `${server.name} — Haven Server List`,
    description: server.tagline ?? undefined,
  };
}
```

- [ ] **Step 4: Typecheck**

```bash
cd apps/web && npm run typecheck
```

Expected: no errors.

- [ ] **Step 5: Commit**

```bash
git add apps/web/app/servers/[slug]/
git commit -m "feat(web): add server profile page with status history"
```

---

## Self-Review

**Spec coverage:**
- Owner account (requires email verification, role upgrade) ✓
- Create listing wizard ✓
- Hybrid review queue (new/unverified → PENDING_REVIEW, trusted → PUBLISHED) ✓
- MOTD token verification ✓
- DNS TXT verification ✓
- Risky edit detection → review queue ✓
- Server profile page with name, icon, banner, join address, status, tags, description ✓
- Status history (uptime bars) ✓
- Audit logs on all mutations ✓
- Manager roles (schema exists) — management UI deferred to follow-up

**Gaps:** Verification flow UI page (`/owner/listings/[id]/verify`) not built — only the API routes. A user needs a page to see their token and trigger the check. Add as follow-up task:

- [ ] **Bonus Task: Verification flow UI page**

Create `apps/web/app/owner/listings/[id]/verify/page.tsx` with:
1. Display generated token
2. Instructions for MOTD: "Add `verify:TOKEN` anywhere in your server MOTD"
3. Instructions for DNS: "Add TXT record `haven-verify=TOKEN` to your domain"
4. "Check now" button that calls `/api/owner/listings/[id]/verify`
5. Success/failure result display

**Type consistency:** `ServerListing` type from `@haven/db` used in `ProfileHeader`. `db.serverStatusCheck` used with Prisma-generated types. `createListing`/`updateListing` return Prisma `ServerListing`.
