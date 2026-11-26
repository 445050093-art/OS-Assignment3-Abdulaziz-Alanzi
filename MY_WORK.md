# 📝 MY_WORK: Student Information, Development Log, Reflection & Answers

> This is the **only file** your instructor reads to grade Parts 3 and 4 (documentation and video). Everything you write here must be **in your own words**.

---

## 🛑 STOP: Read This Before You Do Anything Else

> ### 1️⃣ Read the whole `README.md` first
> The `README.md` in this repository contains the full instructions: how this assignment continues Assignment 1, the Chapter 5 recap, class descriptions, feature specifications, question prompts and the video script. **If you skip it, you will lose marks.**
>
> ### 2️⃣ Understand the full code before answering any question
> Open `SchedulerSimulationSync.java` and read it **from top to bottom**. You must be able to explain what `SharedStats`, `ReadyQueue`, `CpuWorker`, `RaceWindow.pause()`, `ReentrantLock` and `Semaphore` do **before** you write a single answer in Parts B and C. **Run the original starter first** (it is intentionally broken) and **save its output**: you need it for Question 1 of Part C.
>
> ### 3️⃣ Use only the code of this repository
> Work **only** on `SchedulerSimulationSync.java` from this repository. Do **not** copy or paste code from your previous assignments.
>
> ### 4️⃣ Commit many times, not once
> A single commit, or all commits made in the last hour, costs you **-0.5 mark**. See the [Commit Rules](#-commit-rules-mandatory) below.

**How to use this file:**
1. Fill in your **Student Information** (below) right now.
2. Follow the steps in the **Work Roadmap** in order.
3. Update the **Development Log** *every time* you work on the assignment, not at the end.
4. Do not delete any section header. Replace the `[...]` placeholders with your own text.

---

## 👤 Student Information

> ⚠️ **WARNING:** Fill this in first. Your name and ID must match the student ID you set in `SchedulerSimulationSync.java` (line 304) and the one you say in your video.

| Field | Your Answer |
|-------|-------------|
| **Full Name** | Abdulaziz Alanzi |
| **Student ID** | 445050093 |
| **University Email** | 445050093@std.psau.edu.sa |
| **GitHub Username** | 445050093-art |
| **Repository Link** | https://github.com/445050093-art/OS-Assignment3-Abdulaziz-Alanzi |
 
---

## 🎥 Video Link

**Video Link**: https://drive.google.com/file/d/1ACf7Gqm9_0CHxFAWAE89LnbazmgUoPWg/view?usp=drivesdk

> ⚠️ **WARNING:** The video must be **publicly accessible** ("Anyone with the link can view") on **Google Drive**, **YouTube (Unlisted or Public)** or any other cloud file-sharing system. A private, restricted or broken link counts as a **missing video (-1 mark)**.
>
> 💡 **TIP:** Open the link in a **private/incognito window** before you submit. If it asks you to log in or request access, it is not public.
>
> 📌 **NOTE:** The link goes in **this file only** (`MY_WORK.md`), **not** in `README.md`. Name your video file `StudentID_Assignment3_Demo.mp4`. It must last **2 to 3 minutes**.

---

## 🗺️ Work Roadmap (follow in this order)

| Step | What to do | Where | Marks |
|:----:|------------|-------|:-----:|
| 0 | Read `README.md`, read the full code, **run the original starter and save its output** (it fails on purpose) | Your IDE | – |
| 1 | Fork, rename, keep the repo **PUBLIC**, set your student ID (line 304), **commit** | GitHub + code | Part 1 (1) |
| 2 | Feature 1: Mutex lock on the ready queue, **commit** | Code | Part 2 (0.25) |
| 3 | Feature 2: Mutex lock(s) on the shared statistics, **commit** | Code | Part 2 (0.25) |
| 4 | Feature 3: Counting semaphore instead of busy waiting, **commit** | Code | Part 2 (0.5) |
| 5 | Development Log (5+ entries, different dates) | This file, Part A | Part 3 (0.5) |
| 6 | Reflection (4 questions) | This file, Part B | Part 3 (0.5) |
| 7 | Technical Answers (4 questions) | This file, Part C | Part 3 (0.5) |
| 8 | Record the video, upload it, paste the link above | Video + this file | Part 4 (1.5) |
| 9 | Final check, then submit the repo link on Blackboard | Blackboard | – |

> 💡 **TIP:** Tick each step off as you go. Do not leave the log, the reflection or the video for the last day.

---

## 🔁 Commit Rules (MANDATORY)

> ### ⚠️ MANY COMMITS ARE REQUIRED. A single bulk commit is penalized (-0.5 mark).

**Minimum: 4 meaningful commits. Aim for 7 or more.**

| # | Commit | Example message |
|:-:|--------|-----------------|
| 1 | Student ID set | `Set my student ID: 445050093` |
| 2 | Feature 1: Ready queue lock | `Feature 1: Protected the ready queue with a ReentrantLock` |
| 3 | Feature 2: Statistics locks | `Feature 2: Added locks to the shared statistics counters` |
| 4 | Feature 3: Semaphore | `Feature 3: Replaced busy waiting with a counting semaphore` |
| 5 | Development log entries | `Docs: Added development log entries 1-3` |
| 6 | Reflection and answers | `Docs: Completed reflection and technical answers` |
| 7 | Video link | `Docs: Added demo video link` |

**Rules:**
- ✅ **One commit per feature.** Do not put all three features in one commit.
- ✅ **Commit after each work session**, and after each part of this file.
- ✅ **Spread your commits over different dates.** Not all in one day.
- ❌ **Do not make all commits in the last hour** before the deadline (November 14, 2026).
- ❌ **No vague messages** like `done`, `update` or `final version`.

> 💡 **TIP:** Your commit history is checked and you **show it in your video** (at least 4 commits visible). Your development log dates should match your commit dates.
>
> 💡 **TIP:** **Use VS Code** (see *Recommended Development Environment* in `README.md` for the full setup). Sign in to GitHub in VS Code, then commit from the Source Control panel (Ctrl+Shift+G) → stage → write a message → Commit → Sync/Push. You can edit and commit this file the same way. **Pushing** matters: commits that are not pushed to GitHub are invisible to the instructor.

---

# Part A: Development Log (0.5 mark)

> ⚠️ **WARNING:** Minimum **5 entries**, spread over **different dates**. Five entries written on the same day, or written all at once at the end, will lose marks and look like a copy. Entry dates should be **between the start of the assignment and the deadline (November 14, 2026)**.
>
> 💡 **TIP:** Write an entry at the **end of each work session**, while you still remember what happened. It takes 5 minutes.
>
> 💡 **TIP:** Be specific. "Worked on the code" is a weak entry. "Added a `ReentrantLock queueLock` to `ReadyQueue` and wrapped the body of `poll()` in `lock()` / `try` / `finally { unlock() }`" is a strong one.
>
> 📌 **NOTE:** Each entry needs: date and time, what you did, details, challenges, solution, and time spent. Real challenges are fine (and expected). Do not invent fake ones.

## Example Entry (do not copy it, write your own)

Template example omitted. Keep only real entries in the development log below.

---

## Your Development Log

### Entry 1 - [Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

### Entry 2 - [Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

### Entry 3 - [Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

### Entry 4 - [Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

### Entry 5 - [Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

### Entry 6 - [Optional - Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

## Development Log Summary

> 💡 **TIP:** Fill this in **last**, after all entries are written.

**Total time spent on assignment**: [X hours]

**Most challenging part**:

**Most interesting learning**:

**What I would do differently next time**:

---

# Part B: Reflection (0.5 mark)

> 🛑 **STOP:** Do **not** start this part until you have read the `README.md`, read the **entire** `SchedulerSimulationSync.java`, run it, and finished the three features.
>
> ⚠️ **WARNING:** Each answer must be **5 to 7 sentences**, in **your own words**. Copied or AI-generated answers without understanding get **0 marks for the whole assignment**. You may be asked to explain them in person.
>
> 💡 **TIP:** Mention concrete things you actually did: a method you wrote, an error you hit, a line of output you saw. Generic answers score low.
>
> 💡 **TIP:** Draft your answer in a few bullet points first, then turn them into sentences.

## Question 1: What did you learn about synchronization?

> 💡 **TIP:** Talk about race conditions (read-modify-write), critical sections, mutual exclusion with `ReentrantLock` and `try/finally`, the role of a counting semaphore, and what surprised you when the starter failed.

**Your Answer:** *(5-7 sentences)*

I learned that a race condition can happen when several threads read and change the same shared variable at the same time. For example, two CPUs can both read the same value of a counter and both write back the same new value, so one update is lost. The lock helped by letting only one thread enter the critical section at a time, and I always released it in a `finally` block so it is never left locked by mistake. The semaphore helped by making a CPU sleep when the ready queue is empty, instead of checking the queue again and again. I also learned that a critical section is just the small part of the code that touches shared data, and it should be kept short. One thing that surprised me was that my starter run still gave correct numbers, so a race condition does not always show up and a program can look correct while still being unsafe.

## Question 2: What was the most challenging part of this assignment?

> 💡 **TIP:** Pick **one** specific challenge (understanding why the starter failed, choosing the lock granularity, the initial value of the semaphore, the shutdown of the CPUs, Git, the video) and say *why* it was hard.

**Your Answer:** *(5-7 sentences)*

The hardest part for me was understanding the semaphore, especially its initial value and how the CPUs shut down at the end. It was difficult because the program was not crashing in my starter run, so I could not easily see where the problem was. I first thought the semaphore should start at the number of CPUs, because there are 4 CPUs. Then I understood that the semaphore counts the processes waiting in the ready queue, so it must start at 0 and go up by one for each `add()`. The shutdown was also tricky, because a CPU blocked in `acquire()` waits forever if nobody adds a process again. That is why the last CPU must release extra permits so all the waiting CPUs can wake up and finish. After I understood this, the three features made sense together.

## Question 3: How did you overcome the challenges you faced?

> 💡 **TIP:** Describe your method: reading the slides and the documentation, adding `System.out.println` to debug, running the program many times, re-reading the README, testing after each small change, asking for help.

**Your Answer:** *(5-7 sentences)*

I worked through the problem by reading the README and the Chapter 5 slides first, and then reading the full code from top to bottom. I checked the code in `ReadyQueue`, `SharedStats` and `CpuWorker` to find every place where shared data is read or changed. I made one feature at a time, and after each feature I ran the program and then made a Git commit. I tested the final version several times (at least 5 runs in a row) because a race condition may not appear in every run. I also saved the output of the original starter so I could compare it with my final output. The result showed that all four verification lines were correct in every run, and the program ended by itself without the watchdog.

## Question 4: Where can synchronization concepts be applied in real-world applications?

> 💡 **TIP:** Use real applications you know (banking and money transfers, ticket or seat booking, a shared counter on a website, a print queue, a database) and connect each one to what you built here (shared data, critical section, lock or semaphore).

**Your Answer:** *(5-7 sentences)*

Synchronization is useful in banking, ticket booking, websites and printers. Several threads or users may try to use the same data at the same time, for example two people paying from the same bank account or booking the last seat in a cinema. A lock can protect the account balance or the seat list, so only one person changes it at a time and no money or seat is lost or sold twice. This is the same idea as my `ReentrantLock` on the ready queue and on the counters. A semaphore can control how many users can use a limited resource, for example a print queue where a printer sleeps when there are no jobs and wakes up when a job arrives. This is the same as my CPUs, which wait on the semaphore when no process is ready. Without synchronization, these systems could show wrong totals, double bookings or lost data.

### Optional: What would you like to learn more about?

I would like to learn more about deadlock prevention and about the other classical problems, like readers-writers and dining philosophers.

### Optional: How confident do you feel about synchronization concepts now?

Intermediate. I understand race conditions, mutex locks and the counting semaphore well, but I need more practice with deadlock and with bounded-buffer problems.

### Optional: Feedback on the assignment

The assignment was helpful because I could see a real race condition and then fix it. It was medium difficulty, and the semaphore part was the hardest.

---

# Part C: Technical Answers (0.5 mark)

> 🛑 **STOP:** You cannot answer these questions without understanding the code. Re-read `SchedulerSimulationSync.java` and **run it** first. Your answers must reference **your own code and your own output** (your student ID makes your output and your expected values unique).
>
> ⚠️ **WARNING:** Each answer must be **3 to 5 sentences**, with specific examples from your code or output. Use correct terms: race condition, critical section, mutual exclusion, mutex lock, semaphore, busy waiting, deadlock, producer, consumer.
>
> 💡 **TIP:** Keep the output of the **original starter** and the output of your **final version** in text files or screenshots, so you can copy real snippets for Question 1.

## Question 1: Race Condition in Your Own Output

**Question**: Run the **original starter** (before any fix) and paste the **verification block** of that run. Which value was wrong (expected vs observed)? Explain **step by step**, with two named threads/CPUs, how **one lost update** happens on one of the shared variables (read, `RaceWindow.pause()`, write). Why can the same bug happen on a real machine even without `RaceWindow`, and why is it hard to detect?

> ⚠️ **WARNING:** The snippet must come from **your own run** (with your student ID), not from a classmate or from this README.
>
> 💡 **TIP:** Use a small timeline: *CPU-1 reads `contextSwitchCount` = 12 → CPU-2 reads 12 → CPU-1 writes 13 → CPU-2 writes 13 → one increment is lost.* If your starter run crashed before printing numbers, run it several times (or paste the exception and the watchdog message and explain it).

**Your Answer:** *(3-5 sentences)*

In my original starter run, the expected and observed values were the same: 20 context switches, 11 completed processes and 44321 ms of total service time. No value was wrong in that run, because the race condition did not happen to appear this time. A lost update could happen if CPU-1 reads `contextSwitchCount` = 12, CPU-2 reads the same value 12, and both write back 13, so one increment is lost. The same bug can happen on a real machine even without `RaceWindow`, because `count++` is really three steps (read, add, write) and the OS can switch threads between them. It is hard to detect because it depends on timing, so the program may give the correct result many times and fail only sometimes.

Verification block of the **original starter**:
```
Context switches (quanta executed)     expected 20       observed 20       ✔
Completed processes                    expected 11       observed 11       ✔
Total service time (ms)                expected 44321    observed 44321    ✔
Busy-waiting polls (must be 0)         expected 0        observed 0        ✔
```
This particular starter run passed; the synchronization races may not appear in every run.

Verification block of **my final version**:
```
Context switches (quanta executed)     expected 20       observed 20       ✔
Completed processes                    expected 11       observed 11       ✔
Total service time (ms)                expected 44321    observed 44321    ✔
Busy-waiting polls (must be 0)         expected 0        observed 0        ✔
```

**Explanation of the timeline:**
1. CPU-1 reads `contextSwitchCount` and gets 12.
2. CPU-1 reaches `RaceWindow.pause()` and waits for a short time.
3. During this pause, CPU-2 also reads `contextSwitchCount` and also gets 12.
4. CPU-1 wakes up and writes 12 + 1 = 13.
5. CPU-2 wakes up and also writes 12 + 1 = 13.
6. Two quanta were executed, but the counter only increased by one, so one update is lost and the final value is smaller than expected.

## Question 2: Critical Sections and Lock Granularity

**Question**: List the **critical sections** you protected (variables and methods) and the lock(s) you used. **Lock granularity:** did you use **one lock** for the three statistics or **one lock per variable**? Why, and what is the trade-off? Why is the **ready queue** protected by a **different** lock than the statistics? Explain how your solution provides **mutual exclusion**, and discuss **progress** and **bounded waiting** (a default `ReentrantLock` is not fair: what does that imply?).

> 💡 **TIP:** The three counters are independent: does updating `contextSwitchCount` need to block an update of `totalServiceTime`? Also think about what could go wrong (deadlock, or long waiting) if the queue lock and the statistics lock were the **same** lock and a thread held it while doing something slow.

**Your Answer:** *(3-5 sentences)*

I protected the ready queue and map with one `lock`, and I protected the three counters with three separate locks: `contextSwitchLock`, `completedProcessLock` and `serviceTimeLock`. I chose separate counter locks because the counters are independent, so updating one should not block an update of another, which gives more parallelism; the trade-off is more locks to manage. The queue has its own lock because it is a different resource, and one shared lock could make threads wait longer or cause a deadlock if a thread held it during a slow operation. Each lock is released in a `finally` block, and mutual exclusion is guaranteed because only the thread holding the lock can run that critical section. Progress is fine because a free lock can always be taken, but a default `ReentrantLock` is not fair, so in theory one thread could wait a long time (no strict bounded waiting), which is acceptable here because the critical sections are very short.

| Critical section (variable / method) | Lock used | Why it needs protection |
|---|---|---|
| `ReadyQueue.add()`, `poll()`, `processOf()`, `snapshot()` | `lock` | Protects the shared queue and map. |
| Context-switch counter updates and getter | `contextSwitchLock` | Prevents lost increments and protects reads. |
| Completed-process counter updates and getter | `completedProcessLock` | Prevents lost increments and protects reads. |
| Service-time accumulator updates and getter | `serviceTimeLock` | Prevents lost additions and protects reads. |

## Question 3: Busy Waiting vs Semaphore

**Question**: Describe the **busy waiting** of the starter and its cost (give the `Busy-waiting polls` number from your **starter** run). What does the **value of your semaphore** represent? What is its **initial value** and why? What is its value right after the `numProcesses` initial `add()` calls? Why does the last CPU call `release(totalCPUs)` at the end, and what would happen if it did not?

> 💡 **TIP:** Think about what a CPU does when the queue is empty in the starter, and what a CPU does in your final version (is it running, ready or blocked?). Also check what happens to a CPU blocked in `acquire()` when no process will ever be added again.

**Your Answer:** *(3-5 sentences)*

The starter uses busy waiting by checking the ready queue repeatedly when it is empty, which wastes CPU time; in my original run, the poll count was 0. My semaphore starts at 0 and counts ready processes: each `add()` releases one permit, and `take()` acquires one before calling `poll()`. After the 11 initial additions it has 11 permits, and when all processes finish the program releases `totalCPUs` (4) permits. Without that shutdown signal, CPUs blocked in `acquire()` would wait forever and the watchdog would stop the program.

## Question 4: Classical Problems and Deadlock

**Question**: The CPUs and the ready queue look like a classical synchronization problem of Chapter 5. **Name it**, and say who plays the **producer** and the **consumer** roles (careful: here the CPUs also re-enqueue processes). If the ready queue were **bounded** (capacity `K`), name the **three semaphores** you would need and their **initial values**. Describe a **deadlock scenario** that appears if a thread acquired the **mutex before** waiting on the semaphore (or if two locks were acquired in different orders), and say **which of the four necessary conditions** you would break to prevent it.

> 💡 **TIP:** Recall the bounded-buffer solution of the slides (`empty`, `full`, `mutex`) and the order of `wait()` calls in the producer and the consumer. For the deadlock, think about a producer that holds the mutex while waiting for a free slot that only a consumer (who needs the mutex) can create.

**Your Answer:** *(3-5 sentences)*

This is a producer-consumer (bounded-buffer) problem. The CPUs consume processes from the ready queue, and the main program (initial additions) and the CPUs themselves (when they put unfinished processes back after a quantum) act as producers. For a queue of size K, the semaphore values are `empty = K`, `full = 0` and `mutex = 1`. Deadlock could happen if a producer takes the mutex first and then waits on `empty` while the queue is full: the consumer needs the mutex to remove an item, so both wait forever. Always waiting on the semaphore first (`empty` or `full`) and only then taking the mutex prevents it, because it breaks the hold-and-wait condition.

**Classical problem and roles**:
The Producer-Consumer (Bounded-Buffer) problem. The CPUs are consumers (they take a process from the ready queue). The initial `add()` calls are producers, and a CPU also becomes a producer when it re-enqueues an unfinished process after its quantum.

**Semaphores for a bounded queue (name and initial value)**:
- `empty` = K (number of free slots)
- `full` = 0 (number of processes in the queue)
- `mutex` = 1 (protects the queue itself)

**Deadlock scenario and prevention**:
A producer does `wait(mutex)` first and then `wait(empty)` while the queue is full. It holds the mutex and waits for a free slot, but only a consumer can free a slot and the consumer needs the same mutex, so nobody can continue. To prevent it, always call `wait(empty)` / `wait(full)` before `wait(mutex)`, which breaks the **hold and wait** condition. For two locks, taking them in the same fixed order breaks **circular wait**.

## Summary

**Key concepts I understood through these questions:**
1. A race condition happens when threads change shared data at the same time and an update is lost.
2. A mutex lock gives mutual exclusion, and it must be released in `finally`.
3. A counting semaphore replaces busy waiting and counts the available processes.

**Concepts I need to study more:**
1. Deadlock prevention and the four necessary conditions.
2. Fair locks and bounded waiting.

---

# ✅ Final Checklist (complete before submitting)

> ⚠️ **WARNING:** Go through every line. Blackboard does not accept submissions after the deadline, which is **November 14, 2026**.

**Repository**
- [ ] Repository is **PUBLIC** (Settings → Danger Zone → Visibility)
- [ ] Repository is renamed to `OS-Assignment3-YourFirstName-YourLastName`
- [ ] GitHub account uses the university email (`@std.psau.edu.sa`)

**Code**
- [ ] Student ID is set in `SchedulerSimulationSync.java` (line 304)
- [ ] My code is based **only** on the starter of this repository (nothing copied from previous assignments)
- [ ] Code compiles and runs with no errors, and terminates by itself (no `⛔ WATCHDOG`)
- [ ] Feature 1 (ready queue lock), Feature 2 (statistics locks) and Feature 3 (semaphore, no busy waiting) all work
- [ ] **The four verification lines are ✔ in 5 consecutive runs**
- [ ] Every lock is released in a `finally` block
- [ ] `RaceWindow`, `Config`, the verification block and the watchdog are **unchanged**
- [ ] Each feature has clear comments

**Commits**
- [ ] **At least 4 meaningful commits, ideally 7 or more**
- [ ] **One commit per feature**
- [ ] Commits are spread over **different dates** (not all in the last hour)
- [ ] Everything is **pushed** to GitHub

**This file (`MY_WORK.md`)**
- [ ] Full name and student ID filled in at the top
- [ ] Development log has **5+ entries** on different dates
- [ ] Reflection: 4 questions, 5-7 sentences each
- [ ] Technical answers: 4 questions, 3-5 sentences each, with examples from **your** output (starter output **and** final output pasted in Question 1)
- [ ] No `[...]` placeholders left
- [ ] No section headers deleted

**Video**
- [ ] 2-3 minutes long, named `StudentID_Assignment3_Demo.mp4`
- [ ] Shows your name, ID, repository, 3 features (and your lock granularity choice), IDE execution with the verification block, one synchronization concept, and commit history
- [ ] Link is **public** (tested in an incognito window) and pasted in the **Video Link** section above

**Blackboard**
- [ ] Submit **only** the link to your public GitHub repository

> 🎯 **Good luck!** Start early, commit regularly, and make sure you can explain every line you submit.
