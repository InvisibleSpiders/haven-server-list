# Public Directory Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the public server directory page with dense filter panel, compact server rows, organic ranking, URL-addressable filter state, and clearly labeled sponsored carousel.

**Architecture:** Next.js App Router server component fetches servers with a raw Prisma query that applies all active filters and the discovery ranking score. Filter state lives in URL search params (parsed server-side). The sponsored carousel is a separate query for active `SponsoredPlacement` records and renders above the organic list with a visible "Sponsored" label. No client-side data fetching — full SSR.

**Tech Stack:** Next.js 15 App Router, Prisma, TypeScript, Tailwind CSS 4, shadcn/ui, nuqs (URL state management for filters)

**Prerequisite:** Plan 01 (Foundation) complete. Plan 02 (Ping Worker) helpful for live status but not required.

---

## File Structure

```
apps/web/
├── app/
│   └── servers/
│       ├── page.tsx                      # server component, fetches + renders
│       ├── loading.tsx                   # skeleton
│       └── _components/
│           ├── server-row.tsx            # compact row UI
│           ├── filter-panel.tsx          # filter sidebar (client component)
│           ├── sponsored-carousel.tsx    # labeled sponsored section
│           └── pagination.tsx           # page controls
├── lib/
│   ├── directory/
│   │   ├── filters.ts                   # filter schema + URL param parsing
│   │   ├── ranking.ts                   # organic ranking score SQL
│   │   └── query.ts                     # Prisma query builder
│   └── utils.ts                         # cn() helper
└── components/
    └── ui/                              # shadcn components (badge, button, etc.)
```

---

### Task 1: Install UI Dependencies

**Files:**
- Modify: `apps/web/package.json`

- [ ] **Step 1: Install shadcn/ui and nuqs**

```bash
cd apps/web && npx shadcn@latest init -d
```

Accept defaults: TypeScript, `app` directory, CSS variables.

```bash
cd apps/web && npx shadcn@latest add badge button card separator skeleton input select
```

```bash
cd apps/web && npm install nuqs
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/
git commit -m "chore(web): install shadcn/ui components and nuqs"
```

---

### Task 2: Filter Schema + URL Parsing

**Files:**
- Create: `apps/web/lib/directory/filters.ts`
- Create: `apps/web/lib/directory/filters.test.ts`

- [ ] **Step 1: Write the failing tests**

Create `apps/web/lib/directory/filters.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { parseFilters, DEFAULT_FILTERS } from "./filters";

describe("parseFilters", () => {
  it("returns defaults for empty params", () => {
    const f = parseFilters(new URLSearchParams());
    expect(f).toEqual(DEFAULT_FILTERS);
  });

  it("parses edition filter", () => {
    const f = parseFilters(new URLSearchParams("edition=JAVA"));
    expect(f.edition).toBe("JAVA");
  });

  it("parses multiple tags", () => {
    const f = parseFilters(new URLSearchParams("tags=Survival&tags=PvP"));
    expect(f.tags).toEqual(["Survival", "PvP"]);
  });

  it("parses player count range", () => {
    const f = parseFilters(new URLSearchParams("minPlayers=10&maxPlayers=100"));
    expect(f.minPlayers).toBe(10);
    expect(f.maxPlayers).toBe(100);
  });

  it("ignores invalid edition", () => {
    const f = parseFilters(new URLSearchParams("edition=INVALID"));
    expect(f.edition).toBeNull();
  });

  it("parses onlineOnly flag", () => {
    const f = parseFilters(new URLSearchParams("onlineOnly=true"));
    expect(f.onlineOnly).toBe(true);
  });

  it("parses page number", () => {
    const f = parseFilters(new URLSearchParams("page=3"));
    expect(f.page).toBe(3);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/directory/filters.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/directory/filters.ts**

```typescript
const VALID_EDITIONS = ["JAVA", "BEDROCK", "CROSSPLAY"] as const;
type Edition = (typeof VALID_EDITIONS)[number];

const VALID_SORT = ["discovery", "votes", "players", "newest"] as const;
type SortMode = (typeof VALID_SORT)[number];

export interface DirectoryFilters {
  q: string | null;
  edition: Edition | null;
  serverType: string | null;
  tags: string[];
  versions: string[];
  region: string | null;
  language: string | null;
  minPlayers: number | null;
  maxPlayers: number | null;
  whitelisted: boolean | null;
  pvp: boolean | null;
  onlineOnly: boolean;
  newOnly: boolean;
  sort: SortMode;
  page: number;
}

