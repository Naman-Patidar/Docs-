# Docs++

A simplified shared document system: a Name Server (NM), Storage Servers (SS) and Clients, in C over TCP.

## Build

```bash
gcc -Wall -pthread -Icommon -o nm/nm nm/nm.c common/net.c common/log.c
gcc -Wall -pthread -Icommon -o ss/ss ss/ss.c common/net.c common/sentence.c common/log.c
gcc -Wall -Icommon -o client/client client/client.c common/net.c
```

## Run (from the project folder, each in its own terminal)

```bash
./nm/nm              # Name Server, port 5000
./ss/ss              # Storage Server, client port 6000, files in ss/data
./ss/ss 6001         # a second Storage Server, files in ss/data_6001
./client/client      # asks for a username, then accepts commands
```

Start the Name Server first. If the Name Server restarts, restart the Storage Servers too, because they register on startup.


## Commands

| Command | What it does |
|---|---|
| `VIEW` | Lists files you can access. Flags: `-a` all files, `-l` details (words, chars, last access, owner), `-al` both |
| `READ <file>` | Prints the file |
| `CREATE <file>` | Creates an empty file (you become the owner) |
| `WRITE <file> <sentence_number>` | Locks that sentence, then accepts lines `<word_index> <content>` until `ETIRW` |
| `UNDO <file>` | Reverts the last WRITE session (one level, any user with write access) |
| `INFO <file>` | Owner, timestamps, size, word count, access list |
| `DELETE <file>` | Deletes the file (owner only) |
| `STREAM <file>` | Prints the file word by word, 0.1 s apart |
| `LIST` | Lists all registered users |
| `ADDACCESS -R <file> <user>` | Gives read access (owner only) |
| `ADDACCESS -W <file> <user>` | Gives read and write access (owner only) |
| `REMACCESS <file> <user>` | Removes access (owner only) |
| `EXEC <file>` | Runs the file's contents as shell commands on the Name Server and shows the output |

Helper commands: `PING` and `WHOAMI`.

Every error reply has the form `ERR <code> <message>`. The codes are in `common/errors.h`.


## Design decisions and assumptions

**Sentences and words**
- Every `.`, `!` or `?` ends a sentence, even inside a word (`e.g.` becomes `e.` and `g.`). Words are separated by spaces.
- When a file is saved, sentences are joined with a single space, so extra spaces and newlines in the original are normalized.
- Word index `0` inserts at the start, `N` inserts after the N-th word, and `N+1` (or `N`) appends. Anything outside `0` to `words+1` is an error.
- Sentence index `count` (appending a new sentence) is allowed only if the file is empty or its last sentence ends with a delimiter.
- A write may contain delimiters and split the sentence into several. Those become separate sentences.

**Concurrency**
- Locks are per sentence. Two users can edit different sentences of one file at the same time, but not the same sentence (`ERR 500`).
- A lock follows its sentence: if another writer's commit changes how many sentences come before it, the lock's sentence number is shifted.
- All edits of one `WRITE ... ETIRW` session are applied to a private copy of the sentence and committed together. If the client disconnects before `ETIRW`, nothing is saved.
- A commit writes a `.swap` file and renames it over the real file, so readers never see a half-written file.

**UNDO**
- One level only. The backup is taken at commit time and covers the whole WRITE session, and it is file-wide, not per user.
- Any user with write access can undo, even if someone else made the last change. After an undo the backup is gone.

**Access control**
- The owner always has read and write access. At most 10 other users per file.
- Users with no access cannot see the file in `VIEW` (only `VIEW -a`) and get `ERR 200 no such file`.
- There is no password: a username is just a name. A username or file name cannot contain spaces, and file names cannot contain `/`.

**Name Server and Storage Servers**
- The Name Server runs on port 5000. All machines are assumed to be `127.0.0.1` (localhost).
- A Storage Server is identified by its client port (default 6000, or the argument given at startup) and keeps its files in `ss/data` (port 6000) or `ss/data_<port>`.
- A new file goes to the live Storage Server holding the fewest files. File names are unique across all servers. Files do not move.
- If a Storage Server dies, the Name Server marks it dead when it next fails to reach it. Its files give `ERR 102` until it restarts and registers again with the same port.
- The Name Server saves the file list and access lists to `nm_state.txt`, and usernames to `users.txt`.

**Other**
- Last Accessed is updated by `READ`, `STREAM`, `EXEC`, `WRITE` and `UNDO`, not by `INFO` or `VIEW`. Last Modified is updated when the Name Server approves a `WRITE` or `UNDO`, not when the commit finishes.
- Word count counts whitespace-separated words, and the character count is in bytes.
- **Security:** `EXEC` runs the file's contents as shell commands on the Name Server, with the Name Server's privileges, for any user with read access. This is required by the spec, and it must never be run on a machine that matters.
- Limits: 1000 files, 100 users, 10 Storage Servers, 1000 sentences per file, 4096 characters per sentence, 100 simultaneous sentence locks.
- File lookup uses a hash index with a 16-entry LRU cache in front. The index is rebuilt on `CREATE` and `DELETE`.