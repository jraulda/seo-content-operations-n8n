# Case study: coordinating an SEO editorial pipeline

**Desarrollado por Raúl de Alba para la operación de ISEB.**

This project adapts an internal editorial coordination process into three generic n8n workflows. It demonstrates how article records can move between Google Sheets and Trello while editors retain responsibility for content, review and publication.

## The operational problem

An article can have a record in a master sheet, a destination editorial calendar, a writer log and a Trello card. Updating those records separately makes it harder to see what has been assigned and which destinations still need synchronization.

The design uses one article ID across those records and explicit synchronization flags in the master sheet. Its purpose is to coordinate editorial work; it does not generate articles, approve their quality or publish to a website.

## How the system works

```mermaid
flowchart TD
    M["Master article control"] --> P["Prepare ID and synchronization"]
    P --> C["Destination calendar"]
    P --> W["Writer log"]
    C --> A["Assign or recover Trello card"]
    W --> A
    A --> H["Human writing, review and publication"]
    H --> F["Close published article records"]
    F --> M
```

The two inputs to assignment represent a readiness condition: both calendar and writer-log flags must be `Synced`. They are separate manual workflow runs, not a cross-workflow event trigger.

| Public workflow | Responsibility | Control |
| --- | --- | --- |
| [Prepare and synchronize](../workflows/prepare-and-sync-articles.json) | Validate configured accounts, preserve or generate article IDs, and route calendar and writer-log updates. | Requires an active account, required fields and a valid planned date; rejects duplicate master IDs. |
| [Assign to Trello](../workflows/assign-articles-to-trello.json) | Find an existing card by its control ID or create a card, then record assignment. | Requires both synchronization flags, delivery details and no card ID already recorded in the master. |
| [Close published articles](../workflows/close-published-articles.json) | Move a linked card to Published and synchronize the destinations marked pending. | Requires `Published`, a URL, a publication date and at least one `Pending` or `Error` synchronization flag. |

Agency calendars use monthly tabs and account sections; direct calendars use the configured destination tab. Account configuration determines the route.

## One fictional article

This walkthrough uses the existing [article](../examples/article-control.json) and [account configuration](../examples/account-config.json) fixtures. It describes expected records, not a live execution or a client result.

| Step | Example state |
| --- | --- |
| Queue | Example Store; “How to choose a reusable bottle”; planned date `2026-10-27`; status `Ready to assign`; both sync flags `Pending`. |
| Prepare | With no prior IDs, generate `SEO-2026-10-EXAMPLESTORE-01` and route the agency calendar to `BLOG POSTS - OCT26`. |
| Confirm synchronization | Destination writes are followed by master confirmations. Assignment becomes eligible when both flags read `Synced`. |
| Assign | Search Trello using the article control ID; reuse a matching open card or create one, then record its ID in the master. |
| Publish manually | An editor publishes the article and records `Published`, a fictional URL such as `https://example.com/guides/reusable-bottle`, and `2026-10-30` as the actual publication date. |
| Close | Mark destinations requiring the publication update as `Pending` or `Error`, then run closure. Leaving both flags as `Synced` skips the record. |

Writing, editorial review, website publication and marking the publication updates pending remain outside the three exported workflows.

## What was verified

On December 5, 2026, local checks parsed all three exports, validated their graph references and compiled seven Code nodes. Synthetic rows confirmed ID generation and agency routing, assignment readiness and existing-card exclusion, and closure requirements for URL and pending synchronization flags. No external service was called.

| Evidence | Scope |
| --- | --- |
| Private process | The owner's ISEB editorial process is the source of this adaptation. |
| Public examples | Fictional data; the checks above exercise selected code paths. |
| Live integration | This public configuration has not been run against Google Sheets and Trello. Credentials, permissions and mappings must be configured and verified locally. |
| Business impact | No measured hours saved, traffic increase, revenue or conversion improvement is claimed. |

## Tradeoffs

Separate destination writes are not a transaction. A failure can leave only some records synchronized, so operators must inspect the master flags and downstream records before retrying. Card search supports recovery but is not a guarantee against concurrent duplicate creation.

Before an ID exists, preparation matches the master row by topic; topics must be unique within the input it reads. Agency batches must share one destination spreadsheet and monthly tab. The public package contains three exports and does not automate every step of the private editorial process.

See the [setup instructions and data contract](../README.md) before importing.
