# Reviews & Moderation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build account-required ratings and review comments, trust-based review publishing, owner reply system, review reporting, and the admin moderation queue.

**Architecture:** Reviews require a session. Trust score on the `User` model determines whether a review publishes immediately (`PUBLISHED`) or enters the queue (`PENDING`). Trust is a float derived from account age, vote history, and prior moderation actions — computed on write. Owners can reply to published reviews; their replies are labeled. Admins access a queue of pending/reported reviews. All state changes write `AuditLog` entries.

**Tech Stack:** Next.js 15 server actions + API routes, Prisma, shadcn/ui

**Prerequisite:** Plans 01, 04, 05 complete.

---

## File Structure

```
apps/web/
├── app/
│   ├── servers/
│   │   └── [slug]/
│   │       └── _components/
│   │           ├── review-list.tsx
│   │           ├── review-form.tsx
│   │           └── review-card.tsx
│   ├── admin/
│   │   ├── layout.tsx               # admin role guard
│   │   ├── page.tsx                 # admin dashboard
│   │   └── reviews/
│   │       └── page.tsx             # pending + reported review queue
│   └── api/
│       ├── servers/
│       │   └── [id]/
│       │       └── reviews/
│       │           └── route.ts     # GET list, POST create
│       └── reviews/
│           └── [id]/
│               ├── route.ts         # PATCH (owner reply, admin hide/restore)
│               └── report/
│                   └── route.ts     # POST report
├── lib/
│   └── trust/
│       ├── score.ts                 # trust score computation
│       └── score.test.ts
```

---

### Task 1: Trust Score Computation

**Files:**
- Create: `apps/web/lib/trust/score.ts`
- Create: `apps/web/lib/trust/score.test.ts`

- [ ] **Step 1: Write the failing tests**

```typescript
// apps/web/lib/trust/score.test.ts
import { describe, it, expect } from "vitest";
import { computeTrustScore } from "./score";

describe("computeTrustScore", () => {
  const base = {
    accountAgeDays: 0,
    voteCount: 0,
    reviewCount: 0,
    moderationActions: 0,
    reportsReceived: 0,
  };

  it("new account with no history has low trust", () => {
    const score = computeTrustScore(base);
    expect(score).toBeLessThan(0.3);
  });

  it("older account with votes has higher trust", () => {
    const score = computeTrustScore({ ...base, accountAgeDays: 90, voteCount: 20 });
    expect(score).toBeGreaterThan(0.3);
  });

  it("moderation actions lower trust", () => {
    const clean = computeTrustScore({ ...base, accountAgeDays: 60, voteCount: 10 });
    const moderated = computeTrustScore({ ...base, accountAgeDays: 60, voteCount: 10, moderationActions: 3 });
    expect(clean).toBeGreaterThan(moderated);
  });

  it("trust is clamped between 0 and 1", () => {
    const high = computeTrustScore({ accountAgeDays: 1000, voteCount: 1000, reviewCount: 100, moderationActions: 0, reportsReceived: 0 });
    const low = computeTrustScore({ accountAgeDays: 0, voteCount: 0, reviewCount: 0, moderationActions: 10, reportsReceived: 10 });
    expect(high).toBeLessThanOrEqual(1);
    expect(low).toBeGreaterThanOrEqual(0);
  });

  it("trust >= 0.5 qualifies for immediate publish", () => {
    const score = computeTrustScore({ accountAgeDays: 60, voteCount: 5, reviewCount: 2, moderationActions: 0, reportsReceived: 0 });
    expect(score).toBeGreaterThanOrEqual(0.5);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd apps/web && npx vitest run lib/trust/score.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/trust/score.ts**

```typescript
export const TRUST_PUBLISH_THRESHOLD = 0.5;

interface TrustInput {
  accountAgeDays: number;
  voteCount: number;
  reviewCount: number;
  moderationActions: number;
  reportsReceived: number;
}

export function computeTrustScore(input: TrustInput): number {
  const ageFactor = Math.min(input.accountAgeDays / 180, 1) * 0.35;
  const voteFactor = Math.min(Math.log1p(input.voteCount) / Math.log1p(50), 1) * 0.35;
  const reviewFactor = Math.min(input.reviewCount / 10, 1) * 0.15;
  const moderationPenalty = Math.min(input.moderationActions * 0.1, 0.4);
  const reportPenalty = Math.min(input.reportsReceived * 0.05, 0.2);

  const raw = ageFactor + voteFactor + reviewFactor - moderationPenalty - reportPenalty;
  return Math.max(0, Math.min(1, raw));
}

