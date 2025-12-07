Inter-Process Communication (IPC) in Linux refers to the mechanisms that allow separate processes to exchange data and synchronize their actions. Since each process has its own memory space, IPC is essential for coordination, data sharing, and control in multitasking systems.

1. Why IPC is Needed

Data sharing between processes

Synchronization (avoid race conditions)

Client–server communication

Parallel processing

Resource sharing

2. Major IPC Mechanisms in Linux
1. Pipes

Used for one-way communication between related processes (parent ↔ child).

Unnamed Pipe: Only between related processes

Named Pipe (FIFO): Can be used by unrelated processes

✅ Simple, fast
❌ Unidirectional, limited scope

Example (Unnamed Pipe):

int fd[2];
pipe(fd);   // fd[0] = read, fd[1] = write

2. Message Queues

Processes communicate by sending structured messages to a queue.

Kernel maintains the queue

Messages have priorities

System V and POSIX versions exist

✅ Asynchronous, structured
❌ Slower than shared memory

System calls:
msgget(), msgsnd(), msgrcv(), msgctl()

3. Shared Memory

Fastest IPC mechanism. Multiple processes map the same memory region.

✅ Very fast (no kernel copying)
❌ Requires synchronization (semaphores/mutex)

System calls:
shmget(), shmat(), shmdt(), shmctl()

4. Semaphores

Used for synchronization and mutual exclusion, not for data transfer.

✅ Prevents race conditions
❌ Only synchronization, not data sharing

System calls:
semget(), semop(), semctl()

5. Signals

Used for event notifications (not for data transfer).

Examples:

SIGKILL – kill process

SIGSTOP – stop process

SIGUSR1, SIGUSR2 – user-defined signals

✅ Lightweight
❌ Can only send small numeric info

6. Sockets

Used for communication between:

Processes on the same system

Processes over a network

Types:

UNIX Domain Sockets (local IPC)

INET Sockets (TCP/UDP networking)

✅ Most powerful & flexible
❌ More complex

7. Memory-Mapped Files (mmap)

File-backed shared memory.

✅ Persistent shared memory
✅ Very fast
❌ Needs file management

3. Summary Table
IPC Method	Speed	Direction	Related Processes	Use Case
Pipe	Fast	One-way	Yes	Parent-child
FIFO	Fast	One-way	No	Simple IPC
Message Queue	Medium	Two-way	No	Structured data
Shared Memory	Very Fast	Two-way	No	High performance
Semaphore	N/A	N/A	No	Synchronization
Signal	Fast	One-way	No	Notifications
Socket	Medium	Two-way	No	Client-server
mmap	Very Fast	Two-way	No	Persistent sharing
4. Common Use Case Examples

Shell pipelines → Pipes (ls | grep txt)

Database shared cache → Shared Memory + Semaphores

Web servers → Sockets

Process control → Signals

Producer–consumer models → Shared Memory + Semaphores or Message Queues

5. Interview One-Line Definitions

Pipe: Unidirectional byte stream between related processes.

Shared Memory: Fastest IPC using common memory space.

Semaphore: Synchronization primitive for IPC.

Message Queue: Kernel-managed message-based IPC.

Socket: Network-capable IPC mechanism.

Signal: Asynchronous process notification.

6. If You Want, I Can Also Explain:

IPC with code examples in C

Difference between System V vs POSIX IPC

Producer–Consumer using shared memory + semaphore

IPC in real-time Linux systems

Kernel-space vs User-space IPC

👉 Tell me your learning goal (exam, interview, embedded Linux, kernel driver, etc.), and I’ll tailor the explanation with diagrams and code.

You said:

IPC with **code examples in C**

IPC with code examples in C
ChatGPT said:

Below are clear, minimal C programs for the most important Linux IPC mechanisms. These are exam + interview + practical ready examples.
All programs compile with GCC on Linux.

1️⃣ Unnamed Pipe (Parent ↔ Child)

✅ Used between related processes

Program:
#include <stdio.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd[2];
    char buffer[50];

    pipe(fd);   // fd[0]=read, fd[1]=write

    if (fork() == 0) {
        close(fd[1]);   // child reads
        read(fd[0], buffer, sizeof(buffer));
        printf("Child received: %s\n", buffer);
    } else {
        close(fd[0]);   // parent writes
        char msg[] = "Hello Child";
        write(fd[1], msg, strlen(msg) + 1);
    }
}


Compile:

gcc pipe.c -o pipe

2️⃣ Named Pipe (FIFO)

✅ Used between unrelated processes

Create FIFO:
mkfifo myfifo

Writer Program:
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd = open("myfifo", O_WRONLY);
    write(fd, "Hello FIFO", 11);
    close(fd);
}

