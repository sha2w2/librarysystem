# Library Management System: Team Proposal

**Status:** DRAFT, open for discussion. Please READ and add feedback as soon as you can.


---

## 1. Task description- FROM ProjectsNP2026.docx

> Create a library management system where clients can search for books, check availability, borrow books, and return previously borrowed books.
>
> **Protocol:** Clients can send commands like `SEARCH BOOK <title>`, `LIST BOOKS`, `BORROW BOOK <bookId>`, and `RETURN BOOK <bookId>`. The server responds with book information and operation confirmations.
>
> **Features:**
> a. Search books by title, author, or category.
> b. Maintain information about borrowed and available books.
> c. Display the borrowing history of a user.

## 2. Goals and scope

- Deliver a working client/server system that meets the task above (**core**).
- We are **not limited to a fixed set of techniques**. Anything from the course (TCP/UDP sockets, threads, thread pools, NIO, serialization, HttpClient/REST) or the standard JDK is fair game, as long as it is justified and everyone can run it.
- Work is split into **three tiers** so we always have something that works:
  1. **Core:** must be finished first.
  2. **Recommended:** solid improvements, done if time allows.
  3. **Stretch:** optional extras, one per person at most.
- No written report is currently planned, **need someone to confirm whether report is required or not**

## 3. Architecture overview

```
 Client(s)  ──TCP, one text line per message──►  LibraryServer
                                                     │
                                               ClientHandler (per connection)
                                                     │
                                               CommandParser
                                                     │
                                               LibraryDatabase  (shared, thread-safe)
                                                     │
                                          Book / User / BorrowRecord
                                                     │
                                       (optional) file persistence
```

### Project structure

```
librarysystem/
└── src/
    └── librarysystem/
        ├── Book.java             (Member 1)
        ├── User.java             (Member 1)
        ├── BorrowRecord.java     (Member 1)
        ├── LibraryDatabase.java  (Member 2)
        ├── CommandParser.java    (Member 3)
        ├── LibraryServer.java    (Member 3)
        ├── ClientHandler.java    (Member 3)
        └── LibraryClient.java    (Member 4)
```

| File | Purpose |
|---|---|
| `Book.java` | id, title, author, category, available. Getters/setters, `toString()`. |
| `User.java` | userId, name, borrowing history (list of `BorrowRecord`). |
| `BorrowRecord.java` | bookId, title, action (BORROWED / RETURNED), timestamp. Used to build `HISTORY` output. |
| `LibraryDatabase.java` | In-memory store of books and users. Methods: `search`, `listBooks`, `borrowBook`, `returnBook`, `getHistory`. **Thread-safe** (`synchronized` or locks). Seeded with 5–10 books and 2–3 users. |
| `CommandParser.java` | Splits an incoming line into a command and arguments; reports invalid syntax. |
| `LibraryServer.java` | Listens on a port (e.g. 3000), accepts clients and hands each to a `ClientHandler`. |
| `ClientHandler.java` | Reads lines, parses, calls `LibraryDatabase`, writes the response. |
| `LibraryClient.java` | Connects to the server, console menu or raw command input, prints replies. |

## 4. Features by tier

### Core (must have)
- TCP server and client, line-based text protocol (section 5).
- Several clients served at the same time (thread per client is the baseline).
- Thread-safe borrow/return, so two clients can't borrow the same copy.
- Search by title, author and category (case-insensitive, partial match).
- `LIST BOOKS`, `BORROW BOOK`, `RETURN BOOK`, `HISTORY`.
- Clear `ERROR <reason>` replies for bad input, and the server never crashes on a bad command.
- **Check availability** is covered by the `AVAILABLE | BORROWED` field returned in `SEARCH` and `LIST` results. No separate `CHECK` command is required unless the team prefers one.

### Recommended
- Replace unbounded threads with a **thread pool** (`ExecutorService`).
- **Persistence:** load books from a file at startup and save state on changes or shutdown (text/CSV or `Serializable`).
- **Logging** of connections, commands and errors (`java.util.logging` or simple timestamped output).
- Input validation and a command-line `HELP` reply.
- A small automated test client or script that sends a scripted sequence of commands and checks the replies.