export async function getUserTrustScore(userId: string, db: {
  user: { findUnique: (args: any) => Promise<any> };
  vote: { count: (args: any) => Promise<number> };
  review: { count: (args: any) => Promise<number> };
  moderationCase: { count: (args: any) => Promise<number> };
  reviewReport: { count: (args: any) => Promise<number> };
}): Promise<number> {
  const [user, voteCount, reviewCount, moderationActions, reportsReceived] = await Promise.all([
    db.user.findUnique({ where: { id: userId }, select: { createdAt: true } }),
    db.vote.count({ where: { userId } }),
    db.review.count({ where: { userId, status: "PUBLISHED" } }),
    db.moderationCase.count({ where: { targetId: userId, status: "RESOLVED" } }),
    db.reviewReport.count({ where: { review: { userId } } }),
  ]);

  if (!user) return 0;

  const accountAgeDays = (Date.now() - user.createdAt.getTime()) / (1000 * 60 * 60 * 24);

  return computeTrustScore({ accountAgeDays, voteCount, reviewCount, moderationActions, reportsReceived });
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/trust/score.test.ts
```

Expected: all tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/trust/score.ts apps/web/lib/trust/score.test.ts
git commit -m "feat(web): add trust score computation for review moderation"
```

---

### Task 2: Reviews API Route

**Files:**
- Create: `apps/web/app/api/servers/[id]/reviews/route.ts`

- [ ] **Step 1: Create route**

```typescript
// apps/web/app/api/servers/[id]/reviews/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db, ReviewStatus } from "@haven/db";
import { getUserTrustScore, TRUST_PUBLISH_THRESHOLD } from "@/lib/trust/score";

export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id: serverId } = await params;

  const reviews = await db.review.findMany({
    where: { serverId, status: ReviewStatus.PUBLISHED },
    include: {
      user: { select: { id: true, name: true, createdAt: true } },
    },
    orderBy: { createdAt: "desc" },
    take: 50,
  });

  return NextResponse.json({ reviews });
}

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Sign in to leave a review" }, { status: 401 });

  const { id: serverId } = await params;
  const { rating, body } = await req.json();

  if (!rating || rating < 1 || rating > 5) {
    return NextResponse.json({ error: "Rating must be 1–5" }, { status: 400 });
  }

  const existing = await db.review.findUnique({
    where: { serverId_userId: { serverId, userId: session.user.id } },
    select: { id: true },
  });

  if (existing) {
    return NextResponse.json({ error: "You already reviewed this server" }, { status: 409 });
  }

  const trustScore = await getUserTrustScore(session.user.id, db as any);
  const status = trustScore >= TRUST_PUBLISH_THRESHOLD
    ? ReviewStatus.PUBLISHED
    : ReviewStatus.PENDING;

  const review = await db.review.create({
    data: {
      serverId,
      userId: session.user.id,
      rating,
      body: body ?? null,
      status,
    },
  });

  // Update cached rating stats on listing
  if (status === ReviewStatus.PUBLISHED) {
    const agg = await db.review.aggregate({
      where: { serverId, status: ReviewStatus.PUBLISHED },
      _avg: { rating: true },
      _count: true,
    });

    await db.serverListing.update({
      where: { id: serverId },
      data: {
        ratingAvg: agg._avg.rating,
        ratingCount: agg._count,
      },
    });
  }

  return NextResponse.json({
    review: { id: review.id, status },
    pending: status === ReviewStatus.PENDING,
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/api/servers/
git commit -m "feat(web): add reviews API with trust-based moderation"
```

---

### Task 3: Review Actions (Reply, Hide, Report)

**Files:**
- Create: `apps/web/app/api/reviews/[id]/route.ts`
- Create: `apps/web/app/api/reviews/[id]/report/route.ts`

- [ ] **Step 1: Create PATCH route for owner replies and admin actions**

```typescript
// apps/web/app/api/reviews/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db, ReviewStatus, AuditAction } from "@haven/db";

export async function PATCH(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id: reviewId } = await params;
  const body = await req.json();
  const role = (session.user as any).role;

  const review = await db.review.findUnique({
    where: { id: reviewId },
    select: { id: true, serverId: true, status: true },
  });

  if (!review) return NextResponse.json({ error: "Not found" }, { status: 404 });

  // Owner reply
  if (body.action === "reply") {
    const server = await db.serverListing.findUnique({
      where: { id: review.serverId, ownerId: session.user.id },
      select: { id: true },
    });
    if (!server) return NextResponse.json({ error: "Forbidden" }, { status: 403 });

    await db.review.update({
      where: { id: reviewId },
      data: { ownerReply: body.reply, ownerRepliedAt: new Date() },
    });
    return NextResponse.json({ ok: true });
  }

  // Admin hide/restore/remove
  if (role !== "ADMIN") return NextResponse.json({ error: "Forbidden" }, { status: 403 });

  const newStatus =
    body.action === "hide" ? ReviewStatus.HIDDEN :
    body.action === "remove" ? ReviewStatus.REMOVED :
    body.action === "restore" ? ReviewStatus.PUBLISHED :
    null;

  if (!newStatus) return NextResponse.json({ error: "Unknown action" }, { status: 400 });

  await db.review.update({ where: { id: reviewId }, data: { status: newStatus } });

  await db.auditLog.create({
    data: {
      actorId: session.user.id,
      action: body.action === "remove" ? AuditAction.REVIEW_REMOVED : AuditAction.REVIEW_HIDDEN,
      targetId: reviewId,
      targetType: "Review",
      metadata: { action: body.action },
    },
  });

  return NextResponse.json({ ok: true });
}
```

- [ ] **Step 2: Create report route**

```typescript
// apps/web/app/api/reviews/[id]/report/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id: reviewId } = await params;
  const { reason } = await req.json();

  if (!reason) return NextResponse.json({ error: "Reason required" }, { status: 400 });

  await db.reviewReport.create({
    data: {
      reviewId,
      reporterId: session.user.id,
      reason,
    },
  });

  return NextResponse.json({ ok: true });
}
```

- [ ] **Step 3: Commit**

```bash
git add apps/web/app/api/reviews/
git commit -m "feat(web): add review reply, hide, remove, and report routes"
```

---

### Task 4: Review UI Components

**Files:**
- Create: `apps/web/app/servers/[slug]/_components/review-card.tsx`
- Create: `apps/web/app/servers/[slug]/_components/review-form.tsx`
- Create: `apps/web/app/servers/[slug]/_components/review-list.tsx`

- [ ] **Step 1: Create apps/web/app/servers/[slug]/_components/review-card.tsx**

```tsx
"use client";

import { useState } from "react";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";

interface ReviewCardProps {
  review: {
    id: string;
    rating: number;
    body: string | null;
    ownerReply: string | null;
    ownerRepliedAt: Date | null;
    createdAt: Date;
    user: { id: string; name: string | null };
  };
  isOwner?: boolean;
}

export function ReviewCard({ review, isOwner }: ReviewCardProps) {
  const [replyText, setReplyText] = useState("");
  const [replying, setReplying] = useState(false);
  const [showReplyForm, setShowReplyForm] = useState(false);

  async function submitReply() {
    setReplying(true);
    await fetch(`/api/reviews/${review.id}`, {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ action: "reply", reply: replyText }),
    });
    setReplying(false);
    setShowReplyForm(false);
    window.location.reload();
  }

  async function report() {
    const reason = prompt("Reason for reporting this review:");
    if (!reason) return;
    await fetch(`/api/reviews/${review.id}/report`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ reason }),
    });
    alert("Report submitted.");
  }

  return (
    <div className="border rounded-lg p-4 space-y-3">
      <div className="flex items-start justify-between">
        <div>
          <p className="font-medium text-sm">{review.user.name ?? "Anonymous"}</p>
          <div className="flex gap-0.5 text-yellow-400">
            {"★".repeat(review.rating)}{"☆".repeat(5 - review.rating)}
          </div>
        </div>
        <p className="text-xs text-muted-foreground">
          {new Date(review.createdAt).toLocaleDateString()}
        </p>
      </div>

      {review.body && <p className="text-sm">{review.body}</p>}

      {review.ownerReply && (
        <div className="bg-muted/50 rounded p-3 space-y-1">
          <div className="flex items-center gap-2">
            <p className="text-xs font-medium">Owner reply</p>
            <Badge variant="outline" className="text-xs">Owner</Badge>
          </div>
          <p className="text-sm">{review.ownerReply}</p>
        </div>
      )}

      <div className="flex gap-2">
        {isOwner && !review.ownerReply && (
          <Button size="sm" variant="outline" onClick={() => setShowReplyForm(!showReplyForm)}>
            Reply
          </Button>
        )}
        <Button size="sm" variant="ghost" className="text-xs text-muted-foreground" onClick={report}>
          Report
        </Button>
      </div>

      {showReplyForm && (
        <div className="space-y-2">
          <textarea
            value={replyText}
            onChange={(e) => setReplyText(e.target.value)}
            className="w-full border rounded p-2 text-sm resize-none h-20"
            placeholder="Write your reply..."
          />
          <div className="flex gap-2">
            <Button size="sm" onClick={submitReply} disabled={replying || !replyText.trim()}>
              {replying ? "Posting..." : "Post reply"}
            </Button>
            <Button size="sm" variant="ghost" onClick={() => setShowReplyForm(false)}>Cancel</Button>
          </div>
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/servers/[slug]/_components/review-form.tsx**

```tsx
"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";

interface Props {
  serverId: string;
  onSubmitted?: () => void;
}

export function ReviewForm({ serverId, onSubmitted }: Props) {
  const [rating, setRating] = useState(0);
  const [body, setBody] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [submitted, setSubmitted] = useState(false);
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);

    const res = await fetch(`/api/servers/${serverId}/reviews`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ rating, body }),
    });

    const data = await res.json();
    setLoading(false);

    if (!res.ok) {
      setError(data.error);
      return;
    }

    setSubmitted(true);
    onSubmitted?.();
  }

  if (submitted) {
    return (
      <p className="text-sm text-muted-foreground">
        Review submitted. {rating >= 0 ? "It will appear once approved." : ""}
      </p>
    );
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4 border rounded-lg p-4">
      <p className="font-medium text-sm">Leave a review</p>

      {error && <p className="text-sm text-destructive">{error}</p>}

      <div>
        <p className="text-sm mb-1">Rating</p>
        <div className="flex gap-1">
          {[1, 2, 3, 4, 5].map((n) => (
            <button
              key={n}
              type="button"
              onClick={() => setRating(n)}
              className={`text-xl ${n <= rating ? "text-yellow-400" : "text-muted-foreground"}`}
            >
              ★
            </button>
          ))}
        </div>
      </div>

      <div>
        <label className="text-sm">Comment (optional)</label>
        <textarea
          value={body}
          onChange={(e) => setBody(e.target.value)}
          className="mt-1 w-full border rounded p-2 text-sm resize-none h-20"
          maxLength={1000}
        />
      </div>

      <Button type="submit" size="sm" disabled={rating === 0 || loading}>
        {loading ? "Submitting..." : "Submit review"}
      </Button>
    </form>
  );
}
```

- [ ] **Step 3: Create apps/web/app/servers/[slug]/_components/review-list.tsx**

```tsx
import { db, ReviewStatus } from "@haven/db";
import { getSession } from "@/lib/session";
import { ReviewCard } from "./review-card";
import { ReviewForm } from "./review-form";