Reader Program:
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    char buf[50];
    int fd = open("myfifo", O_RDONLY);
    read(fd, buf, sizeof(buf));
    printf("Received: %s\n", buf);
    close(fd);
}

3️⃣ Shared Memory (System V)

✅ Fastest IPC (needs synchronization)

Writer Program:
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <string.h>

int main() {
    int shmid = shmget(1234, 1024, 0666|IPC_CREAT);
    char *data = shmat(shmid, NULL, 0);

    strcpy(data, "Hello from Shared Memory");
    printf("Written to shared memory\n");

    shmdt(data);
}

Reader Program:
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/shm.h>

int main() {
    int shmid = shmget(1234, 1024, 0666);
    char *data = shmat(shmid, NULL, 0);

    printf("Read: %s\n", data);

    shmdt(data);
    shmctl(shmid, IPC_RMID, NULL);   // delete
}

4️⃣ Message Queue (System V)

✅ Structured messages with priority

Sender:
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>

struct msgbuf {
    long mtype;
    char text[100];
};

int main() {
    int msgid = msgget(1234, 0666 | IPC_CREAT);
    struct msgbuf msg;

    msg.mtype = 1;
    strcpy(msg.text, "Hello Message Queue");

    msgsnd(msgid, &msg, sizeof(msg.text), 0);
}

Receiver:
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct msgbuf {
    long mtype;
    char text[100];
};

int main() {
    int msgid = msgget(1234, 0666);
    struct msgbuf msg;

    msgrcv(msgid, &msg, sizeof(msg.text), 1, 0);
    printf("Received: %s\n", msg.text);

    msgctl(msgid, IPC_RMID, NULL);
}

5️⃣ Semaphore (System V – Synchronization)

✅ Used to control access to shared memory

#include <stdio.h>
#include <sys/ipc.h>
#include <sys/sem.h>

int main() {
    int semid = semget(1234, 1, 0666 | IPC_CREAT);

    semctl(semid, 0, SETVAL, 1);  // Initialize to 1 (binary semaphore)

    printf("Semaphore Created\n");
}

6️⃣ Signal Example

✅ Used for notifications

#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void handler(int sig) {
    printf("Signal received: %d\n", sig);
}

int main() {
    signal(SIGINT, handler);  // Ctrl+C

    while (1) {
        printf("Running...\n");
        sleep(1);
    }
}

7️⃣ Socket IPC (UNIX Domain – Same Machine)

✅ Used in client-server models

Server:
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    int s = socket(AF_UNIX, SOCK_STREAM, 0);

    struct sockaddr_un addr;
    addr.sun_family = AF_UNIX;
    strcpy(addr.sun_path, "mysock");

    bind(s, (struct sockaddr*)&addr, sizeof(addr));
    listen(s, 1);

    int c = accept(s, NULL, NULL);
    char buf[100];
    read(c, buf, sizeof(buf));
    printf("Received: %s\n", buf);
}

Client:
#include <sys/socket.h>
#include <sys/un.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    int s = socket(AF_UNIX, SOCK_STREAM, 0);

    struct sockaddr_un addr;
    addr.sun_family = AF_UNIX;
    strcpy(addr.sun_path, "mysock");

    connect(s, (struct sockaddr*)&addr, sizeof(addr));
    write(s, "Hello Socket", 13);
}

8️⃣ mmap (Memory Mapped IPC)
#include <stdio.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <string.h>
#include <unistd.h>

