# Supervisor calls

SVC immediates observed in each module, with the number of call sites.
Names come from `3ds-Ghidra-Scripts-Java/LabelSVCFunctions.java`, the
same table the labelling script uses.

## loader

| svc | call sites |
|---|---|
| `0x32 (SendSyncRequest)` | 18 |
| `0x23 (CloseHandle)` | 8 |
| `0x28 (GetSystemTick)` | 2 |
| `0x3 (ExitProcess)` | 1 |
| `0x4a (AcceptSession)` | 1 |
| `0x4f (ReplyAndReceive)` | 1 |
| `0x2d (ConnectToPort)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x2 (QueryMemory)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x2b (GetProcessInfo)` | 1 |
| `0x73 (CreateCodeSet)` | 1 |
| `0x75 (CreateProcess)` | 1 |
| `0x1 (ControlMemory)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x3c (Break)` | 1 |
| `0x24 (WaitSynchronization1)` | 1 |

## pm

| svc | call sites |
|---|---|
| `0x32 (SendSyncRequest)` | 16 |
| `0x23 (CloseHandle)` | 9 |
| `0x79 (SetResourceLimitValues)` | 5 |
| `0x76 (TerminateProcess)` | 5 |
| `0x7c (KernelSetState)` | 3 |
| `0x24 (WaitSynchronization1)` | 3 |
| `0x19 (ClearEvent)` | 3 |
| `0x77 (SetProcessResourceLimits)` | 2 |
| `0x28 (GetSystemTick)` | 2 |
| `0x3 (ExitProcess)` | 1 |
| `0x4a (AcceptSession)` | 1 |
| `0x4f (ReplyAndReceive)` | 1 |
| `0x17 (CreateEvent)` | 1 |
| `0x78 (CreateResourceLimit)` | 1 |
| `0x2a (GetSystemInfo)` | 1 |
| `0x33 (OpenProcess)` | 1 |
| `0x2d (ConnectToPort)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x8 (CreateThread)` | 1 |
| `0x2 (QueryMemory)` | 1 |
| `0x60 (DebugActiveProcess)` | 1 |
| `0x2b (GetProcessInfo)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x18 (SignalEvent)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x12 (Run)` | 1 |
| `0x3c (Break)` | 1 |
| `0x9 (ExitThread)` | 1 |
| `0x35 (GetProcessId)` | 1 |
| `0x5 (SetProcessAffinityMask)` | 1 |
| `0x7 (SetProcessIdealProcessor)` | 1 |
| `0x27 (DuplicateHandle)` | 1 |
| `0x39 (GetResourceLimitLimitValues)` | 1 |

## pxi

| svc | call sites |
|---|---|
| `0x23 (CloseHandle)` | 12 |
| `0x24 (WaitSynchronization1)` | 8 |
| `0x32 (SendSyncRequest)` | 5 |
| `0x18 (SignalEvent)` | 2 |
| `0x3 (ExitProcess)` | 1 |
| `0x4a (AcceptSession)` | 1 |
| `0x2d (ConnectToPort)` | 1 |
| `0x13 (CreateMutex)` | 1 |
| `0x8 (CreateThread)` | 1 |
| `0x16 (ReleaseSemaphore)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x14 (ReleaseMutex)` | 1 |
| `0x25 (WaitSynchronizationN)` | 1 |
| `0x3c (Break)` | 1 |
| `0x17 (CreateEvent)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x2 (QueryMemory)` | 1 |
| `0x4f (ReplyAndReceive)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x50 (BindInterrupt)` | 1 |
| `0x9 (ExitThread)` | 1 |
| `0x2b (GetProcessInfo)` | 1 |
| `0x51 (UnbindInterrupt)` | 1 |
| `0x15 (CreateSemaphore)` | 1 |

## sm

| svc | call sites |
|---|---|
| `0x23 (CloseHandle)` | 6 |
| `0x3 (ExitProcess)` | 1 |
| `0x4a (AcceptSession)` | 1 |
| `0x4f (ReplyAndReceive)` | 1 |
| `0x2a (GetSystemInfo)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x2 (QueryMemory)` | 1 |
| `0x2b (GetProcessInfo)` | 1 |
| `0x48 (CreateSessionToPort)` | 1 |
| `0x27 (DuplicateHandle)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x16 (ReleaseSemaphore)` | 1 |
| `0x3c (Break)` | 1 |
| `0x15 (CreateSemaphore)` | 1 |
| `0x1 (ControlMemory)` | 1 |
| `0x35 (GetProcessId)` | 1 |
| `0x47 (CreatePort)` | 1 |

## fs

| svc | call sites |
|---|---|
| `0x32 (SendSyncRequest)` | 86 |
| `0x23 (CloseHandle)` | 10 |
| `0x18 (SignalEvent)` | 5 |
| `0xc (SetThreadPriority)` | 2 |
| `0x24 (WaitSynchronization1)` | 2 |
| `0x3 (ExitProcess)` | 1 |
| `0x49 (CreateSession)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x3c (Break)` | 1 |
| `0x4a (AcceptSession)` | 1 |
| `0x37 (GetThreadId)` | 1 |
| `0x25 (WaitSynchronizationN)` | 1 |
| `0x2d (ConnectToPort)` | 1 |
| `0x1 (ControlMemory)` | 1 |
| `0x8 (CreateThread)` | 1 |
| `0x4f (ReplyAndReceive)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x2 (QueryMemory)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x9 (ExitThread)` | 1 |
| `0x2b (GetProcessInfo)` | 1 |
| `0xb (GetThreadPriority)` | 1 |
| `0x27 (DuplicateHandle)` | 1 |
| `0x54 (FlushProcessDataCache)` | 1 |
| `0x57 (GetDmaState)` | 1 |
| `0x28 (GetSystemTick)` | 1 |
| `0x55 (StartInterProcessDma)` | 1 |
| `0x56 (StopDma)` | 1 |
| `0x53 (StoreProcessDataCache)` | 1 |

## Process9

| svc | call sites |
|---|---|
| `0x18 (SignalEvent)` | 4 |
| `0x23 (CloseHandle)` | 2 |
| `0x24 (WaitSynchronization1)` | 2 |
| `0xc (SetThreadPriority)` | 2 |
| `0x14 (ReleaseMutex)` | 1 |
| `0x28 (GetSystemTick)` | 1 |
| `0x54 (FlushProcessDataCache)` | 1 |
| `0x17 (CreateEvent)` | 1 |
| `0x1a (CreateTimer)` | 1 |
| `0xb (GetThreadPriority)` | 1 |
| `0x13 (CreateMutex)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0x3c (Break)` | 1 |
| `0x8 (CreateThread)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x25 (WaitSynchronizationN)` | 1 |
| `0x50 (BindInterrupt)` | 1 |
| `0x51 (UnbindInterrupt)` | 1 |
| `0x9 (ExitThread)` | 1 |
| `0x1b (SetTimer)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x1c (CancelTimer)` | 1 |
| `0x37 (GetThreadId)` | 1 |
| `0x19 (ClearEvent)` | 1 |
| `0x27 (DuplicateHandle)` | 1 |
| `0x57 (GetDmaState)` | 1 |
| `0x52 (InvalidateProcessDataCache)` | 1 |
| `0x55 (StartInterProcessDma)` | 1 |
| `0x56 (StopDma)` | 1 |
| `0x7c (KernelSetState)` | 1 |