### Stretch (pick if time allows)
- **NIO server:** non-blocking `Selector`-based server in place of thread-per-client (same protocol, so the client is unchanged).
- **UDP extras:** e.g. server discovery by broadcast, or a "book available again" notification.
- **HTTP/REST gateway:** a small HTTP interface (read-only `GET /books`, `GET /books/{id}`) next to the TCP protocol. Could be tested with `HttpClient`.
- Borrow limits, due dates and overdue status.
- Admin commands (`ADD BOOK`, `REMOVE BOOK`).

> Stretch items must not change the core protocol without agreement from the team.

## 5. Proposed protocol (open for discussion)

> **The four commands in the task description (`SEARCH BOOK <title>`, `LIST BOOKS`, `BORROW BOOK <bookId>`, `RETURN BOOK <bookId>`) will work exactly as specified.** Additional commands (`LOGIN`, `SEARCH AUTHOR`, `SEARCH CATEGORY`, `HISTORY`, `QUIT`) are additions to support the required features (search by author/category, history of a user).

Every message is **one line**, space-separated, newline-terminated.

**Login rules:** `SEARCH`, `LIST`, and `QUIT` do not require login. `BORROW`, `RETURN`, and `HISTORY` require `LOGIN` first; otherwise the server replies `ERROR Not logged in`.

| Client sends | Server responds |
|---|---|
| `LOGIN <userId>` | `OK Logged in as <name>` or `ERROR Unknown user` |
| `SEARCH BOOK <title>` | `BOOK <id>\|<title>\|<author>\|<category>\|<AVAILABLE\|BORROWED>` per match, then `END`; or `NO RESULTS` |
| `SEARCH AUTHOR <name>` | same format as `SEARCH BOOK` |
| `SEARCH CATEGORY <name>` | same format as `SEARCH BOOK` |
| `LIST BOOKS` | one `BOOK ...` line per book, then `END` |
| `BORROW BOOK <bookId>` | `OK Borrowed: <id>\|<title>\|<author>` or `ERROR <reason>` |
| `RETURN BOOK <bookId>` | `OK Returned: <id>\|<title>` or `ERROR <reason>` |
| `HISTORY` | one `HISTORY <bookId>\|<title>\|<BORROWED\|RETURNED>\|<timestamp>` line per record, then `END` |
| `QUIT` | `OK Bye`, then the server closes the connection |
| anything else | `ERROR Unknown command` |

**Separator note:** Titles, authors and categories will not contain `|` or newlines. If this becomes an issue, we can switch the separator.

### Must decide before coding

1. **User identity.** The task's commands have no user parameter, but "history of a user" and "return a book you borrowed" need one. Proposal: add `LOGIN <userId>` at the start of a session, and `BORROW` / `RETURN` / `HISTORY` act on the logged-in user. Alternative: pass the user ID in every command.
2. **Server model.** Thread-per-client, a thread pool, or NIO `Selector`? Proposal: start with thread-per-client for the core, move to a thread pool as a Recommended item, keep NIO as a Stretch goal.
3. **`HISTORY` argument.** Plain `HISTORY` for your own history (after `LOGIN`). Also allow `HISTORY <userId>` for viewing another user? Proposal: plain `HISTORY` only.
4. **Tier plan.** Which Recommended and Stretch items do we commit to? Proposal: Core + thread pool + persistence + logging for the first pass; NIO, REST gateway, borrow limits as Stretch if time allows.

### Can decide later

- Exact terminator text (`END`) — proposal: `END`.
- Search matching — case-insensitive "contains" match (e.g. `SEARCH BOOK harry`).
- Multi-word arguments — split only the first two words and treat the rest as the argument (titles have spaces).
- Persistence format — text/CSV vs `Serializable`. Proposal: CSV for readability.
- Borrow rules — one copy per book; no per-user limit for now.
- Port number — 3000.