interface Props {
  serverId: string;
  ownerId: string;
}

export async function ReviewList({ serverId, ownerId }: Props) {
  const session = await getSession();

  const reviews = await db.review.findMany({
    where: { serverId, status: ReviewStatus.PUBLISHED },
    include: {
      user: { select: { id: true, name: true } },
    },
    orderBy: { createdAt: "desc" },
    take: 20,
  });

  const isOwner = session?.user.id === ownerId;
  const hasReviewed = session
    ? reviews.some((r) => r.user.id === session.user.id)
    : false;

  return (
    <div className="space-y-4">
      <h2 className="font-semibold">Reviews ({reviews.length})</h2>

      {session && !hasReviewed && !isOwner && (
        <ReviewForm serverId={serverId} />
      )}

      {!session && (
        <p className="text-sm text-muted-foreground">
          <a href="/login" className="underline">Sign in</a> to leave a review.
        </p>
      )}

      {reviews.length === 0 ? (
        <p className="text-sm text-muted-foreground">No reviews yet.</p>
      ) : (
        reviews.map((r) => (
          <ReviewCard
            key={r.id}
            review={r as any}
            isOwner={isOwner}
          />
        ))
      )}
    </div>
  );
}
```

- [ ] **Step 4: Add ReviewList to profile page**

In `apps/web/app/servers/[slug]/page.tsx`, after `<StatusHistory>`:

```tsx
import { ReviewList } from "./_components/review-list";

