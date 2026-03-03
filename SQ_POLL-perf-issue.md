Below you can find our unexpected findings after benchmarking asymmetric io_uring backend - using SQ_POLL leads to de-gradated performance for networking I/O.

## What is SQ_POLL

SQ_POLL is a io_uring feature that tells the kernel to create a special kernel polling thread for io_uring instance, which will continuously poll SQ for new submissions.

Instead of calling `io_uring_enter`, which is called internally by the by `liburing/io_uring_submit`, after submitting each batch of SQEs, the program can skip this syscall if the polling thread is running.

The polling thread is paused if there was not any new SQEs for some configurable peiod of time.

## Why bother

The asymmetric `io_uring` backend was intended to leverage `SQ_POLL`, with the expectation that the polling thread could be shared across multiple `io_uring` instances.

## Expectations

By using `SQ_POLL`, we anticipated improvements in both latency and throughput. The polling thread continuously checks the submission queue entries (SQEs), which inherently consumes CPU cycles due to busy-waiting when no work is available. This high CPU usage could potentially impact other threads running on the same core, particularly worker threads, which in our design are pinned to the same CPU.

However, worker threads are lightweight in terms of CPU consumption, and in practice, they are expected to be invoked infrequently. The assumption was that the `SQ_POLL` thread would immediately handle SQEs as they arrive, providing low-latency processing—though in reality.

## Code

