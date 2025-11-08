## System Call: Trace

### Description

The idea of syscall `trace` implementation is to store a per‑process bitmask of syscalls to trace so that whenever the traced syscall returns,the kernel print information about this.

The relevent components:
    - **struct proc**: holds per‑process data. To trace per process I add `mask` here. Also matters for inheritance (`fork()`/`kfork()`).
    - **syscallnames**: save the name of syscalls to produce friendly trace output
    - **trapframe**: on RISC‑V the syscall number is passed in `a7` and the return value is returned in `a0`. It's also used to produce friendly trace output

### Issue

At first I tried to implement a 64-bit `mask` so the syscall could support more syscalls in the future. However, xv6's syscall argument helper only retrieves 32-bit integers

```c
void
argint(int n, int *ip)
{
  *ip = argraw(n);
}
```

Because the kernel, `trace` cannot accept more than 32-bits interger, so the recommended solution is  changing the number of arguments: `trace mask[0] mask[1] ... program [args...]`