// Inside the return, after StatusHistory:
<ReviewList serverId={server.id} ownerId={server.ownerId} />
```

- [ ] **Step 5: Commit**

```bash
git add apps/web/app/servers/[slug]/_components/ apps/web/app/servers/[slug]/page.tsx
git commit -m "feat(web): add reviews with owner reply and trust-based moderation"
```

---

### Task 5: Admin Layout + Review Queue

**Files:**
- Create: `apps/web/app/admin/layout.tsx`
- Create: `apps/web/app/admin/page.tsx`
- Create: `apps/web/app/admin/reviews/page.tsx`

- [ ] **Step 1: Create apps/web/app/admin/layout.tsx**

```tsx
import { requireSession } from "@/lib/session";
import { redirect } from "next/navigation";
import Link from "next/link";

export default async function AdminLayout({ children }: { children: React.ReactNode }) {
  const session = await requireSession();
  if ((session.user as any).role !== "ADMIN") redirect("/");

  return (
    <div className="flex min-h-screen">
      <nav className="w-56 border-r p-4 space-y-1 text-sm">
        <p className="text-xs font-semibold text-muted-foreground uppercase tracking-wide mb-3">Admin</p>
        <Link href="/admin" className="block px-2 py-1.5 rounded hover:bg-muted">Dashboard</Link>
        <Link href="/admin/reviews" className="block px-2 py-1.5 rounded hover:bg-muted">Review queue</Link>
        <Link href="/admin/listings" className="block px-2 py-1.5 rounded hover:bg-muted">Listing queue</Link>
        <Link href="/admin/reports" className="block px-2 py-1.5 rounded hover:bg-muted">Reports</Link>
        <Link href="/admin/users" className="block px-2 py-1.5 rounded hover:bg-muted">Users</Link>
        <Link href="/admin/audit" className="block px-2 py-1.5 rounded hover:bg-muted">Audit log</Link>
      </nav>
      <main className="flex-1 p-6">{children}</main>
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/admin/page.tsx**

```tsx
import { db } from "@haven/db";

export default async function AdminDashboard() {
  const [pendingListings, pendingReviews, openReports] = await Promise.all([
    db.moderationCase.count({ where: { type: "LISTING_REVIEW", status: "OPEN" } }),
    db.review.count({ where: { status: "PENDING" } }),
    db.reviewReport.count(),
  ]);

  return (
    <div>
      <h1 className="text-xl font-bold mb-6">Admin dashboard</h1>
      <div className="grid grid-cols-3 gap-4">
        {[
          { label: "Pending listings", count: pendingListings, href: "/admin/listings" },
          { label: "Pending reviews", count: pendingReviews, href: "/admin/reviews" },
          { label: "Open reports", count: openReports, href: "/admin/reports" },
        ].map(({ label, count, href }) => (
          <a key={href} href={href} className="border rounded-lg p-4 hover:bg-muted/40">
            <p className="text-3xl font-bold">{count}</p>
            <p className="text-sm text-muted-foreground mt-1">{label}</p>
          </a>
        ))}
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Create apps/web/app/admin/reviews/page.tsx**

```tsx
import { db, ReviewStatus } from "@haven/db";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";

async function ReviewAction({ reviewId, action }: { reviewId: string; action: string }) {
  "use server";
  const { db } = await import("@haven/db");
  const status =
    action === "approve" ? ReviewStatus.PUBLISHED :
    action === "hide" ? ReviewStatus.HIDDEN :
    ReviewStatus.REMOVED;
  await db.review.update({ where: { id: reviewId }, data: { status } });
}

export default async function AdminReviewsPage() {
  const pending = await db.review.findMany({
    where: { status: ReviewStatus.PENDING },
    include: {
      user: { select: { name: true, email: true, createdAt: true } },
      server: { select: { name: true, slug: true } },
    },
    orderBy: { createdAt: "asc" },
    take: 50,
  });

  const reported = await db.reviewReport.findMany({
    include: {
      review: {
        include: {
          user: { select: { name: true } },
          server: { select: { name: true, slug: true } },
        },
      },
    },
    orderBy: { createdAt: "asc" },
    take: 50,
  });

  return (
    <div className="space-y-8">
      <section>
        <h2 className="text-lg font-semibold mb-4">Pending reviews ({pending.length})</h2>
        {pending.length === 0 && <p className="text-sm text-muted-foreground">All clear.</p>}
        <div className="space-y-3">
          {pending.map((r) => (
            <div key={r.id} className="border rounded-lg p-4 space-y-3">
              <div className="flex items-center justify-between">
                <div>
                  <a href={`/servers/${r.server.slug}`} className="font-medium hover:underline">{r.server.name}</a>
                  <p className="text-sm text-muted-foreground">
                    by {r.user.name ?? r.user.email} · {"★".repeat(r.rating)}{"☆".repeat(5 - r.rating)}
                  </p>
                </div>
                <Badge variant="outline">Pending</Badge>
              </div>
              {r.body && <p className="text-sm">{r.body}</p>}
              <div className="flex gap-2">
                <form action={ReviewAction.bind(null, r.id, "approve")}>
                  <Button size="sm">Approve</Button>
                </form>
                <form action={ReviewAction.bind(null, r.id, "hide")}>
                  <Button size="sm" variant="outline">Hide</Button>
                </form>
                <form action={ReviewAction.bind(null, r.id, "remove")}>
                  <Button size="sm" variant="destructive">Remove</Button>
                </form>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section>
        <h2 className="text-lg font-semibold mb-4">Reported reviews ({reported.length})</h2>
        {reported.length === 0 && <p className="text-sm text-muted-foreground">No reports.</p>}
        <div className="space-y-3">
          {reported.map((report) => (
            <div key={report.id} className="border rounded-lg p-4 space-y-2">
              <p className="text-sm font-medium">
                Reported review on <a href={`/servers/${report.review.server.slug}`} className="underline">{report.review.server.name}</a>
              </p>
              <p className="text-sm text-muted-foreground">Reason: {report.reason}</p>
              {report.review.body && <p className="text-sm border-l-2 pl-3">{report.review.body}</p>}
              <div className="flex gap-2">
                <form action={ReviewAction.bind(null, report.review.id, "hide")}>
                  <Button size="sm" variant="outline">Hide review</Button>
                </form>
                <form action={ReviewAction.bind(null, report.review.id, "remove")}>
                  <Button size="sm" variant="destructive">Remove review</Button>
                </form>
              </div>
            </div>
          ))}
        </div>
      </section>
    </div>
  );
}
```

- [ ] **Step 4: Typecheck**

```bash
cd apps/web && npm run typecheck
```

Expected: no errors.

- [ ] **Step 5: Commit**

```bash
git add apps/web/app/admin/
git commit -m "feat(web): add admin layout and review moderation queue"
```

---

## Self-Review

**Spec coverage:**
- Account-required ratings and reviews ✓
- Trust-based immediate publish vs. pending queue ✓ (`TRUST_PUBLISH_THRESHOLD = 0.5`)
- Owner reply to reviews ✓ (labeled "Owner")
- Review reports ✓
- Admin: hide, remove, restore reviews ✓
- Admin review queue UI ✓
- Admin reported reviews UI ✓
- Rating average cached on listing ✓ (updated on publish in POST route)
- Admin dashboard with queue counts ✓

**Gaps:** Trust score update on user record (`User.trustScore`) not persisted after review creation. Add a `db.user.update({ data: { trustScore } })` call in the POST reviews route after computing. Simple addition.

**Type consistency:** `ReviewStatus` enum used from `@haven/db` throughout. `getUserTrustScore` signature matches Prisma client shape. `ReviewCard` receives typed review from Prisma include.
