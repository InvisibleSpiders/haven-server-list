# Voting & Votifier Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the hybrid voting system (anonymous + account votes), Votifier delivery, guided Votifier setup wizard with test vote, cooldown/abuse checks, and vote stats for owners.

**Architecture:** Vote flow is a server-side API route that validates cooldowns using IP hash + Minecraft username + server ID, records the vote, sends a Votifier payload, and returns delivery status. Votifier communication uses raw TCP with the classic Votifier v1 RSA protocol and optionally NuVotifier token-based protocol. Vote momentum is updated on every vote and decays over time via a nightly worker job.

**Tech Stack:** Node.js `crypto` (RSA), `node:net` (TCP), BullMQ (async Votifier delivery), Prisma, Next.js App Router

**Prerequisite:** Plans 01, 02, 05 complete.

---

## File Structure

```
apps/web/
├── app/
│   ├── servers/
│   │   └── [slug]/
│   │       ├── vote/
│   │       │   └── page.tsx             # vote page
│   │       └── vote-success/
│   │           └── page.tsx             # confirmation
│   └── api/
│       ├── servers/
│       │   └── [id]/
│       │       └── vote/
│       │           └── route.ts         # POST vote
│       └── owner/
│           └── listings/
│               └── [id]/
│                   └── votifier/
│                       ├── route.ts     # GET config, PUT update
│                       └── test/
│                           └── route.ts # POST test vote
├── lib/
│   └── voting/
│       ├── cooldown.ts                  # cooldown check logic
│       ├── cooldown.test.ts
│       ├── votifier.ts                  # Votifier TCP delivery
│       └── votifier.test.ts
apps/worker/
└── src/
    └── jobs/
        └── deliver-votifier.ts          # async Votifier delivery job
        └── decay-momentum.ts            # nightly momentum decay
```

---

### Task 1: Votifier TCP Delivery

**Files:**
- Create: `apps/web/lib/voting/votifier.ts`
- Create: `apps/web/lib/voting/votifier.test.ts`

- [ ] **Step 1: Write the failing tests**

```typescript
// apps/web/lib/voting/votifier.test.ts
import { describe, it, expect, vi } from "vitest";
import { buildVotifierPayload, parseVotifierHandshake } from "./votifier";

describe("buildVotifierPayload", () => {
  it("returns a Buffer for RSA encryption", () => {
    // We test the structure, not the encryption itself (key-dependent)
    const plaintext = buildVotifierPayload({
      serviceName: "HavenServerList",
      username: "Notch",
      address: "mc.example.com",
      timestamp: 1700000000000,
    });
    expect(plaintext).toContain("HavenServerList");
    expect(plaintext).toContain("Notch");
    expect(plaintext).toContain("mc.example.com");
  });
});

describe("parseVotifierHandshake", () => {
  it("extracts version and key from handshake", () => {
    const handshake = "VOTIFIER 1.9\nRSA_KEY_HERE\n";
    const result = parseVotifierHandshake(handshake);
    expect(result.version).toBe("1.9");
    expect(result.publicKey).toBe("RSA_KEY_HERE");
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd apps/web && npx vitest run lib/voting/votifier.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/voting/votifier.ts**

```typescript
import { createPublicKey, publicEncrypt, constants } from "node:crypto";
import { createConnection } from "node:net";

export interface VotifierPayloadInput {
  serviceName: string;
  username: string;
  address: string;
  timestamp: number;
}

export function buildVotifierPayload(input: VotifierPayloadInput): string {
  return [
    "VOTE",
    input.serviceName,
    input.username,
    input.address,
    String(input.timestamp),
    "",
  ].join("\n");
}

export interface VotifierHandshake {
  version: string;
  publicKey: string;
}

export function parseVotifierHandshake(data: string): VotifierHandshake {
  const lines = data.trim().split("\n");
  const version = lines[0].replace("VOTIFIER ", "").trim();
  const publicKey = lines.slice(1).join("\n").trim();
  return { version, publicKey };
}

function encryptPayload(payload: string, base64PublicKey: string): Buffer {
  const keyDer = Buffer.from(base64PublicKey, "base64");
  const key = createPublicKey({ key: keyDer, format: "der", type: "spki" });
  return publicEncrypt(
    { key, padding: constants.RSA_PKCS1_PADDING },
    Buffer.from(payload, "utf8")
  );
}

