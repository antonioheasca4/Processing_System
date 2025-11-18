# Processing System (PSO 2024)

A distributed processing platform composed of three executables:

- **Server** – centrally receives tasks from clients and delegates them to available agents via sockets.
- **Client** – sends an executable source file and arguments to the server for processing and waits for the result.
- **Agent** – registers with the server, receives tasks that match its capability level, compiles and runs them locally, then returns the output.

The implementation lives in the [`Proiect/`](Proiect) directory and uses POSIX sockets, threads, and simple file transfers to coordinate the workflow.

## Features
- Separate TCP ports for clients (`8080`) and agents (`9090`).
- Thread pools for handling concurrent client and agent connections.
- Task queue that pairs incoming client jobs with suitable agents (easy/medium/hard types).
- File transfer for task sources and returned outputs.
- GCC compilation and execution of uploaded C sources on the agent side.

## Building
Use the provided `Makefile` in `Proiect/` to build all three binaries:

```bash
cd Proiect
make        # builds server, agent, and client
```

Artifacts are emitted into the same directory. Run `make clean` to remove the compiled binaries and temporary task files.

## Running the system
The server must be started first, followed by agents (with their capability), then clients that submit tasks.

### 1. Start the server
```bash
./server
```
The server listens on port **8080** for clients and **9090** for agents.

### 2. Start an agent
Provide the task type the agent can handle (`0` easy, `1` medium, `2` hard):
```bash
./agent <task_type>
```
After connecting, the agent waits for assignments, compiles received source files, executes them with the supplied integer arguments, and streams the output back to the server.

### 3. Send a task from the client
Invoke the client with the task type, the C source file to execute, and optional integer arguments:
```bash
./client <task_type> <source_file.c> [arg1 arg2 ...]
```
The client sends the task metadata, uploads the source file, and then waits for the processed output echoed from the server once an agent completes execution.

## Notes
- All networking happens over `127.0.0.1` by default; adjust IPs/ports in the source if running across machines.
- Task files and outputs are stored locally with generated suffixes to avoid collisions when multiple jobs run concurrently.
- The system expects C source files; agents compile them with `gcc` before running.

## References
- Project presentation: https://prezi.com/p/6_bpqup0elet/sistemele-de-procesare/
