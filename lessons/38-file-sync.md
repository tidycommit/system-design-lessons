# 38. Case study: file sync (Dropbox-style)

_Sent 2026-11-14_

## Does renaming a folder change every file?

1. Folder 8 is named Drafts. File 52, named plan.txt, records folder 8 as its parent. The displayed path is Drafts/plan.txt.
2. A teammate renames folder 8 to Final. The file still belongs to folder 8. Following the parent link now produces Final/plan.txt.
3. An offline editor uploads a change to file 52. Its old path is irrelevant as long as the file identity and expected content version still match.

## How it works

**The problem.** A user edits a 2 GB video project on a laptop, renames a folder on a phone, and works offline on a plane. Every device must converge on the same tree, uploads must resume after a dropped connection, and you should never store or send the same bytes twice. The naive design (upload the whole file on every save, last write wins on the server) wastes bandwidth and silently loses edits.

**The core split: metadata vs blocks.** Treat a file as an ordered list of content-addressed blocks. Block bytes go to a blob store keyed by their hash, and the metadata service stores only the tree: path, version, and the list of block hashes. A save becomes "hash the blocks locally, ask the server which hashes it lacks, upload only those, then commit the new block list." Unchanged blocks cost nothing, identical files across users dedupe for free, and an interrupted upload resumes at block granularity.

```mermaid
sequenceDiagram
  participant C as Client A
  participant M as Metadata service
  participant B as Block store
  participant D as Client B
  C->>C: chunk file, hash each block
  C->>M: which of [h1,h2,h3] are missing?
  M-->>C: h3
  C->>B: PUT h3
  C->>M: commit path v7 = [h1,h2,h3] (base v6)
  M-->>C: ok, journal cursor 9812
  D->>M: long-poll changes since cursor 9790
  M-->>D: path changed to v7
  D->>B: GET h3 (has h1,h2 cached)
```

**Sync is a journal, not a scan.** The metadata service keeps an append-only change log per namespace (a user's folder, or a shared folder). Each client stores a cursor and asks "what changed since 9790?" via long-poll or push. That turns sync into tailing a log instead of diffing millions of files, and it is the same idea as CDC from (lesson 33).

**Commits are compare-and-set.** The client commits "v7, based on v6." If the server is already at v7 from another device, the commit fails and the client must handle the conflict. File sync systems usually don't merge binary files; they keep both and write a "conflicted copy." That is a product decision as much as a technical one.

**Real-world example.** Dropbox's public API defines its content_hash as SHA-256 over 4 MB blocks, which shows the block model directly. In 2016 Dropbox announced Magic Pocket, its in-house block storage system, after moving the large majority of user data off Amazon S3. Metadata and blocks scale very differently: metadata is small, hot, and transactional, while blocks are huge, immutable, and cold. In 2020 Dropbox wrote about rewriting its desktop sync engine ("Nucleus") in Rust, mainly to make the client-side state model testable. The hard bugs were in reconciling local, remote, and synced state, not in storage.

**A second example: LBFS (SOSP 2001), the origin of content-defined chunking.** Dropbox's fixed 4 MB blocks have a famous weakness: insert one byte at the front of a file and every block boundary shifts, so every hash changes and you re-upload the whole file. LBFS (A Low-bandwidth Network File System) solved this two decades earlier with **content-defined chunking**. It slides a 48-byte window over the file computing a Rabin fingerprint, and declares a chunk boundary wherever the low 13 bits of the fingerprint hit a fixed value, giving an expected chunk size of about 8 KB. To avoid pathological sizes it suppressed boundaries within the first 2 KB of a chunk and forced one if none appeared within 64 KB. Because boundaries are chosen by *content*, not offset, inserting a byte only changes the one chunk around it, and dedup still works across the rest. Every modern sync and backup system that resists in-place edits uses this trick; it's the fix for the gotcha below.

**Tradeoffs and failure modes**
- **Fixed vs content-defined chunking.** Fixed 4 MB blocks are simple, but inserting one byte at the front shifts every boundary and changes every hash. Content-defined chunking (rolling hash, as in LBFS/rsync-style systems) keeps boundaries stable across inserts. It costs more CPU and gives variable block sizes.
- **Dedup is a side channel.** If "do you already have hash X?" answers across users, an attacker can test whether someone stores a known file. Scope dedup per user or namespace, or require proof of possession.
- **Garbage collection.** Blocks are shared, so deleting a file can't delete its blocks. You need reference counting or mark-and-sweep, plus a grace period so a commit in flight doesn't reference a block GC just removed.
- **The client is half the system.** Watching the filesystem misses events, renames look like delete plus create, case-insensitive filesystems collide (`Readme` vs `README`), and clocks lie (lesson 35). Keep a three-way model on the client (local, remote, last-synced base) so it can tell "I deleted it" from "I never had it."
- **Moves and shared folders.** Moving a 100k-file folder must be one metadata operation, not 100k. That pushes you toward stable file IDs with parent pointers rather than full paths as keys.
- **Conflict policy is a product choice.** "Keep both as a conflicted copy" is safe but clutters; auto-merging binary files silently loses data. Decide per file type, and make the behavior visible to the user.
- **Hot namespaces.** One huge shared team folder can become a hot key (lesson 37) for the change journal and its fan-out of notifications.

**When to use what.** Use the metadata-plus-content-addressed-blocks split whenever you sync large files that change in small parts, back up data, or want cross-user dedup; it's the foundation. Use fixed-size blocks (like Dropbox's 4 MB) when files are mostly replaced wholesale or appended to, since they're simpler and cheaper to hash. Switch to content-defined chunking when in-place edits and insertions are common (documents, VM images, datasets), accepting the extra CPU. Model sync as a per-namespace journal with cursors rather than a periodic full scan once you have more than a trivial number of files, and always keep the three-way client state model, because the client is where the real bugs live.

## Try this

Design sync for a shared team folder of 2 million files and 500 members, where 30 people are online at once and one member renames the top-level folder while another is offline editing a file inside it. What is your primary key for a file (path or ID)? What does the offline client's commit look like when it reconnects, and how many change-journal entries did the rename create?

<details>
<summary>Compare your answer with one possible design</summary>

Use stable IDs for files and directories. One rename creates one logical journal entry for the directory, even with two million descendants. Notify the 30 connected members to pull changes from their saved positions. Others catch up when they return.

The offline client submits file ID, base content version, new block references and a unique operation ID. Check current permissions and version before committing. If someone changed the contents too, preserve a conflict copy or merge. Clients caching full paths may still need local work after the rename.

</details>

**Related lesson** · [33. The dual-write problem: transactional outbox and change data capture](33-outbox-cdc.md) · [All lessons](../README.md#lessons)