int main() {
    int fd = open("file", O_RDWR | O_CREAT, 0666);
    ftruncate(fd, 4096);

    char *data = mmap(0, 4096, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
    strcpy(data, "Hello mmap");

    printf("Written to mmap\n");
}

🔑 Comparison for Exams
IPC	Kernel Copy	Speed	Sync Needed
Pipe	Yes	Fast	No
FIFO	Yes	Fast	No
Msg Queue	Yes	Medium	No
Shared Memory	No	Very Fast	Yes
Semaphore	N/A	Fast	Yes
Signal	Tiny	Fast	No
Socket	Yes	Medium	No
✅ What Do You Want Next?

I can next show you step-by-step implementations for:

🔁 Producer–Consumer using Shared Memory + Semaphore

🧵 Multiclient Socket Server

🧪 POSIX IPC (shm_open, sem_open)

🧠 IPC interview questions with answers

⚙️ IPC used inside Linux kernel drivers

👉 Tell me which one you want, and I’ll build it fully with explanation.

You said:
more Common Use Case Examples
ChatGPT said:

Here are more real-world, commonly used IPC use cases across Linux OS, Embedded Systems, Server Software, and Device Drivers. These are the kind of examples asked in interviews, GATE, OS exams, and embedded Linux jobs.

✅ 1. Shell & Command Line
🔹 Pipe
ps aux | grep root


Use case:

Output of ps → input to grep

Data flow between commands

✅ 2. Web Servers & Network Applications
🔹 Sockets

Use case:

Browser ↔ Web Server (HTTP)

Client ↔ Database Server

Chat applications

Example:

Apache/Nginx → TCP sockets

Docker container networking

✅ 3. Embedded Systems & Device Drivers
🔹 Signals

✅ Used for hardware event notifications

Use case:

Button press interrupt → user space signal

Watchdog timeout → process termination

🔹 Shared Memory + Semaphore

✅ Used for high-speed sensor data sharing

Use case:

Camera driver → Image processing app

ADC driver → Control algorithm

Radar / LIDAR → Fusion application

✅ 4. Producer–Consumer Systems
🔹 Message Queues

✅ Used when order + reliable delivery matters

Use cases:

Print spoolers

Log aggregators

Telemetry systems

Task schedulers

✅ 5. Banking, ATM & FinTech Systems
🔹 Message Queues + Shared Memory

Use case:

Transaction processor → Ledger updater

ATM frontend → Bank backend

Why?

High reliability

No data loss

Parallel processing

✅ 6. Operating System Internals
🔹 Signals

Init system controls processes

Zombie process cleanup

Daemon restart notification

🔹 Pipes

Used inside shell implementation

Redirection:

ls > out.txt

✅ 7. Real-Time Systems (RTOS + Linux)
🔹 Shared Memory + Semaphore

Used for:

Flight control systems

Automotive ECUs

Robotic controllers

Why?

Deterministic performance

No kernel buffering delay

✅ 8. Multimedia & Streaming
🔹 Shared Memory

Video decoder → Display engine

Audio capture → Audio output

Used in:

GStreamer pipelines

Media player buffering

✅ 9. Database Engines
🔹 Shared Memory + Semaphore

Used for:

Shared cache

Lock tables

Transaction buffers

Examples:

MySQL

PostgreSQL

Oracle DB

✅ 10. GUI Applications (Linux Desktop)
🔹 Sockets + Signals

Browser ↔ Display server (Wayland/X11)

Media player ↔ Sound server (PulseAudio)

✅ 11. Container & Virtualization Systems
🔹 UNIX Domain Sockets

Docker CLI ↔ Docker daemon

Kubernetes components

Why?

Fast local IPC

Secure

No networking overhead

✅ 12. Logging & Monitoring Systems
🔹 Message Queues

App → Log processor

Kernel → Logger Daemon

Example:

dmesg | logger

✅ 13. Industrial Automation
🔹 Shared Memory + Sockets

PLC → SCADA system

Sensors → Control panels

✅ 14. AI / ML & High-Performance Computing
🔹 Shared Memory

GPU process ↔ CPU process

Data preprocessor ↔ Trainer engine

✅ 15. Security & Cybersecurity Tools
🔹 Pipes + Sockets

IDS → Firewall

Packet analyzer → Alerting system

Tools:

Wireshark

Snort

Suricata

✅ Quick Mapping: IPC → Industry
Industry	IPC Used
Embedded & IoT	Shared Memory, Signals
Web & Cloud	Sockets
AI & ML	Shared Memory
Banking	Message Queues
Linux OS	Pipes, Signals
Databases	Shared Memory
Containers	UNIX Sockets
Multimedia	Shared Memory
GUI Systems	Sockets
✅ Interview-Ready One-Line Use Cases

Pipe: Command chaining in shell

FIFO: Simple chat between two programs

Shared Memory: High-speed sensor data exchange

Message Queue: Task scheduling and job queues

Semaphore: Resource locking in multi-process apps

Signal: Process control and interrupts

Socket: Client–server communication

✅ If You Want, I Can Also Provide:

📊 Architecture diagrams of IPC models

🧪 Full project: Producer–Consumer using SHM + SE

⚙️ IPC used inside Linux kernel vs user-space

💬 IPC interview questions (Beginner → Advanced)

🚗 Automotive ECU IPC examples

👉 Tell me your target field (exam/embedded/kernel/server), and I’ll customize use-cases + code accordingly.

You said:
i am learning for interview
ChatGPT said:

Perfect — here is a Linux IPC Interview-Focused Crash Guide with most-asked questions, crisp answers, pitfalls, and quick commands. If you master this, you’re well-prepared for 90% of IPC interview rounds (Embedded/Linux/System roles).

🔑 1. Core One-Line Definitions (Must Memorize)

Pipe: Unidirectional byte stream between related processes.

FIFO: Named pipe for unrelated processes.

Shared Memory: Fastest IPC using a common memory region.

Semaphore: Synchronization mechanism to control shared resources.

Message Queue: Kernel-managed message-based IPC.

Signal: Asynchronous notification to a process.

Socket: Full-duplex IPC for local & network communication.

mmap: File-backed shared memory.

⚡ 2. Most Asked Interview Questions & Answers
✅ Q1. Which IPC is fastest and why?

Answer:
Shared Memory is fastest because data is not copied via kernel; both processes directly access the same memory.

✅ Q2. Difference between Pipe and FIFO?
Pipe	FIFO
Only related processes	Unrelated processes
Temporary	Persistent file
Unnamed	Named
Parent–child	Any process
✅ Q3. Difference between Shared Memory and Message Queue?
Shared Memory	Message Queue
Very fast	Slower
No kernel buffering	Kernel buffers messages
Needs semaphore	No external sync
Raw data	Structured data
✅ Q4. Why is Semaphore needed with Shared Memory?

Because shared memory has no built-in synchronization.
Multiple processes may access simultaneously → race condition.
Semaphore ensures mutual exclusion.

✅ Q5. Difference between Signal and Message Queue?
Signal	Message Queue
Only notification	Data transfer
Small info	Large structured data
Async	Can be sync/async
✅ Q6. Which IPC is used between different machines?

👉 Sockets (TCP/UDP) only.

✅ Q7. Which IPC is used between two unrelated local processes?

👉 FIFO, Message Queue, Shared Memory, Socket

✅ Q8. Can Shared Memory be used across machines?

❌ No. It is local to a system only.

✅ Q9. Difference between UNIX Socket and TCP Socket?
UNIX Socket	TCP Socket
Same machine only	Network
Faster	Slower
File-based	IP-based
✅ Q10. What happens if a process exits without releasing semaphore?

👉 Deadlock / Resource leak
Needs:

SEM_UNDO

Cleanup using semctl

🧠 3. Common Traps Interviewers Test

❌ “Shared memory is safest” → Wrong (no sync)
✅ “Shared memory is fastest but unsafe without semaphores”

❌ “Signals can transfer data” → Wrong
✅ Signals only notify, no real data transfer

❌ “Pipes work between any processes” → Wrong
✅ Only parent–child unless FIFO

❌ “Message queue is fastest” → Wrong
✅ Shared memory is fastest

🧪 4. Real-Time Interview Scenarios
🔹 Scenario 1: High-speed Camera Data Sharing

👉 Use: Shared Memory + Semaphore

🔹 Scenario 2: Shell Command Chaining
ls | grep txt


👉 Use: Pipe

🔹 Scenario 3: Client–Server Chat App

👉 Use: Socket

🔹 Scenario 4: Print Job Scheduler

👉 Use: Message Queue

🔹 Scenario 5: Hardware Interrupt Notification

👉 Use: Signal

🛠 5. Important IPC System Calls to Remember
Pipe:
pipe(), read(), write()

FIFO:
mkfifo(), open(), read(), write()

Shared Memory:
shmget(), shmat(), shmdt(), shmctl()

Semaphore:
semget(), semop(), semctl()

Message Queue:
msgget(), msgsnd(), msgrcv(), msgctl()

Signal:
kill(), signal(), sigaction()

Socket:
socket(), bind(), listen(), accept(), connect()

⚙️ 6. IPC Debugging Commands (Interview Bonus)
ipcs        # List all IPC objects
ipcs -m     # Shared memory
ipcs -q     # Message queues
ipcs -s     # Semaphores

ipcrm -m <id>   # Remove shared memory
ipcrm -q <id>   # Remove msg queue
ipcrm -s <id>   # Remove semaphore

📊 7. Quick IPC Selection Guide (Interview Gold)
Requirement	Best IPC
Fastest data	Shared Memory
Simple parent-child	Pipe
Unrelated processes	FIFO
Structured messages	Message Queue
Synchronization	Semaphore
Notification	Signal
Network	Socket
🧩 8. POSIX vs System V (Frequently Asked)
System V	POSIX
Old	Modern
Uses keys	Uses names
IPC cleanup manual	Auto cleanup
Complex API	Simpler
✅ 9. Typical Freshers Interview Questions

What is race condition?

Why need semaphore?

Difference between fork and exec?

What happens if pipe buffer is full?

What is zombie process?

How does signal handling work?

Blocking vs non-blocking IPC?

(If you want, I can answer all of these with examples.)

🎯 10. How to Answer IPC Design Questions in Interview

Always follow this pattern:

Data size

Speed requirement

Related or unrelated processes

Local or network

Synchronization needed or not

Then choose IPC.

✅ Next Step (Highly Recommended for You)

I strongly suggest you now practice these 3 interview-critical programs:

✅ Producer–Consumer using Shared Memory + Semaphore

✅ Multi-client Socket Server

✅ Signal Handling with Graceful Exit

👉 Tell me which one you want first and I will:

Give full working C program

Explain every line

Show interview explanation format
so you can confidently both code and explain in your interview.