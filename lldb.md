```
$ lldb -- julia
(lldb) target create "julia"
Current executable set to 'julia' (x86_64).
(lldb) r
```

```
(lldb) bt
* thread #5, stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
  * frame #0: 0x000000011309fe4e
    frame #1: 0x00007fff5388aa55 CoreMIDI`LocalMIDIReceiverList::HandleMIDIIn(unsigned int, unsigned int, void*, MIDIPacketList const*) + 117
    frame #2: 0x00007fff5388a8da CoreMIDI`MIDIProcess::RunMIDIInThread() + 138
    frame #3: 0x00007fff5389bc8e CoreMIDI`XThread::RunHelper(void*) + 10
    frame #4: 0x00007fff5389fe7b CoreMIDI`CAPThread::Entry(CAPThread*) + 77
    frame #5: 0x00007fff7a6806c1 libsystem_pthread.dylib`_pthread_body + 340
    frame #6: 0x00007fff7a68056d libsystem_pthread.dylib`_pthread_start + 377
    frame #7: 0x00007fff7a67fc5d libsystem_pthread.dylib`thread_start + 13
```

```
(lldb) thread list
Process 10575 stopped
  thread #1: tid = 0x10949, 0x00007fff7a545ec2 libsystem_kernel.dylib`kevent + 10, queue = 'com.apple.main-thread'
  thread #2: tid = 0x10970, 0x00007fff7a545ec2 libsystem_kernel.dylib`kevent + 10
  thread #3: tid = 0x10972, 0x00007fff7a53b7c2 libsystem_kernel.dylib`mach_msg_trap + 10
  thread #4: tid = 0x10974, 0x00007fff7a544cee libsystem_kernel.dylib`__psynch_cvwait + 10
* thread #5: tid = 0x10976, 0x000000011309fe4e, stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
  thread #6: tid = 0x10975, 0x00007fff7a545562 libsystem_kernel.dylib`__workq_kernreturn + 10
```