# Linux Backends, Event Loop & Profiling (VSecSim)

Everything here lives in `hal/backends/linux/` (or Linux-only tooling). Nothing in this file may be
included from the simulation core (SRS P1 / NFR-6).

## RAII for kernel resources

```cpp
// hal/backends/linux/unique_fd.hpp
class UniqueFd {
public:
    UniqueFd() noexcept = default;
    explicit UniqueFd(int fd) noexcept : fd_(fd) {}
    ~UniqueFd() { reset(); }
    UniqueFd(const UniqueFd&) = delete;
    UniqueFd& operator=(const UniqueFd&) = delete;
    UniqueFd(UniqueFd&& o) noexcept : fd_(std::exchange(o.fd_, -1)) {}
    UniqueFd& operator=(UniqueFd&& o) noexcept {
        if (this != &o) { reset(); fd_ = std::exchange(o.fd_, -1); }
        return *this;
    }
    [[nodiscard]] int get() const noexcept { return fd_; }
    explicit operator bool() const noexcept { return fd_ >= 0; }
    void reset() noexcept { if (fd_ >= 0) { ::close(fd_); fd_ = -1; } } // never retry close() on EINTR (Linux)
private:
    int fd_ = -1;
};

[[noreturn]] inline void throwErrno(const char* what, std::string_view iface = {}) {
    throw std::system_error(errno, std::generic_category(),
                            std::string(what) + (iface.empty() ? "" : " (" + std::string(iface) + ")"));
}
```

- Open every fd with `SOCK_CLOEXEC`/`O_CLOEXEC` and `SOCK_NONBLOCK`/`O_NONBLOCK`.
- Retry `read`/`recv`/`send`/`epoll_wait` on `EINTR`; treat `EAGAIN`/`EWOULDBLOCK` as "no data".
- Start-up failures → typed errors (`InterfaceError`, `TransportError`) carrying `errno` text and the interface name.

## Event loop, timing & signals

- **I/O:** one `epoll` per I/O thread; choose edge- or level-triggered per fd and be consistent; drain to `EAGAIN`.
  Batch with `recvmmsg`/`sendmmsg` when throughput matters.
- **Wake / stop:** an `eventfd` in the epoll set implements `interrupt()` and shutdown — no sleep-polling.
  `std::jthread` + `std::stop_callback` writes to the eventfd.
- **Fixed-step scheduler (FR-1/2):** `timerfd_create(CLOCK_MONOTONIC, TFD_CLOEXEC|TFD_NONBLOCK)` armed with
  `TFD_TIMER_ABSTIME` and absolute deadlines (no drift). The 8-byte expiration count > 1 means overrun → count and report.
  Free-run skips the timer; single-step waits on an eventfd.
- **Signals:** block `SIGINT`/`SIGTERM` with `pthread_sigmask` before creating threads; read them from a `signalfd`.
  Ignore `SIGPIPE` or send with `MSG_NOSIGNAL`.
- **Hot path:** the single sim thread owns state; I/O threads hand frames over bounded SPSC queues
  (see `concurrency.md`); overflow is counted, never blocks the sim thread. Async logging off the sim thread.
- **Optional real-time tuning** (opt-in, off by default, never needed for correctness):
  `SCHED_FIFO` via `pthread_setschedparam` when `CAP_SYS_NICE` is present (else warn and continue),
  `pthread_setaffinity_np` to pin the sim thread, `mlockall(MCL_CURRENT|MCL_FUTURE)` if `RLIMIT_MEMLOCK` allows.
  PREEMPT_RT lowers jitter but is not assumed.

## Plug-ins as shared objects

- Build as CMake `MODULE` libraries, `-fvisibility=hidden -fvisibility-inlines-hidden`.
- Export one `extern "C"` entry point with an ABI version, e.g.
  `extern "C" VSECSIM_EXPORT const PluginInfo* vsecsim_plugin_v1(const HostApi* host);`
- `dlopen(path, RTLD_NOW | RTLD_LOCAL)`; report `dlerror()`; RAII handle; destroy every object the plug-in
  created **before** `dlclose`.
- No exceptions or STL types across the C boundary — plain structs, function pointers, error codes.
  The plug-in then registers into `SourceAdapterRegistry` / `CanTransportRegistry` / `InterfaceBindingRegistry`.
- Core links with `-Wl,--no-undefined`; plug-ins with `-Wl,--as-needed`.

## SocketCAN

```cpp
UniqueFd s{::socket(PF_CAN, SOCK_RAW | SOCK_NONBLOCK | SOCK_CLOEXEC, CAN_RAW)};
if (!s) throwErrno("socket(PF_CAN)");
const unsigned idx = ::if_nametoindex(channel.c_str());
if (idx == 0) throw InterfaceError("CAN interface not found: " + channel);
requireVirtualLink(channel);              // NFR-9: netlink IFLA_INFO_KIND must be vcan/vxcan
if (fdEnabled) {
    int on = 1;
    if (::setsockopt(s.get(), SOL_CAN_RAW, CAN_RAW_FD_FRAMES, &on, sizeof on) < 0) throwErrno("CAN_RAW_FD_FRAMES", channel);
}
sockaddr_can addr{}; addr.can_family = AF_CAN; addr.can_ifindex = static_cast<int>(idx);
if (::bind(s.get(), reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) throwErrno("bind", channel);
```

