# Content Sourcing — Dashboard PRD

**Status:** Draft · **Date:** 2026-06-05

---

## What & Why

A new campaign type where brands source UGC to post on **their own channels**. Creators submit a draft, ops selects the best ones, selected creators get a **fixed pay on selection** — no views, no live post required.

---

## Entry Point

Third option in the `+` dropdown on Campaigns home:

```
+ ▾
├── ↗ Create proposal
├── + Create campaign
└── ◈ Create content sourcing   ← NEW
```

Content sourcing campaigns appear in the same Active/Draft/Closed tabs with a `◈ content sourcing` badge. Card shows **Submissions** and **Selected** instead of views/posts.

---

## Creation Form

Same as normal campaign creation **except:**

| Remove | Add |
|---|---|
| Milestone section | **Fixed pay per creator** ₹ (required) |
| Budget slider | **Total budget** ₹ (required) |
| Product toggle | Budget calc hint: `Max N creators can be selected` |

Everything else (targeting, dates, brief, assets, hashtags, do's/don'ts) stays identical.

---

## Campaign Detail

Two tabs only — no Live posts, no Posts tab (creator's job ends at selection).

```
Overview  │  Submissions
```

**Overview** — total submissions, selected count + ₹ paid out, pending count, budget remaining.

**Submissions** — three sub-tabs:

```
Pending [N]  →  Selected [N]  →  Rejected [N]
```

---

## Ops Review Flow

```
Draft submitted by creator
        │
        ▼
Pending sub-tab
┌─────────────────────────────────┐
│  [Video]  @handle  · Xh ago    │
│  Caption #hashtags...           │
│  [View profile][Reject][Select] │
└─────────────────────────────────┘
        │
   ┌────┴────┐
   ▼         ▼
[Select]   [Reject]
   │           │
   │        Modal opens:
   │        "Revision note (optional)"
   │        With note → creator can resubmit
   │        No note  → final rejection
   │
   ▼
Card moves to Selected tab
Payout queued to creator wallet
Green notif bar: "✓ @handle selected — ₹X queued"
```

---

## Selected Tab

Each card shows **⬇ Download full-quality video** (original S3 file, not compressed).  
Bulk **⬇ Download all as ZIP** at top of tab. Ops sends to brand externally.

---

## Data Model (minimal additions)

| Field | Collection | Notes |
|---|---|---|
| `campaignType: "contentSourcing"` | campaigns | Discriminator |
| `fixedPayPerCreator` | campaigns | ₹ per selected creator |
| `draftAssetOriginal` | posts | Ref to full-res S3 upload |

Everything else reused: `posts.payoutStrategy: "fixed"`, `posts.postStatus: draftApproved/draftRejected`, `wallettransactions`.

---

## Open Questions

1. Does the app currently preserve full-res video in S3, or only compressed?
2. Can ops undo a selection? What happens to the wallet transaction?
3. Brand users — can they select, or ops only?