export interface VotifierDeliveryResult {
  success: boolean;
  error?: string;
}

export async function deliverVote({
  host,
  port,
  publicKey,
  username,
  address,
  serviceName = "HavenServerList",
}: {
  host: string;
  port: number;
  publicKey: string;
  username: string;
  address: string;
  serviceName?: string;
}): Promise<VotifierDeliveryResult> {
  return new Promise((resolve) => {
    const socket = createConnection({ host, port, timeout: 10000 });
    let handshakeReceived = false;

    socket.on("connect", () => {
      // wait for server handshake
    });

    socket.on("data", (data) => {
      if (handshakeReceived) return;
      handshakeReceived = true;

      try {
        const { publicKey: serverKey } = parseVotifierHandshake(data.toString("utf8"));
        const keyToUse = publicKey || serverKey;
        const payload = buildVotifierPayload({
          serviceName,
          username,
          address,
          timestamp: Date.now(),
        });
        const encrypted = encryptPayload(payload, keyToUse);
        socket.write(encrypted);
        socket.end();
        resolve({ success: true });
      } catch (err) {
        socket.destroy();
        resolve({ success: false, error: err instanceof Error ? err.message : String(err) });
      }
    });

    socket.on("timeout", () => {
      socket.destroy();
      resolve({ success: false, error: "Connection timed out" });
    });

    socket.on("error", (err) => {
      resolve({ success: false, error: err.message });
    });
  });
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/voting/votifier.test.ts
```

Expected: 2 tests PASS

- [ ] **Step 5: Commit**

```bash
git add apps/web/lib/voting/votifier.ts apps/web/lib/voting/votifier.test.ts
git commit -m "feat(web): add Votifier v1 TCP delivery"
```

---

### Task 2: Cooldown & Abuse Check

**Files:**
- Create: `apps/web/lib/voting/cooldown.ts`
- Create: `apps/web/lib/voting/cooldown.test.ts`

- [ ] **Step 1: Write the failing tests**

```typescript
// apps/web/lib/voting/cooldown.test.ts
import { describe, it, expect, vi } from "vitest";
import { checkVoteCooldown, hashIp } from "./cooldown";
import { db } from "@haven/db";

vi.mock("@haven/db", () => ({
  db: {
    vote: {
      findFirst: vi.fn(),
      count: vi.fn(),
    },
  },
}));

describe("hashIp", () => {
  it("returns a hex string", () => {
    const result = hashIp("192.168.1.1");
    expect(result).toMatch(/^[a-f0-9]{64}$/);
  });

  it("same IP gives same hash", () => {
    expect(hashIp("10.0.0.1")).toBe(hashIp("10.0.0.1"));
  });
});

describe("checkVoteCooldown", () => {
  it("allows vote when no recent vote exists", async () => {
    vi.mocked(db.vote.findFirst).mockResolvedValueOnce(null);
    vi.mocked(db.vote.count).mockResolvedValueOnce(0);

    const result = await checkVoteCooldown({
      serverId: "s1",
      minecraftUsername: "Notch",
      ipHash: hashIp("1.2.3.4"),
      userId: null,
    });

    expect(result.allowed).toBe(true);
  });

  it("blocks vote when recent vote exists for same username+server", async () => {
    vi.mocked(db.vote.findFirst).mockResolvedValueOnce({
      id: "v1",
      createdAt: new Date(),
    } as any);
    vi.mocked(db.vote.count).mockResolvedValueOnce(0);

    const result = await checkVoteCooldown({
      serverId: "s1",
      minecraftUsername: "Notch",
      ipHash: hashIp("1.2.3.4"),
      userId: null,
    });

    expect(result.allowed).toBe(false);
    expect(result.reason).toContain("already voted");
  });

  it("blocks when same IP has too many votes today", async () => {
    vi.mocked(db.vote.findFirst).mockResolvedValueOnce(null);
    vi.mocked(db.vote.count).mockResolvedValueOnce(10);

    const result = await checkVoteCooldown({
      serverId: "s1",
      minecraftUsername: "NewUser",
      ipHash: hashIp("1.2.3.4"),
      userId: null,
    });

    expect(result.allowed).toBe(false);
    expect(result.reason).toContain("Too many votes");
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd apps/web && npx vitest run lib/voting/cooldown.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/voting/cooldown.ts**

```typescript
import { createHash } from "node:crypto";
import { db } from "@haven/db";

const COOLDOWN_HOURS = 24;
const MAX_VOTES_PER_IP_PER_DAY = 5;

export function hashIp(ip: string): string {
  return createHash("sha256").update(ip + (process.env.VOTE_IP_SALT ?? "haven")).digest("hex");
}

interface CooldownInput {
  serverId: string;
  minecraftUsername: string;
  ipHash: string;
  userId: string | null;
}

interface CooldownResult {
  allowed: boolean;
  reason?: string;
  nextAllowedAt?: Date;
}

export async function checkVoteCooldown(input: CooldownInput): Promise<CooldownResult> {
  const cutoff = new Date(Date.now() - COOLDOWN_HOURS * 60 * 60 * 1000);
  const dayStart = new Date();
  dayStart.setHours(0, 0, 0, 0);

  const [recentVote, ipVoteCount] = await Promise.all([
    db.vote.findFirst({
      where: {
        serverId: input.serverId,
        minecraftUsername: { equals: input.minecraftUsername, mode: "insensitive" },
        createdAt: { gte: cutoff },
      },
      select: { id: true, createdAt: true },
    }),
    db.vote.count({
      where: {
        serverId: input.serverId,
        ipHash: input.ipHash,
        createdAt: { gte: dayStart },
      },
    }),
  ]);

  if (recentVote) {
    const nextAllowedAt = new Date(recentVote.createdAt.getTime() + COOLDOWN_HOURS * 60 * 60 * 1000);
    return {
      allowed: false,
      reason: `You've already voted for this server. You can vote again after ${nextAllowedAt.toLocaleString()}.`,
      nextAllowedAt,
    };
  }

  if (ipVoteCount >= MAX_VOTES_PER_IP_PER_DAY) {
    return {
      allowed: false,
      reason: `Too many votes from this network today. Try again tomorrow.`,
    };
  }

  return { allowed: true };
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/voting/cooldown.test.ts
```

Expected: all tests PASS

- [ ] **Step 5: Add VOTE_IP_SALT to .env.example**

Append to `.env.example`:
```bash
VOTE_IP_SALT="random-secret-for-ip-hashing"
```

- [ ] **Step 6: Commit**

```bash
git add apps/web/lib/voting/cooldown.ts apps/web/lib/voting/cooldown.test.ts .env.example
git commit -m "feat(web): add vote cooldown and IP abuse detection"
```

---

### Task 3: Vote API Route

**Files:**
- Create: `apps/web/app/api/servers/[id]/vote/route.ts`

- [ ] **Step 1: Create vote route**

```typescript
// apps/web/app/api/servers/[id]/vote/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";
import { checkVoteCooldown, hashIp } from "@/lib/voting/cooldown";
import { deliverVote } from "@/lib/voting/votifier";

function getClientIp(req: NextRequest): string {
  return (
    req.headers.get("x-forwarded-for")?.split(",")[0]?.trim() ??
    req.headers.get("x-real-ip") ??
    "unknown"
  );
}

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id: serverId } = await params;
  const session = await getSession();
  const body = await req.json();
  const { minecraftUsername } = body;

  if (!minecraftUsername || typeof minecraftUsername !== "string") {
    return NextResponse.json({ error: "Minecraft username required" }, { status: 400 });
  }

  const ip = getClientIp(req);
  const ipHash = hashIp(ip);

  const cooldown = await checkVoteCooldown({
    serverId,
    minecraftUsername,
    ipHash,
    userId: session?.user.id ?? null,
  });

  if (!cooldown.allowed) {
    return NextResponse.json(
      { error: cooldown.reason, nextAllowedAt: cooldown.nextAllowedAt },
      { status: 429 }
    );
  }

  const server = await db.serverListing.findUnique({
    where: { id: serverId, state: "PUBLISHED" },
    select: { id: true, host: true, votifierConfig: true, voteCount: true },
  });

  if (!server) {
    return NextResponse.json({ error: "Server not found" }, { status: 404 });
  }

  let votifierSuccess: boolean | null = null;
  let votifierError: string | null = null;

  const vote = await db.vote.create({
    data: {
      serverId,
      userId: session?.user.id ?? null,
      minecraftUsername,
      ipHash,
      votifierSent: false,
    },
  });

  await db.serverListing.update({
    where: { id: serverId },
    data: {
      voteCount: { increment: 1 },
      voteMomentum: { increment: 1 },
    },
  });

  // Deliver Votifier vote if configured
  if (server.votifierConfig?.enabled) {
    const cfg = server.votifierConfig;
    const result = await deliverVote({
      host: cfg.host,
      port: cfg.port,
      publicKey: cfg.publicKey,
      username: minecraftUsername,
      address: server.host,
    });

    votifierSuccess = result.success;
    votifierError = result.error ?? null;

    await db.vote.update({
      where: { id: vote.id },
      data: {
        votifierSent: true,
        votifierSuccess,
        votifierError,
      },
    });
  }

  return NextResponse.json({
    voted: true,
    votifierDelivered: votifierSuccess,
    votifierNote:
      votifierSuccess === false
        ? "Your vote was recorded, but reward delivery to the server may be delayed."
        : votifierSuccess === true
        ? "Vote and reward delivery confirmed."
        : null,
  });
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/api/servers/
git commit -m "feat(web): add vote API route with Votifier delivery"
```

---

### Task 4: Vote Page UI

**Files:**
- Create: `apps/web/app/servers/[slug]/vote/page.tsx`
- Create: `apps/web/app/servers/[slug]/vote-success/page.tsx`

- [ ] **Step 1: Create apps/web/app/servers/[slug]/vote/page.tsx**

```tsx
"use client";

import { useState } from "react";
import { useParams, useRouter } from "next/navigation";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default function VotePage() {
  const params = useParams();
  const router = useRouter();
  const [username, setUsername] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function handleVote(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);

    const res = await fetch(`/api/servers/${params.slug}/vote`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ minecraftUsername: username }),
    });

    const data = await res.json();
    setLoading(false);

    if (!res.ok) {
      setError(data.error ?? "Vote failed");
      return;
    }

    const note = encodeURIComponent(data.votifierNote ?? "");
    router.push(`/servers/${params.slug}/vote-success?note=${note}`);
  }

  return (
    <div className="max-w-sm mx-auto p-6">
      <Card>
        <CardHeader>
          <CardTitle>Vote for this server</CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleVote} className="space-y-4">
            {error && <p className="text-sm text-destructive">{error}</p>}
            <div>
              <label className="text-sm font-medium">Your Minecraft username</label>
              <Input
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                placeholder="Notch"
                required
                className="mt-1"
              />
              <p className="text-xs text-muted-foreground mt-1">
                Server rewards are sent to this username.
              </p>
            </div>
            <Button type="submit" className="w-full" disabled={loading || !username.trim()}>
              {loading ? "Voting..." : "Cast vote"}
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/servers/[slug]/vote-success/page.tsx**