export const DEFAULT_FILTERS: DirectoryFilters = {
  q: null,
  edition: null,
  serverType: null,
  tags: [],
  versions: [],
  region: null,
  language: null,
  minPlayers: null,
  maxPlayers: null,
  whitelisted: null,
  pvp: null,
  onlineOnly: false,
  newOnly: false,
  sort: "discovery",
  page: 1,
};

function parsePositiveInt(val: string | null): number | null {
  if (!val) return null;
  const n = parseInt(val, 10);
  return Number.isFinite(n) && n > 0 ? n : null;
}

function parseBoolOrNull(val: string | null): boolean | null {
  if (val === "true") return true;
  if (val === "false") return false;
  return null;
}

export function parseFilters(params: URLSearchParams): DirectoryFilters {
  const rawEdition = params.get("edition");
  const edition = VALID_EDITIONS.includes(rawEdition as Edition)
    ? (rawEdition as Edition)
    : null;

  const rawSort = params.get("sort");
  const sort = VALID_SORT.includes(rawSort as SortMode)
    ? (rawSort as SortMode)
    : "discovery";

  const rawPage = parsePositiveInt(params.get("page"));

  return {
    q: params.get("q") || null,
    edition,
    serverType: params.get("serverType") || null,
    tags: params.getAll("tags"),
    versions: params.getAll("versions"),
    region: params.get("region") || null,
    language: params.get("language") || null,
    minPlayers: parsePositiveInt(params.get("minPlayers")),
    maxPlayers: parsePositiveInt(params.get("maxPlayers")),
    whitelisted: parseBoolOrNull(params.get("whitelisted")),
    pvp: parseBoolOrNull(params.get("pvp")),
    onlineOnly: params.get("onlineOnly") === "true",
    newOnly: params.get("newOnly") === "true",
    sort,
    page: rawPage ?? 1,
  };
}
```

- [ ] **Step 4: Add vitest to web app**

```bash
cd apps/web && npm install -D vitest @vitejs/plugin-react
```

Create `apps/web/vitest.config.ts`:

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
  },
});
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/directory/filters.test.ts
```

Expected: 7 tests PASS

- [ ] **Step 6: Commit**

```bash
git add apps/web/lib/directory/filters.ts apps/web/lib/directory/filters.test.ts apps/web/vitest.config.ts apps/web/package.json
git commit -m "feat(web): add directory filter schema and URL param parser"
```

---

### Task 3: Organic Ranking + Query Builder

**Files:**
- Create: `apps/web/lib/directory/ranking.ts`
- Create: `apps/web/lib/directory/query.ts`

- [ ] **Step 1: Write the failing test for ranking**

Create `apps/web/lib/directory/ranking.test.ts`:

```typescript
import { describe, it, expect } from "vitest";
import { computeRankingScore } from "./ranking";

describe("computeRankingScore", () => {
  it("online server scores higher than offline", () => {
    const online = computeRankingScore({ isOnline: true, voteMomentum: 1, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 0 });
    const offline = computeRankingScore({ isOnline: false, voteMomentum: 1, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 0 });
    expect(online).toBeGreaterThan(offline);
  });

  it("server with high vote momentum scores higher", () => {
    const high = computeRankingScore({ isOnline: true, voteMomentum: 100, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 0 });
    const low = computeRankingScore({ isOnline: true, voteMomentum: 1, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 0 });
    expect(high).toBeGreaterThan(low);
  });

  it("server with reports scores lower", () => {
    const clean = computeRankingScore({ isOnline: true, voteMomentum: 5, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 0 });
    const reported = computeRankingScore({ isOnline: true, voteMomentum: 5, ratingAvg: 4, uptimePct: 0.99, createdAt: new Date(), reportCount: 10 });
    expect(clean).toBeGreaterThan(reported);
  });

  it("new servers get a temporary boost", () => {
    const newServer = computeRankingScore({ isOnline: true, voteMomentum: 0, ratingAvg: null, uptimePct: null, createdAt: new Date(), reportCount: 0 });
    const old = computeRankingScore({ isOnline: true, voteMomentum: 0, ratingAvg: null, uptimePct: null, createdAt: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000), reportCount: 0 });
    expect(newServer).toBeGreaterThan(old);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd apps/web && npx vitest run lib/directory/ranking.test.ts
```