You can find the current version of the code probably [here](https://github.com/pixelkubek/seastar/tree/feat/introduce-asymmetric-iouring-backend). Please note that this is an ongoing project, thus, some of the info from here might be outdated.

## Solution overview



## Performance

In our Benchmarks we've find out that with the increasing ratio of `io_uring` per CPU, the worse this design behaves.

## Setup

- each shard is pinned to a seperate cpu (not vcpu)
- there is 1 worker CPU per n number of shard.
  - apart from N CPUs for shards, N+1th CPU/vCPU is used for `sq_thread_cpu` and workers' affinity
  - see [IORING_SETUP_SQPOLL](https://man7.org/linux/man-pages/man2/io_uring_setup.2.html) and [io_uring_register_iowq_aff](https://man7.org/linux/man-pages/man3/io_uring_register_iowq_aff.3.html)

### With SQ_POLL

#### 1 shard, 1 worker CPU

In this scenario, asymmetric `io_uring` backend is on pair with other implementations.

##### io_tester overwrite 128KB parallelism 20

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/fa1f2f03-eaf8-4f40-9ba3-aeae01350e31" />

##### rpc_tester rpc_streaming unidirectional 128kB parallelism 1

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ce2637d0-15a8-4f52-9a83-ca5b62427e15" />

#### 7 shards, 1 worker CPU

##### io_tester overwrite 128KB parallelism 20

Disk I/O still seems to perform really well here

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/d0e5acc1-8b8f-46d9-935c-d0cfb5af71eb" />

##### rpc_tester rpc_streaming unidirectional 128kB parallelism 1

Networking I/O via rpc implementation performs here much worse (per shard)

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/315fe356-7b58-48ed-b8aa-79738a87b2ce" />

### Comparison

| CPUs | benchmark | stats | with SQ_POLL | without SQ_POLL |
| --- | --- | --- | --- | --- |
| 1 shard + 1 CPU | io_throughput_writes | IOPS | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d489879a-7084-436a-9e3e-be897fb9dfa3" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/496eec82-7117-4b41-b5dc-c55ada9d7fba" />|
| 1 shard + 1 CPU | io_latency_reads | p0.5 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/729eaf23-ca26-4e57-aad8-0ce1d54b23f5" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/3a16fc70-e862-46a0-a68b-d22342cce272" />|
| 1 shard + 1 CPU | io_latency_reads | p0.99 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/eaddc3dc-654a-4f03-b3aa-50dfd2977f86" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/040420f0-edac-4f34-b912-ce8dce8223a3" /> |
| 1 shard + 1 CPU | io_latency_reads | p0.999 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/6a9c07d6-b5a6-4e31-b396-2e1fb61c7556" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/9e169d36-fc98-402f-8021-136d299befff" />|
| 1 shard + 1 CPU | rpc_throughput_uni_128kB | Messages | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/de37c9d9-6919-4b9e-a34b-3b9873b3a5ba" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/f39d83ec-7711-4143-afab-9168249a6c17" />|
| 1 shard + 1 CPU | rpc_latency_write_16kB | p0.5 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/28df380f-5c46-41bd-8cec-8c3769200d44" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/643a10fc-9152-4307-844d-60b1fd8ef05a" />|
| 1 shard + 1 CPU | rpc_latency_write_16kB | p0.99 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/c0dfbfc3-2e99-4711-9e14-a4ef21b2004c" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/6f89dd7a-d740-4311-83f6-bd30b594eec6" />|
| 1 shard + 1 CPU | rpc_latency_write_16kB | p0.999 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/e80ee9b8-207d-4d22-89bf-966ae498ada5" />|<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d196421e-486c-4b6f-ae6f-ea4184f7d6e4" />|
| 7 shard + 1 CPU | io_throughput_writes | IOPS | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/b3de9331-301f-464c-b7c8-0ff0a3cb78b3" />|<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/c3018f17-0860-4172-844f-1547efcc36a7" />|
| 7 shard + 1 CPU | io_latency_reads | p0.5 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/38c91061-0edf-41df-a1a8-e365b52a4420" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/0f4ecd0d-4477-4f81-91cf-d12f6f4a42ef" />|
| 7 shard + 1 CPU | io_latency_reads | p0.99 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/b7aed023-f337-4434-a834-0c994789d66e" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/f94310cd-7439-45da-b66b-45b56524cb1d" /> |
| 7 shard + 1 CPU | io_latency_reads | p0.999 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/e939d04a-dc98-4dca-a985-aaf924f2679b" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/39ee59fe-8dec-4d47-932e-47fc2bfc63b0" />|
| 7 shard + 1 CPU | rpc_throughput_uni_128kB | Messages | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/a7b2b5e1-eba9-41dc-b567-023b93366e4d" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/0438b6ee-f55b-44eb-be69-1059270e38e3" />|
| 7 shard + 1 CPU | rpc_latency_write_16kB | p0.5 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/f49a8e51-6afb-445a-bbd7-a3420e0b905c" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/a3024fc2-6927-4944-a933-dd4174865682" />|
| 7 shard + 1 CPU | rpc_latency_write_16kB | p0.99 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/59fd311b-0afb-4b5e-8cd8-fcb599d2065b" />| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/219e957c-7e98-432b-bae9-f76600f81d1c" />|
| 7 shard + 1 CPU | rpc_latency_write_16kB | p0.999 latencies | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/a13117ad-f59e-4908-b67b-e809ec7de59c" />|<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/ce2f1e9b-7a61-4d2b-a49c-63ae754692d6" />|

## Benchmarks

- used [`io_tester`](https://github.com/scylladb/seastar/blob/master/apps/io_tester/io_tester.cc) and [`rpc_tester`](https://github.com/scylladb/seastar/blob/master/apps/rpc_tester/rpc_tester.cc) with various suites. 
- nightly, **on a shared machine**, which might have skewed the results.
- multiple iterations were run. Bars are the mean value, error bars are std_dev.
- networking was tested on the loopback interface.
- run on: potwor2 machine, below you can find some of it's properties.

### vCPUs

Benchmarks were also run, with `sq_thread_cpu` and workers' affinity pinned to vCPU, not real CPU. They can be found among other results.

### Full results
[nopoll-all.zip](https://github.com/user-attachments/files/25725801/nopoll-all.zip)
[poll-all.zip](https://github.com/user-attachments/files/25725803/poll-all.zip)

## Questions

- is `sq_thread` somehow starving the workers?
- maybe we're hitting maximum number of workers, especially the unbounded ones?
  - https://blog.cloudflare.com/missing-manuals-io_uring-worker-pool/