## 6. Division of tasks

| Member | Owns | Core responsibilities | Suggested extras |
|---|---|---|---|
| **Member 1** (shanice) | `Book`, `User`, `BorrowRecord` | Data model, constructors, getters/setters, `toString()`, the `BOOK ...` line format | Persistence (load/save) |
| **Member 2** (______) | `LibraryDatabase` | Storage, seed data, search, borrow, return, history, thread safety, error reasons | Borrow limits, due dates |
| **Member 3** (______) | `CommandParser`, `LibraryServer`, `ClientHandler` | Sockets, thread per client, parsing, dispatch, responses, exceptions | Thread pool, logging, NIO server (stretch) |
| **Member 4** (______) | `LibraryClient` and testing | Client menu/input, printing replies, test plan and test client, documentation | UDP or REST extras (stretch) |

**Rule:** only the owner edits a file. Others ask for changes in the group chat. This avoids merge conflicts. Extras live in **new files** where possible.

**Reply with:** your preferred role (Member 1–4) and your decisions on the four "Must decide" items in section 5. I will fill in the names once we agree.

## 7. Timeline

| Phase| Goal |
|---|---|
| 1 | Agree on protocol, tiers and file ownership. Set up the repo. |
| 2–3 | M1 finishes the model. M2 builds `LibraryDatabase` (stubs first). M3 builds the parser and an echo `ClientHandler`. M4 builds the client with hardcoded commands. |
| 4 | M3 connects the real database. M4 tests end to end. Fix protocol mismatches. **Core is done.** |
| 5 | Edge cases and Recommended items (thread pool, persistence, logging, tests). |
| 6 | Stretch items (optional). Demo with two clients at once. Final clean-up. |

## 8. GitHub workflow

Use whatever editor or IDE you like (Eclipse, VS Code, IntelliJ, etc.). The repository holds only source code, so nobody is tied to one tool.

1. **One person** creates the repository and adds the others as collaborators (Settings → Collaborators).
2. Clone with `git clone <repo link>`, or use your IDE's Git support, then open the folder as a Java project.
3. Keep all source files in the package `librarysystem` (`src/librarysystem/`).
4. **Do not commit IDE or build files.** Use the GitHub **Java** `.gitignore` template plus:
   ```
   bin/
   out/
   *.class
   .settings/
   .project
   .classpath
   .vscode/
   .idea/
   *.iml
   .DS_Store
   ```
5. Daily: `git pull` → edit your own files → `git add .` → `git commit -m "message"` → `git push`.
6. Optional branches (`feature/<name>`) and pull requests, especially for `LibraryDatabase.java` and stretch features.
7. If an ignored file was already committed: `git rm -r --cached <path>`.
8. Everyone must be able to compile and run from the command line too, so use only the standard JDK (no IDE-specific libraries).

## 9. Acceptance checklist

- [ ] `LIST BOOKS` shows all seeded books with correct status.
- [ ] `SEARCH BOOK / AUTHOR / CATEGORY` return matches, and `NO RESULTS` otherwise.
- [ ] `BORROW BOOK <id>` marks the book BORROWED and adds a history record.
- [ ] Borrowing an already-borrowed book → `ERROR`.
- [ ] `RETURN BOOK <id>` makes it AVAILABLE; returning a book you didn't borrow → `ERROR`.
- [ ] `HISTORY` lists the user's borrow and return records.
- [ ] Unknown command or non-numeric ID → `ERROR`, and the server keeps running.
- [ ] `BORROW` / `RETURN` / `HISTORY` before `LOGIN` → `ERROR Not logged in`.
- [ ] `QUIT` → `OK Bye` and the connection closes cleanly.
- [ ] Two clients at once: only one can borrow the last copy.
- [ ] A client disconnecting suddenly doesn't crash the server.

---

*Please reply with your comments on section 5 ("Must decide before coding") and the tier plan, and which member you want to be.*

---