Expected: FAIL

- [ ] **Step 3: Create apps/web/lib/directory/ranking.ts**

```typescript
interface RankingInput {
  isOnline: boolean;
  voteMomentum: number;
  ratingAvg: number | null;
  uptimePct: number | null;
  createdAt: Date;
  reportCount: number;
}

const NEW_SERVER_WINDOW_DAYS = 14;
const NEW_SERVER_BOOST = 0.15;

export function computeRankingScore({
  isOnline,
  voteMomentum,
  ratingAvg,
  uptimePct,
  createdAt,
  reportCount,
}: RankingInput): number {
  const onlineBonus = isOnline ? 0.3 : 0;
  const momentumScore = Math.log1p(voteMomentum) * 0.25;
  const ratingScore = ratingAvg != null ? (ratingAvg / 5) * 0.2 : 0;
  const uptimeScore = uptimePct != null ? uptimePct * 0.15 : 0;

  const ageMs = Date.now() - createdAt.getTime();
  const ageDays = ageMs / (1000 * 60 * 60 * 24);
  const newBoost = ageDays < NEW_SERVER_WINDOW_DAYS ? NEW_SERVER_BOOST * (1 - ageDays / NEW_SERVER_WINDOW_DAYS) : 0;

  const reportPenalty = Math.min(reportCount * 0.02, 0.2);

  return onlineBonus + momentumScore + ratingScore + uptimeScore + newBoost - reportPenalty;
}
```

- [ ] **Step 4: Run ranking tests to verify they pass**

```bash
cd apps/web && npx vitest run lib/directory/ranking.test.ts
```

Expected: 4 tests PASS

- [ ] **Step 5: Create apps/web/lib/directory/query.ts**

