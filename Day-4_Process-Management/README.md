# Day 4 – Linux Process Management

## Scenario
Investigate high CPU and memory usage, identify user and kernel processes consuming system resources, and improve system performance without affecting essential operating-system functions.

## Task 1 – Find User Processes Consuming the Most CPU and Memory
- Display all running processes.
- Identify processes owned by normal users.
- Find the highest CPU-consuming process.
- Find the highest memory-consuming process.
- Record username, PID, CPU percentage, memory percentage and command.
- Investigate whether the process is necessary.

## Task 2 – Identify Kernel Processes Consuming CPU and Memory
- Display all processes, including kernel threads.
- Identify kernel threads.
- Find kernel threads consuming the highest CPU.
- Observe their memory usage.
- Record process name, PID, CPU percentage and memory information.
- Explain why kernel threads should not be terminated manually.

## Task 3 – Optimize the System by Managing Less Important Processes
- Identify unnecessary user applications running in the background.
- Check whether they are actively needed.
- Stop unnecessary applications gracefully.
- Reduce CPU priority for less important background tasks.
- Verify CPU and memory usage after optimization.

## Task 4 – Practical Observation and Final Verification
Prepare an observation report containing:
- Highest CPU-consuming user process and PID.
- CPU usage percentage.
- Highest memory-consuming user process and PID.
- Memory usage percentage.
- Highest CPU-consuming kernel thread and PID.
- Kernel memory information.
- Process optimized and optimization method.
- Before-and-after system observations.

## Tools Used
- ps
- top
- free
- pgrep
- pidof
- kill
- nice
- renice

## Learning Outcomes
- Understand Linux process management.
- Monitor CPU and memory utilization.
- Identify user processes and kernel threads.
- Manage process priorities.
- Understand safe process optimization.
