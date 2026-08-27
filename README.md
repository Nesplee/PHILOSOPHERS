<div align="center">
  <img src=".assets/banner.png" width="100%" alt="philosophers banner" />

  <p>
    <b>The dining philosophers problem, solved with POSIX threads: N philosophers, N forks, and a monitor thread watching for starvation in real time.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
    <img src="https://img.shields.io/badge/Norminette-passing-2ea44f?style=for-the-badge" alt="Norm passing" />
    <img src="https://img.shields.io/badge/grade-100%2F100-5ec8c5?style=for-the-badge" alt="Grade 100/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Project%20Structure-2b3137?style=flat-square" alt="Project Structure" />
    <img src="https://img.shields.io/badge/-Function%20Reference-2b3137?style=flat-square" alt="Function Reference" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

`N` philosophers sit around a table with exactly `N` forks between them. Each one alternates
between thinking, eating, and sleeping, but eating requires picking up both the fork to their
left and the fork to their right; a philosopher who can't get both forks in time starves.
Every philosopher runs on its own thread, every fork is a mutex, and a separate monitor
thread watches every philosopher's last meal time to detect death the instant it happens,
not on the next polling pass.

The core difficulty isn't threading syntax, it's avoiding deadlock (every philosopher picking
up their left fork at once and waiting forever for their right) without introducing a data
race in the process.

**[Read the full subject](.assets/Philo.en.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

- **One thread per philosopher, one mutex per fork.** Each philosopher's routine loops through think/eat/sleep independently; forks are shared `pthread_mutex_t` locks, so only one philosopher can hold a given fork at a time.
- **A dedicated monitor thread checks for death continuously.** Rather than having each philosopher check its own timeout, `monitor_routine` polls every philosopher's last meal time in a tight loop, so a death is reported within milliseconds of actually happening.
- **An even/odd fork-pickup order avoids the classic deadlock.** Odd-numbered philosophers pick up their left fork first, but even-numbered ones pause briefly before picking up any fork, breaking the symmetric "everyone grabs left, waits for right" deadlock.
- **The single-philosopher edge case is handled explicitly.** With only one philosopher, there's only one fork, so `handle_single_philo` takes it, waits out the death timer, and never tries to pick up a second fork that doesn't exist.
- **Optional `must_eat` count for a clean exit.** If the argument is provided, the monitor stops the simulation as soon as every philosopher has eaten enough times, rather than only stopping on death.
- **A dedicated write mutex keeps status logs from interleaving.** Every state change (`is eating`, `is sleeping`, `died`) is printed through the same lock, so log lines from different threads never garble together mid-line.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

```bash
make        # builds philo
make clean  # removes object files
make fclean # removes object files and the philo binary
make re     # fclean + all
```

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [must_eat_count]

# 5 philosophers, die after 800ms without eating, eat for 200ms, sleep for 200ms
./philo 5 800 200 200
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

The subject's real test isn't "does it run", it's "does it never deadlock and never report
a death late."

> [!NOTE]
> **Every shared value is read and written behind a mutex.** `last_meal`, `dead`, and each philosopher's meal count are all guarded (`dead_mutex`); reading a philosopher's last meal time without the lock while another thread updates it is a data race, even if it "usually" works.

> [!IMPORTANT]
> **The even/odd pickup order exists specifically to prevent deadlock.** Without staggering when even-numbered philosophers start reaching for a fork, every philosopher can pick up their left fork simultaneously and block forever waiting for their right.

> [!TIP]
> **The monitor thread runs independently of the philosophers, not embedded in their loop.** Checking for death only inside each philosopher's own `eat`/`sleep` cycle would miss a philosopher stuck waiting on a fork, since that philosopher's own loop is what's blocked.

> [!WARNING]
> **A single philosopher can never eat, and the implementation has to know that.** With one philosopher there's only one fork; the routine has to take that one fork, hold it until the death timer expires, and exit, rather than deadlocking on a second fork that was never allocated.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="project-structure"></a>
<h2 align="center">Project Structure</h2>

```text
PHILOSOPHERS/
├── philosophers.h    # t_config / t_fork / t_philo structs and prototypes
├── main.c            # Entry point: parse, init, spawn threads, join
├── init.c            # Struct setup, fork/philosopher allocation, thread creation
├── routine.c         # Each philosopher's think/eat/sleep loop
├── monitoring.c       # Death and must-eat-count detection
├── parse.c           # Argument parsing and validation
├── utils.c           # Timing helpers and status logging
├── Makefile          # all / clean / fclean / re
└── .assets/          # Subject PDF, banner, grade screenshot
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="function-reference"></a>
<h2 align="center">Function Reference</h2>

<table width="100%">
<tr><th width="26%">Function</th><th>Purpose<img src=".assets/spacer.png" width="900" height="1" alt="" /></th></tr>
<tr><td colspan="2" align="right"><img src=".assets/badges/init.png" height="22" alt="Initialization" /></td></tr>
<tr><td align="center"><a href="init.c"><code>init_all</code></a></td><td>Allocates and initializes the config, forks, and philosophers</td></tr>
<tr><td align="center"><a href="init.c"><code>create_threads</code></a></td><td>Spawns one thread per philosopher plus the monitor thread</td></tr>
<tr><td align="center"><a href="init.c"><code>cleanup</code></a></td><td>Destroys every mutex and frees allocated memory</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/routine.png" height="22" alt="Routine" /></td></tr>
<tr><td align="center"><a href="routine.c"><code>philo_routine</code></a></td><td>Each philosopher's main think/eat/sleep loop</td></tr>
<tr><td align="center"><a href="routine.c"><code>take_forks</code></a></td><td>Locks both forks in the deadlock-avoiding order</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/monitoring.png" height="22" alt="Monitoring" /></td></tr>
<tr><td align="center"><a href="monitoring.c"><code>monitor_routine</code></a></td><td>Continuously checks every philosopher for death or completion</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/parsing-utils.png" height="22" alt="Parsing & Utils" /></td></tr>
<tr><td align="center"><a href="parse.c"><code>parse_args</code></a></td><td>Validates and converts the command-line arguments</td></tr>
<tr><td align="center"><a href="parse.c"><code>ft_usleep</code></a></td><td>Precise sleep loop, more accurate than a single <code>usleep</code> call</td></tr>
<tr><td align="center"><a href="utils.c"><code>get_current_time</code></a></td><td>Returns the current time in milliseconds</td></tr>
<tr><td align="center"><a href="utils.c"><code>print_status</code></a></td><td>Logs a philosopher's state change under the write mutex</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>POSIX threads: creation, joining, and shared state</td><td align="center">Unix</td></tr>
<tr><td>Mutex-based synchronization and deadlock avoidance</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Designing a monitor thread for real-time constraint checking</td><td align="center">Rigor</td></tr>
<tr><td>Precise timing without busy-waiting the CPU</td><td align="center">Imperative Programming</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/100.png" alt="philosophers grade" width="220px" />
  <br/>
  <sup><i>Validated on February 6, 2025, ~45 hours</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