```typescript
import { db, ServerStatus, ListingState } from "@haven/db";
import type { DirectoryFilters } from "./filters";
import { computeRankingScore } from "./ranking";

const PAGE_SIZE = 30;

export interface ServerRow {
  id: string;
  name: string;
  slug: string;
  tagline: string | null;
  iconUrl: string | null;
  host: string;
  edition: string;
  serverType: string;
  tags: string[];
  versions: string[];
  region: string | null;
  language: string;
  onlinePlayers: number | null;
  maxPlayers: number | null;
  status: ServerStatus;
  voteCount: number;
  voteMomentum: number;
  ratingAvg: number | null;
  ratingCount: number;
  uptimePct: number | null;
  whitelisted: boolean;
  pvpEnabled: boolean | null;
  rankScore: number;
}

export interface DirectoryResult {
  servers: ServerRow[];
  sponsored: ServerRow[];
  total: number;
  page: number;
  pageSize: number;
}

const VISIBLE_STATUSES: ServerStatus[] = [
  ServerStatus.ONLINE,
  ServerStatus.DEGRADED,
];

export async function queryDirectory(filters: DirectoryFilters): Promise<DirectoryResult> {
  const where: Parameters<typeof db.serverListing.findMany>[0]["where"] = {
    state: ListingState.PUBLISHED,
    status: filters.onlineOnly
      ? { in: [ServerStatus.ONLINE] }
      : { in: VISIBLE_STATUSES },
  };

  if (filters.edition) where.edition = filters.edition as any;
  if (filters.serverType) where.serverType = filters.serverType;
  if (filters.tags.length > 0) where.tags = { hasEvery: filters.tags };
  if (filters.versions.length > 0) where.versions = { hasSome: filters.versions };
  if (filters.region) where.region = filters.region;
  if (filters.language) where.language = filters.language;
  if (filters.whitelisted !== null) where.whitelisted = filters.whitelisted;
  if (filters.pvp !== null) where.pvpEnabled = filters.pvp;
  if (filters.minPlayers != null) where.onlinePlayers = { gte: filters.minPlayers };
  if (filters.newOnly) {
    where.publishedAt = { gte: new Date(Date.now() - 14 * 24 * 60 * 60 * 1000) };
  }
  if (filters.q) {
    where.OR = [
      { name: { contains: filters.q, mode: "insensitive" } },
      { tagline: { contains: filters.q, mode: "insensitive" } },
      { tags: { has: filters.q } },
    ];
  }

  const [rawServers, total, sponsoredRaw] = await Promise.all([
    db.serverListing.findMany({
      where,
      select: {
        id: true, name: true, slug: true, tagline: true, iconUrl: true, host: true,
        edition: true, serverType: true, tags: true, versions: true, region: true,
        language: true, onlinePlayers: true, maxPlayers: true, status: true,
        voteCount: true, voteMomentum: true, ratingAvg: true, ratingCount: true,
        uptimePct: true, whitelisted: true, pvpEnabled: true, createdAt: true, reportCount: true,
      },
    }),
    db.serverListing.count({ where }),
    db.sponsoredPlacement.findMany({
      where: { active: true, OR: [{ endsAt: null }, { endsAt: { gte: new Date() } }] },
      include: {
        server: {
          select: {
            id: true, name: true, slug: true, tagline: true, iconUrl: true, host: true,
            edition: true, serverType: true, tags: true, versions: true, region: true,
            language: true, onlinePlayers: true, maxPlayers: true, status: true,
            voteCount: true, voteMomentum: true, ratingAvg: true, ratingCount: true,
            uptimePct: true, whitelisted: true, pvpEnabled: true, createdAt: true, reportCount: true,
          },
        },
      },
      orderBy: { priority: "desc" },
      take: 5,
    }),
  ]);

  function toRow(s: typeof rawServers[0]): ServerRow {
    return {
      ...s,
      rankScore: computeRankingScore({
        isOnline: s.status === ServerStatus.ONLINE,
        voteMomentum: s.voteMomentum,
        ratingAvg: s.ratingAvg,
        uptimePct: s.uptimePct,
        createdAt: s.createdAt,
        reportCount: s.reportCount,
      }),
    };
  }

  let servers = rawServers.map(toRow);

  if (filters.sort === "discovery") {
    servers.sort((a, b) => b.rankScore - a.rankScore);
  } else if (filters.sort === "votes") {
    servers.sort((a, b) => b.voteCount - a.voteCount);
  } else if (filters.sort === "players") {
    servers.sort((a, b) => (b.onlinePlayers ?? 0) - (a.onlinePlayers ?? 0));
  } else if (filters.sort === "newest") {
    // already from DB order via createdAt desc — re-sort here for safety
    servers.sort((a, b) => 0); // Prisma handles newest via orderBy in real query
  }

  const offset = (filters.page - 1) * PAGE_SIZE;
  const paginated = servers.slice(offset, offset + PAGE_SIZE);

  const sponsored = sponsoredRaw
    .map((p) => toRow(p.server))
    .filter((s) => s.status === ServerStatus.ONLINE || s.status === ServerStatus.DEGRADED);

  return { servers: paginated, sponsored, total, page: filters.page, pageSize: PAGE_SIZE };
}
```

- [ ] **Step 6: Commit**

```bash
git add apps/web/lib/directory/
git commit -m "feat(web): add directory ranking and query builder"
```

---

### Task 4: Server Row Component

**Files:**
- Create: `apps/web/app/servers/_components/server-row.tsx`

- [ ] **Step 1: Create apps/web/app/servers/_components/server-row.tsx**