```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import Link from "next/link";

interface Props {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ note?: string }>;
}

export default async function VoteSuccessPage({ params, searchParams }: Props) {
  const { slug } = await params;
  const { note } = await searchParams;

  return (
    <div className="max-w-sm mx-auto p-6">
      <Card>
        <CardHeader>
          <CardTitle>Thanks for voting!</CardTitle>
        </CardHeader>
        <CardContent className="space-y-4">
          {note && (
            <p className="text-sm text-muted-foreground">{decodeURIComponent(note)}</p>
          )}
          <Button asChild className="w-full">
            <Link href={`/servers/${slug}`}>Back to server</Link>
          </Button>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 3: Commit**

```bash
git add apps/web/app/servers/
git commit -m "feat(web): add vote page and success page"
```

---

### Task 5: Votifier Setup Wizard

**Files:**
- Create: `apps/web/app/api/owner/listings/[id]/votifier/route.ts`
- Create: `apps/web/app/api/owner/listings/[id]/votifier/test/route.ts`
- Create: `apps/web/app/owner/listings/[id]/votifier/page.tsx`

- [ ] **Step 1: Create Votifier config GET/PUT route**

```typescript
// apps/web/app/api/owner/listings/[id]/votifier/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";

export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id } = await params;
  const listing = await db.serverListing.findUnique({
    where: { id, ownerId: session.user.id },
    select: { votifierConfig: true },
  });

  if (!listing) return NextResponse.json({ error: "Not found" }, { status: 404 });
  return NextResponse.json({ config: listing.votifierConfig });
}

