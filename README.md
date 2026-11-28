# forge-contracts

The only thing shared between IMG Forge services. Types are generated per language with `buf generate`.
Services share this contract, never code or a database.

## Layout

| File | What it defines |
|---|---|
| `forge/common/v1/common.proto` | `EventMeta`, the header on every event |
| `forge/identity/v1/member.proto` | **Member**, `MemberSummary` (the cache shape), `Role`, `TokenClaims` |
| `forge/identity/v1/identity_service.proto` | Identity gRPC calls |
| `forge/identity/v1/events.proto` | `member.*` events |
| `forge/tracker/v1/task.proto` | Project, Task, Comment, enums |
| `forge/tracker/v1/tracker_service.proto` | Tracker gRPC calls |
| `forge/tracker/v1/events.proto` | `task.*` and `comment.added` events |
| `forge/review/v1/events.proto` | CI and agent review payloads and events |

## Who consumes the Member contract, and how

Four ways a service can depend on a Member:

- **Reference**: stores only `member_id`. No foreign key, because the member lives in another database.
- **Cache**: keeps a local `member_cache` table holding a `MemberSummary` (name, avatar, active flag).
- **Event**: subscribes to `member.*` events to keep that cache current.
- **gRPC**: calls Identity directly, only when it truly needs a live answer.

| Service | Reference | Cache | Event | gRPC to Identity | If Identity is down |
|---|---|---|---|---|---|
| **Tracker** | yes: `assignee_id`, `reviewer_id`, `author_id`, `lead_member_id`, handoff ids | yes: `member_cache` | `member.created`, `member.updated`, `member.deactivated` | `MemberExists` when assigning (skipped if the id is already in cache); `ListMemberSummaries` to fill the cache at first start | Keeps serving tasks with cached names. Assigning to someone not in the cache fails with a clear error. |
| **Chat** | yes: `author_id`, `member_id` on channel members and mentions | yes: `member_cache` | `member.created`, `member.updated`, `member.deactivated` | `ListMemberSummaries` at first start only | Messages, presence and DMs keep working with cached names and avatars. |
| **Analytics** (brownie) | yes: `actor_member_id`, `assignee_id` | yes: `member_cache` | `member.created`, `member.updated`, `member.deactivated` | none (optional `ListMemberSummaries` to backfill) | Unaffected. |
| **API gateway** | no | no | none | `GetSigningKeys` (cached, to verify tokens locally); login RPCs | Already-logged-in users keep working because tokens are verified locally. New logins fail. Names come from Tracker and Chat responses (their caches), not from Identity. |
| **AI / MCP / Agents** | yes: `member_id` on tokens, `bot_member_id` on runs | no | none | `GetSigningKeys` (cached); `CreateBotMember` at setup | Runs with cached keys. It reads names through Tracker, not Identity. |
| **Frontend** | no | no | no | no | Gets everything from the gateway. |

**Rule of thumb:** the service that *owns* Member is Identity. Tracker and Chat are the two required consumers (reference + cache + event). Analytics copies the same pattern. Everything else just verifies tokens.

## Rules for the cache

1. Apply an event only if `member.version` is **greater** than the cached version. This handles late or repeated events.
2. On `member.deactivated`, set `is_active = false`. Tracker also reassigns or flags that member's open tasks.
3. If an event arrives for a member the cache has never seen, insert it.
4. After downtime, call `ListMemberSummaries(updated_since_version = max version in cache)` to catch up.
5. Never put email or roles in a cache. Those stay in Identity (roles travel in the token).

## Event catalogue

Every event starts with `EventMeta` (`event_id`, `event_type`, `occurred_at`, `correlation_id`, `actor_member_id`, `project_id`, `task_id`, `schema_version`).

| Routing key | Published by | Consumed by |
|---|---|---|
| `member.created` | Identity | Tracker, Chat, Analytics |
| `member.updated` | Identity | Tracker, Chat, Analytics |
| `member.deactivated` | Identity | Tracker, Chat, Analytics |
| `task.created` | Tracker | AI (Triage), Analytics |
| `task.state_changed` | Tracker | Analytics, AI (Nudge) |
| `task.assignee_changed` | Tracker | Analytics, Chat |
| `task.handed_off` | Tracker | Chat, AI, Analytics |
| `task.submitted_for_review` | Tracker | AI, Analytics |
| `task.approved` | Tracker | Analytics, Chat |
| `comment.added` | Tracker | Chat (mentions), AI |
| `project.member_added` | Tracker | Chat |
| `project.member_removed` | Tracker | Chat |
| `review.ci_completed` | Tracker | Analytics |
| `review.agent_completed` | Tracker | Analytics |

## Rules for changing contracts

- Never change or reuse a field number. Add new fields with new numbers.
- Never rename a field that is already in use. Add a new one and retire the old.
- Run `buf lint` and `buf breaking --against '.git#branch=main'` before every merge.
- Bump `schema_version` in `EventMeta` only for a breaking payload change.
- Tag releases (`v0.1.0`) and have each service pin a tag.

## Changes in v0.1.0 after review

- Only `ROLE_ADMIN` is global. Mentor and Developer are per project (`ProjectRole`, stored in Tracker's `project_members`).
- The token carries `is_admin`, not a list of roles.
- `member.roles_changed` was removed.
- Added `project.member_added` and `project.member_removed`, and the Tracker calls to manage project members.
- Added `IssueTokenForMember` so the MCP service can act as a mentor.
- Every service that consumes events keeps a `processed_events` table, and every member cache keeps a `version`.