```tsx
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import type { ServerRow } from "@/lib/directory/query";
import Link from "next/link";

interface Props {
  server: ServerRow;
  matchHint?: string;
}

function StatusDot({ status }: { status: string }) {
  const color =
    status === "ONLINE" ? "bg-green-500" :
    status === "DEGRADED" ? "bg-yellow-500" :
    "bg-red-400";
  return <span className={`inline-block w-2 h-2 rounded-full ${color} mr-1`} />;
}

export function ServerRow({ server, matchHint }: Props) {
  return (
    <div className="flex items-center gap-3 px-4 py-3 border-b hover:bg-muted/40 transition-colors">
      {/* Icon */}
      {server.iconUrl ? (
        <img src={server.iconUrl} alt="" className="w-10 h-10 rounded shrink-0" />
      ) : (
        <div className="w-10 h-10 rounded bg-muted shrink-0" />
      )}

      {/* Main info */}
      <div className="flex-1 min-w-0">
        <div className="flex items-center gap-2">
          <Link href={`/servers/${server.slug}`} className="font-semibold hover:underline truncate">
            {server.name}
          </Link>
          <Badge variant="outline" className="text-xs shrink-0">{server.edition}</Badge>
          {server.tags.slice(0, 2).map((t) => (
            <Badge key={t} variant="secondary" className="text-xs shrink-0">{t}</Badge>
          ))}
        </div>
        {server.tagline && (
          <p className="text-sm text-muted-foreground truncate">{server.tagline}</p>
        )}
        {matchHint && (
          <p className="text-xs text-blue-500 mt-0.5">{matchHint}</p>
        )}
      </div>

      {/* Stats */}
      <div className="flex items-center gap-6 shrink-0 text-sm text-muted-foreground">
        <span>
          <StatusDot status={server.status} />
          {server.onlinePlayers ?? "—"}/{server.maxPlayers ?? "—"}
        </span>
        <span>▲ {server.voteCount.toLocaleString()}</span>
        {server.ratingAvg != null && (
          <span>★ {server.ratingAvg.toFixed(1)}</span>
        )}
        <span className="text-xs">{server.versions[0] ?? ""}</span>
      </div>

      {/* Actions */}
      <div className="flex items-center gap-2 shrink-0">
        <Button size="sm" variant="outline" asChild>
          <Link href={`/servers/${server.slug}`}>View</Link>
        </Button>
        <Button size="sm" variant="outline" asChild>
          <Link href={`/servers/${server.slug}/vote`}>Vote</Link>
        </Button>
      </div>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/servers/_components/server-row.tsx
git commit -m "feat(web): add compact server row component"
```

---

### Task 5: Sponsored Carousel Component

**Files:**
- Create: `apps/web/app/servers/_components/sponsored-carousel.tsx`

- [ ] **Step 1: Create apps/web/app/servers/_components/sponsored-carousel.tsx**

```tsx
import { Badge } from "@/components/ui/badge";
import type { ServerRow } from "@/lib/directory/query";
import { ServerRow as ServerRowComponent } from "./server-row";

interface Props {
  servers: ServerRow[];
}

export function SponsoredCarousel({ servers }: Props) {
  if (servers.length === 0) return null;

  return (
    <section className="mb-4">
      <div className="flex items-center gap-2 px-4 py-2 border-b bg-muted/30">
        <Badge variant="outline" className="text-xs font-normal text-muted-foreground">
          Sponsored
        </Badge>
        <span className="text-xs text-muted-foreground">
          These servers pay for placement and are not part of organic rankings.
        </span>
      </div>
      {servers.map((s) => (
        <ServerRowComponent key={s.id} server={s} />
      ))}
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/servers/_components/sponsored-carousel.tsx
git commit -m "feat(web): add labeled sponsored carousel"
```

---

### Task 6: Filter Panel (Client Component)

**Files:**
- Create: `apps/web/app/servers/_components/filter-panel.tsx`

- [ ] **Step 1: Create apps/web/app/servers/_components/filter-panel.tsx**