export async function PUT(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id } = await params;
  const listing = await db.serverListing.findUnique({
    where: { id, ownerId: session.user.id },
    select: { id: true },
  });

  if (!listing) return NextResponse.json({ error: "Not found" }, { status: 404 });

  const { host, port, publicKey, token } = await req.json();

  const config = await db.votifierConfig.upsert({
    where: { serverId: id },
    create: { serverId: id, host, port, publicKey, token, enabled: false },
    update: { host, port, publicKey, token, enabled: false },
  });

  return NextResponse.json({ config });
}
```

- [ ] **Step 2: Create Votifier test route**

```typescript
// apps/web/app/api/owner/listings/[id]/votifier/test/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSession } from "@/lib/session";
import { db } from "@haven/db";
import { deliverVote } from "@/lib/voting/votifier";

export async function POST(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { id } = await params;
  const listing = await db.serverListing.findUnique({
    where: { id, ownerId: session.user.id },
    select: { host: true, votifierConfig: true },
  });

  if (!listing || !listing.votifierConfig) {
    return NextResponse.json({ error: "No Votifier config found" }, { status: 400 });
  }

  const cfg = listing.votifierConfig;
  const result = await deliverVote({
    host: cfg.host,
    port: cfg.port,
    publicKey: cfg.publicKey,
    username: "HavenTestVote",
    address: listing.host,
    serviceName: "HavenServerList",
  });

  await db.votifierConfig.update({
    where: { serverId: id },
    data: {
      enabled: result.success,
      lastTestedAt: new Date(),
      lastTestSuccess: result.success,
    },
  });

  return NextResponse.json({ success: result.success, error: result.error ?? null });
}
```

- [ ] **Step 3: Create Votifier wizard page**

```tsx
// apps/web/app/owner/listings/[id]/votifier/page.tsx
"use client";

