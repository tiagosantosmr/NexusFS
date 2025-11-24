NexusFS
========

NexusFS is a lightweight client/server file system written in C that highlights synchronization primitives, named-pipe IPC, and constrained in-memory storage management. The codebase is intentionally compact so interviewers can dive straight into design discussions without wrestling with tooling.

Key ideas
---------
- **Thread-safe core** – coarse-grained locking around inode metadata, directory entries, open-file tables, and data blocks.
- **Named-pipe server** – clients connect to the server through FIFO endpoints (`tfs_mount`) and issue serialized ops (open, read, write, shutdown).
- **Deterministic resource caps** – tunable limits in `fs/config.h` (block size/count, inode table depth, max open files) force disciplined error handling.
- **Graceful tear-down** – `tfs_destroy_after_all_closed` / `tfs_shutdown_after_all_closed` guarantee cleanup only after every handle closes.
- **Pure C toolchain** – no external dependencies, just POSIX + `make`, making it portable across Linux and WSL.

Repository layout
-----------------
- `fs/` – in-memory FS core, state management, and the NexusFS server entrypoint.
- `client/` – client-side API that user processes or tests call into.
- `common/` – shared types, opcodes, and flag definitions.
- `tests/` – focused regression tests (library mode and client/server scenarios).

Build
-----
```sh
make            # builds the server + default regression tests
make clean      # removes objects and binaries
```

Useful targets:
- `fs/tfs_server` – main NexusFS server binary.
- `tests/lib_destroy_after_all_closed_test` – library-mode regression for shutdown semantics.
- `tests/client_server_simple_test`, `tests/client_server_simple_fork_test`, `tests/client_server_shutdown_test` – exercise the FIFO-based client/server protocol.

Running the server
------------------
```sh
mkfifo /tmp/nexusfs_server
./fs/tfs_server /tmp/nexusfs_server
```
The server spawns worker threads and listens on the named pipe passed as argument. Clients connect through their own FIFO and send opcodes defined in `common/common.h`.

Client usage example
--------------------
```c
char client_pipe[] = "/tmp/nexusfs_client";
char server_pipe[] = "/tmp/nexusfs_server";

tfs_mount(client_pipe, server_pipe);
int fh = tfs_open("/notes", TFS_O_CREAT | TFS_O_TRUNC);
tfs_write(fh, "hello NexusFS", 14);
tfs_close(fh);
tfs_shutdown_after_all_closed();
tfs_unmount();
```

Config knobs
------------
Located in `fs/config.h`:
- `BLOCK_SIZE` (default 1024 bytes)
- `DATA_BLOCKS` (default 1024)
- `INODE_TABLE_SIZE` (default 50)
- `MAX_OPEN_FILES` (default 20)
- `MAX_FILE_NAME` (default 40 characters)
- `DELAY` macro to simulate inode allocation latency

Testing
-------
```sh
make tests/lib_destroy_after_all_closed_test
make tests/client_server_simple_test
make tests/client_server_simple_fork_test
make tests/client_server_shutdown_test
```
Each binary prints assertion diagnostics to stdout/stderr. Extend them to cover additional behaviors (e.g., concurrent writers, failure injection) if you want to showcase more complex scenarios.

Possible next steps
-------------------
- Introduce per-inode RW locks to unlock concurrent reads.
- Add hierarchical directories instead of a flat namespace.
- Implement journaling/checkpointing for crash recovery.
- Ship a CLI shell (ls/cat/rm) on top of the client API for demos.

License
-------
See `LICENSE` for distribution details.