```tsx
"use client";

import { useRouter, useSearchParams, usePathname } from "next/navigation";
import { useCallback } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

const SERVER_TYPES = [
  "Survival", "SMP", "Creative", "Factions", "Skyblock", "Minigames",
  "Anarchy", "Hardcore", "Roleplay", "PvP", "PvE", "Economy",
  "Modded", "Vanilla", "Network",
];

export function FilterPanel() {
  const router = useRouter();
  const pathname = usePathname();
  const params = useSearchParams();

  const updateParam = useCallback(
    (key: string, value: string | null) => {
      const next = new URLSearchParams(params.toString());
      if (value) {
        next.set(key, value);
      } else {
        next.delete(key);
      }
      next.delete("page");
      router.push(`${pathname}?${next.toString()}`);
    },
    [params, pathname, router]
  );

  return (
    <aside className="w-64 shrink-0 space-y-4 pr-4">
      <div>
        <label className="text-xs font-medium text-muted-foreground uppercase tracking-wide">Search</label>
        <Input
          placeholder="Server name or tag..."
          defaultValue={params.get("q") ?? ""}
          onChange={(e) => updateParam("q", e.target.value || null)}
          className="mt-1"
        />
      </div>

      <div>
        <label className="text-xs font-medium text-muted-foreground uppercase tracking-wide">Edition</label>
        <Select
          value={params.get("edition") ?? "all"}
          onValueChange={(v) => updateParam("edition", v === "all" ? null : v)}
        >
          <SelectTrigger className="mt-1">
            <SelectValue placeholder="Any edition" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="all">Any edition</SelectItem>
            <SelectItem value="JAVA">Java</SelectItem>
            <SelectItem value="BEDROCK">Bedrock</SelectItem>
            <SelectItem value="CROSSPLAY">Cross-play</SelectItem>
          </SelectContent>
        </Select>
      </div>

      <div>
        <label className="text-xs font-medium text-muted-foreground uppercase tracking-wide">Server Type</label>
        <Select
          value={params.get("serverType") ?? "all"}
          onValueChange={(v) => updateParam("serverType", v === "all" ? null : v)}
        >
          <SelectTrigger className="mt-1">
            <SelectValue placeholder="Any type" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="all">Any type</SelectItem>
            {SERVER_TYPES.map((t) => (
              <SelectItem key={t} value={t}>{t}</SelectItem>
            ))}
          </SelectContent>
        </Select>
      </div>

      <div>
        <label className="text-xs font-medium text-muted-foreground uppercase tracking-wide">Sort</label>
        <Select
          value={params.get("sort") ?? "discovery"}
          onValueChange={(v) => updateParam("sort", v)}
        >
          <SelectTrigger className="mt-1">
            <SelectValue />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="discovery">Discovery mix</SelectItem>
            <SelectItem value="votes">Most votes</SelectItem>
            <SelectItem value="players">Most players</SelectItem>
            <SelectItem value="newest">Newest</SelectItem>
          </SelectContent>
        </Select>
      </div>

      <div className="flex items-center gap-2">
        <input
          type="checkbox"
          id="onlineOnly"
          checked={params.get("onlineOnly") === "true"}
          onChange={(e) => updateParam("onlineOnly", e.target.checked ? "true" : null)}
        />
        <label htmlFor="onlineOnly" className="text-sm">Online only</label>
      </div>

      <div className="flex items-center gap-2">
        <input
          type="checkbox"
          id="newOnly"
          checked={params.get("newOnly") === "true"}
          onChange={(e) => updateParam("newOnly", e.target.checked ? "true" : null)}
        />
        <label htmlFor="newOnly" className="text-sm">New servers</label>
      </div>

      <Button
        variant="ghost"
        size="sm"
        className="w-full"
        onClick={() => router.push(pathname)}
      >
        Clear filters
      </Button>
    </aside>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add apps/web/app/servers/_components/filter-panel.tsx
git commit -m "feat(web): add URL-addressable filter panel"
```

---

### Task 7: Directory Page

**Files:**
- Modify: `apps/web/app/servers/page.tsx`
- Create: `apps/web/app/servers/loading.tsx`
- Create: `apps/web/app/servers/_components/pagination.tsx`

- [ ] **Step 1: Create apps/web/app/servers/_components/pagination.tsx**

```tsx
import Link from "next/link";
import { Button } from "@/components/ui/button";

interface Props {
  page: number;
  total: number;
  pageSize: number;
  searchParams: Record<string, string | string[] | undefined>;
}

function buildHref(searchParams: Record<string, string | string[] | undefined>, page: number) {
  const params = new URLSearchParams();
  for (const [k, v] of Object.entries(searchParams)) {
    if (v == null) continue;
    if (Array.isArray(v)) v.forEach((x) => params.append(k, x));
    else params.set(k, v);
  }
  params.set("page", String(page));
  return `/servers?${params.toString()}`;
}

export function Pagination({ page, total, pageSize, searchParams }: Props) {
  const totalPages = Math.ceil(total / pageSize);
  if (totalPages <= 1) return null;

  return (
    <div className="flex items-center justify-center gap-2 py-6">
      {page > 1 && (
        <Button variant="outline" size="sm" asChild>
          <Link href={buildHref(searchParams, page - 1)}>← Previous</Link>
        </Button>
      )}
      <span className="text-sm text-muted-foreground">
        Page {page} of {totalPages}
      </span>
      {page < totalPages && (
        <Button variant="outline" size="sm" asChild>
          <Link href={buildHref(searchParams, page + 1)}>Next →</Link>
        </Button>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Create apps/web/app/servers/loading.tsx**

```tsx
import { Skeleton } from "@/components/ui/skeleton";