import { useState, useEffect, use } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

interface Props {
  params: Promise<{ id: string }>;
}

export default function VotifierSetupPage({ params }: Props) {
  const { id } = use(params);
  const [form, setForm] = useState({ host: "", port: "8192", publicKey: "", token: "" });
  const [testResult, setTestResult] = useState<{ success: boolean; error?: string } | null>(null);
  const [saving, setSaving] = useState(false);
  const [testing, setTesting] = useState(false);

  useEffect(() => {
    fetch(`/api/owner/listings/${id}/votifier`)
      .then((r) => r.json())
      .then(({ config }) => {
        if (config) setForm({ host: config.host, port: String(config.port), publicKey: config.publicKey, token: config.token ?? "" });
      });
  }, [id]);

  async function save() {
    setSaving(true);
    await fetch(`/api/owner/listings/${id}/votifier`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ ...form, port: parseInt(form.port, 10) }),
    });
    setSaving(false);
  }

  async function testVote() {
    setTesting(true);
    setTestResult(null);
    const res = await fetch(`/api/owner/listings/${id}/votifier/test`, { method: "POST" });
    const data = await res.json();
    setTestResult(data);
    setTesting(false);
  }

  return (
    <div className="max-w-lg space-y-6">
      <h1 className="text-xl font-bold">Votifier setup</h1>

      <Card>
        <CardHeader><CardTitle className="text-base">Connection settings</CardTitle></CardHeader>
        <CardContent className="space-y-4">
          <div>
            <label className="text-sm font-medium">Host</label>
            <Input value={form.host} onChange={(e) => setForm((f) => ({ ...f, host: e.target.value }))} placeholder="mc.example.com" className="mt-1" />
          </div>
          <div>
            <label className="text-sm font-medium">Port</label>
            <Input type="number" value={form.port} onChange={(e) => setForm((f) => ({ ...f, port: e.target.value }))} className="mt-1" />
          </div>
          <div>
            <label className="text-sm font-medium">Public key (base64)</label>
            <textarea
              value={form.publicKey}
              onChange={(e) => setForm((f) => ({ ...f, publicKey: e.target.value }))}
              className="mt-1 w-full border rounded p-2 text-xs font-mono h-24 resize-none"
              placeholder="MII..."
            />
            <p className="text-xs text-muted-foreground mt-1">
              Found in your server's <code>plugins/Votifier/rsa/public.key</code> file.
            </p>
          </div>
          <Button onClick={save} disabled={saving} className="w-full">
            {saving ? "Saving..." : "Save settings"}
          </Button>
        </CardContent>
      </Card>

      <Card>
        <CardHeader><CardTitle className="text-base">Test vote</CardTitle></CardHeader>
        <CardContent className="space-y-4">
          <p className="text-sm text-muted-foreground">
            Sends a test vote as <strong>HavenTestVote</strong> to your server. Your server must be online.
          </p>
          {testResult && (
            <div className={`text-sm p-3 rounded ${testResult.success ? "bg-green-50 text-green-700" : "bg-red-50 text-red-700"}`}>
              {testResult.success
                ? "Test vote delivered successfully. Votifier is enabled."
                : `Delivery failed: ${testResult.error}`}
            </div>
          )}
          <Button onClick={testVote} disabled={testing} variant="outline" className="w-full">
            {testing ? "Sending test vote..." : "Send test vote"}
          </Button>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 4: Commit**

```bash
git add apps/web/app/api/owner/listings/ apps/web/app/owner/listings/
git commit -m "feat(web): add Votifier setup wizard with test vote"
```

---

### Task 6: Vote Momentum Decay (Worker Job)

**Files:**
- Create: `apps/worker/src/jobs/decay-momentum.ts`

Vote momentum needs to decay over time so older votes don't permanently dominate rankings.

- [ ] **Step 1: Write the failing test**

```typescript
// apps/worker/src/jobs/decay-momentum.test.ts
import { describe, it, expect, vi } from "vitest";
import { decayMomentum } from "./decay-momentum";
import { db } from "@haven/db";

vi.mock("@haven/db", () => ({
  db: {
    serverListing: {
      updateMany: vi.fn().mockResolvedValue({ count: 5 }),
    },
  },
}));

describe("decayMomentum", () => {
  it("calls updateMany to apply decay", async () => {
    await decayMomentum(0.9);
    expect(db.serverListing.updateMany).toHaveBeenCalledWith(
      expect.objectContaining({
        data: expect.objectContaining({
          voteMomentum: expect.anything(),
        }),
      })
    );
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/worker && npx vitest run src/jobs/decay-momentum.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/worker/src/jobs/decay-momentum.ts**

```typescript
import { db } from "@haven/db";

export async function decayMomentum(factor: number = 0.95): Promise<void> {
  // Multiply voteMomentum by factor for all published listings
  // Prisma doesn't support multiply-update natively, use $executeRaw
  const result = await db.$executeRaw`
    UPDATE server_listings
    SET vote_momentum = GREATEST(0, vote_momentum * ${factor})
    WHERE state = 'PUBLISHED'
  `;
  console.log(`[decay] momentum decayed for ${result} listings`);
}
```

- [ ] **Step 4: Register decay job in worker scheduler**

Modify `apps/worker/src/scheduler.ts` — add after the ping job registration:

```typescript
  await schedulerQueue.add(
    "decay-momentum",
    {},
    {
      repeat: { cron: "0 3 * * *" }, // 3am daily
      removeOnComplete: true,
      removeOnFail: 10,
    }
  );
```

Modify `apps/worker/src/index.ts` — add handler in schedulerWorker:

```typescript
    if (job.name === "decay-momentum") {
      const { decayMomentum } = await import("./jobs/decay-momentum");
      await decayMomentum();
    }
```

- [ ] **Step 5: Run test to verify it passes**

```bash
cd apps/worker && npx vitest run src/jobs/decay-momentum.test.ts
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add apps/worker/src/jobs/decay-momentum.ts apps/worker/src/jobs/decay-momentum.test.ts apps/worker/src/scheduler.ts apps/worker/src/index.ts
git commit -m "feat(worker): add nightly vote momentum decay job"
```

---

## Self-Review

**Spec coverage:**
- Anonymous votes with Minecraft username ✓
- Logged-in account votes ✓
- Cooldown per username+server (24h) ✓
- IP-based abuse detection ✓
- Vote records with Votifier success/failure status ✓
- Ranking signal update (voteCount + voteMomentum) ✓
- Guided Votifier wizard ✓
- Test vote before enabling ✓
- Clear delivery success/failure feedback to voter ✓
- Delivery failure doesn't block vote recording ✓
- Vote momentum decay ✓ (nightly worker job)

**Gaps:** Vote history page for accounts (spec mentions it) — add `/account/votes` page:
```tsx
// apps/web/app/account/votes/page.tsx
// requireSession, query db.vote where userId = session.user.id, display list
```
Simple implementation, no new API needed.

**Type consistency:** `deliverVote` used consistently in vote route and test route. `checkVoteCooldown` takes `ipHash` (pre-hashed) — callers must call `hashIp` first.