- **CAN FD:** check MTU with `SIOCGIFMTU` (`CAN_MTU` 16 vs `CANFD_MTU` 72); reject FD config on a classic link;
  handle both read sizes. Convert `can_frame`/`canfd_frame` ↔ `CanFrame` with `std::memcpy` only.
- **Filters:** kernel-side `CAN_RAW_FILTER` (and `CAN_INV_FILTER`) instead of user-space filtering;
  `CAN_RAW_ERR_FILTER` to surface bus-off / error-passive.
- **Echo:** set `CAN_RAW_LOOPBACK` and `CAN_RAW_RECV_OWN_MSGS` deliberately so replay and Gateway sharing a
  `vcan` don't consume their own frames (feedback-loop rule, CFG-SW-03).
- **Timestamps:** `SO_TIMESTAMPNS` / `SO_TIMESTAMPING` via `recvmsg` cmsgs — for latency reports only, never sim decisions (P4).
- **Back-pressure:** `ENOBUFS` = TX queue full → `Busy`/retry per `transmit_failure` config, not fatal.
  Document `ip link set vcan0 txqueuelen 1000`; size `SO_RCVBUF` for bursts.
- **Higher layers:** prefer kernel `CAN_ISOTP` (UDS/OBD, kernel ≥ 5.10), `CAN_BCM` (cyclic), `CAN_J1939` behind
  the same HAL interfaces, with user-space fallback.
- **vxcan pairs** connect isolated instances across network namespaces.

```sh
sudo modprobe vcan                 # ISO-TP: sudo modprobe can-isotp
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 mtu 72      # CAN FD
sudo ip link set up vcan0
candump -td -x vcan0               # verify; also cansniffer, cangen, canplayer, isotpsend/isotprecv
```

Captures must stay `candump`/pcap compatible (IF-9); check with `tshark -i vcan0`.

## TUN/TAP, sockets, netlink

- `open("/dev/net/tun", O_RDWR | O_CLOEXEC | O_NONBLOCK)` + `ioctl(TUNSETIFF)` with `IFF_TUN` or `IFF_TAP`
  and `IFF_NO_PI` (`IFF_MULTI_QUEUE` for parallel readers). No `TUNSETPERSIST` unless configured; remove
  interfaces the sim created.
- Configure links/addresses via rtnetlink (libmnl or a thin wrapper), not by shelling out to `ip`.
- Raw L2 (IF-8): `AF_PACKET`/`SOCK_RAW` bound to the TAP; `PACKET_MMAP` (TPACKET_V3) for throughput.
- UDP/TCP (SOME/IP, DoIP): non-blocking, same epoll loop; `SO_REUSEADDR`, `MSG_NOSIGNAL`, `TCP_NODELAY` for DoIP.

## Privileges & isolation (NFR-9, FR-35)

- Never require root. Grant `cap_net_admin` (+ `cap_net_raw` for AF_PACKET) with `setcap`, or pre-create
  interfaces; drop capabilities after setup (libcap-ng / `prctl`). On `EPERM`, name the missing capability.
- Verify link **kind** with netlink (`IFLA_LINKINFO` → `IFLA_INFO_KIND` ∈ {`vcan`, `vxcan`, `tun`}) before
  binding; refuse physical `can`/Ethernet unless explicitly allowed in config.
- One **network namespace** per parallel instance (`ip netns add simN`, `unshare -n`, or `setns` in a launcher)
  with its own `vcan`/TAP. Tests can use `unshare -rn` for an unprivileged user+net namespace where the kernel allows.

## Debugging & profiling on Linux

| Need | Tool |
|---|---|
| Deterministic replay of a failing run | `rr record ./vehicle_sim …` → `rr replay` |
| CPU hot spots | `perf stat`, `perf record -g --call-graph=fp` (+ flame graph); build `linux-relwithdebinfo` with frame pointers |
| Heap growth / NFR-2 (< 2 GB) | `heaptrack`, Valgrind `massif`; `VmRSS`/`VmHWM` from `/proc/self/status` in benchmarks |
| Memory errors in plug-in loading | Valgrind memcheck (in addition to ASan) |
| Syscall problems | `strace -f -e trace=network,ioctl` |
| Latency outliers | `bpftrace` on `sendmsg`/`recvmsg`, `perf sched` |
| GL view on Mesa | `glxinfo -B`; CI with `llvmpipe` via EGL surfaceless or `xvfb-run` |

## CI on Linux

- Ubuntu runners: `apt install can-utils linux-modules-extra-$(uname -r)` then `sudo modprobe vcan`.
  If that fails, kernel-labelled tests (`ctest -L socketcan`, `-L tuntap`) **skip** and are listed as unverified.
- Matrix: GCC + Clang × Debug/Release, plus `asan`, `tsan` jobs; a `windows-msvc` job only compiles core + loopback.