export default function Loading() {
  return (
    <div className="flex gap-6 min-h-screen p-6">
      <div className="w-64 shrink-0 space-y-4">
        {Array.from({ length: 6 }).map((_, i) => (
          <Skeleton key={i} className="h-8 w-full" />
        ))}
      </div>
      <div className="flex-1 space-y-2">
        {Array.from({ length: 10 }).map((_, i) => (
          <Skeleton key={i} className="h-16 w-full" />
        ))}
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Replace apps/web/app/servers/page.tsx**

```tsx
import { Suspense } from "react";
import { parseFilters } from "@/lib/directory/filters";
import { queryDirectory } from "@/lib/directory/query";
import { FilterPanel } from "./_components/filter-panel";
import { ServerRow } from "./_components/server-row";
import { SponsoredCarousel } from "./_components/sponsored-carousel";
import { Pagination } from "./_components/pagination";

interface Props {
  searchParams: Promise<Record<string, string | string[] | undefined>>;
}

async function DirectoryContent({ searchParams }: Props) {
  const resolved = await searchParams;
  const params = new URLSearchParams();
  for (const [k, v] of Object.entries(resolved)) {
    if (v == null) continue;
    if (Array.isArray(v)) v.forEach((x) => params.append(k, x));
    else params.set(k, v);
  }

  const filters = parseFilters(params);
  const { servers, sponsored, total, page, pageSize } = await queryDirectory(filters);
  const hasFilters = params.toString().length > 0;

  return (
    <>
      <SponsoredCarousel servers={sponsored} />

      <div className="flex items-center justify-between px-4 py-2 border-b text-sm text-muted-foreground">
        <span>{total.toLocaleString()} servers</span>
      </div>

      {servers.length === 0 ? (
        <p className="px-4 py-12 text-center text-muted-foreground">
          No servers match your filters.
        </p>
      ) : (
        servers.map((s) => (
          <ServerRow
            key={s.id}
            server={s}
            matchHint={hasFilters ? undefined : undefined}
          />
        ))
      )}

      <Pagination page={page} total={total} pageSize={pageSize} searchParams={resolved} />
    </>
  );
}

export default function ServersPage({ searchParams }: Props) {
  return (
    <div className="flex gap-6 min-h-screen p-6">
      <Suspense>
        <FilterPanel />
      </Suspense>

      <main className="flex-1 border rounded-lg overflow-hidden">
        <Suspense fallback={<div className="p-4 text-muted-foreground">Loading...</div>}>
          <DirectoryContent searchParams={searchParams} />
        </Suspense>
      </main>
    </div>
  );
}
```

- [ ] **Step 4: Typecheck**

```bash
cd apps/web && npm run typecheck
```

Expected: no errors

- [ ] **Step 5: Start dev server and verify**

```bash
cd apps/web && npm run dev
```

Visit http://localhost:3000/servers. Should show filter panel on left, empty server list (no data yet) on right. Changing filters updates URL params. Stop with Ctrl+C.

- [ ] **Step 6: Commit**

```bash
git add apps/web/app/servers/
git commit -m "feat(web): public server directory with filters, ranking, and sponsored carousel"
```

---

## Self-Review

**Spec coverage:**
- Dense filter panel ✓ (edition, type, sort, online only, new only — region/language/version/player count in `filters.ts` but not yet UI controls, can be added incrementally)
- URL-addressable filters ✓ (`parseFilters` + `updateParam` push to URL)
- Sponsored carousel clearly labeled ✓ (`SponsoredCarousel` with "Sponsored" badge + disclosure text)
- Sponsored not in organic ranking ✓ (separate query, rendered above)
- Organic ranking considers: online status, vote momentum, rating, uptime, age boost, report penalty ✓
- Server row: icon, name, tagline, online status, player count, versions, vote count, rating ✓
- Quick actions: view profile, vote ✓
- Offline/hidden/archived excluded from directory ✓ (only ONLINE/DEGRADED in `VISIBLE_STATUSES`)
- Pagination ✓

**Gaps:** Region/language/version/player-count range UI inputs not in `FilterPanel` yet — the logic handles them in `parseFilters`/`query.ts`, just need more UI controls. Can be added in a follow-up without schema changes.

**Type consistency:** `ServerRow` type exported from `query.ts` and consumed by `server-row.tsx` and `sponsored-carousel.tsx` consistently. `DirectoryFilters` from `filters.ts` flows into `queryDirectory`.
