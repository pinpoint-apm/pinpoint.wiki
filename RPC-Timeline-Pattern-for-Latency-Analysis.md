In Pinpoint APM, when a remote call (RPC) is slow, you can infer where the bottleneck is **just from how time is distributed across the CallStack**.
The key is **where** and **how much** the *Server active window* sits inside the *full client execution window (Client execute)*.

In the timelines below, the horizontal axis is time (left = call start, right = call end). The bars mean:

- `Client` row : the total call duration as measured from the client side (always full)
- `Server` row : the window where the server is actually active (request received ~ response)
- blank space in the `Server` row : inactive time such as waiting or network travel

---

## Pattern 1 — Connection delay before the server responds

**There are symptoms of connection delay.** Nothing happens for a while right after the call starts, and the server responds only later.

```text
        call start                                   call end
Client |################################################|
Server |                                   #########    |
        └──── waiting / pre-response ─────┘
```

**Diagnosis**

- The Server bar is pushed toward the **right end** of the timeline, with a long waiting window in front.
- In the Pinpoint timeline this shows up as a **large gap latency** — the gap between the client call start and the server span.
- It means time is being consumed *before* the server starts responding. The cause is not necessarily TCP connect alone; it can be backlog waiting, LB queuing, client-side retry, and other points, so check the items below together.
- Check whether other services that call the same target server show the same symptom. If a similar delay appears from other callers as well, the problem is likely in the server itself.

**Checklist / Remedies**

- Socket Option : `ConnectTimeout`, `Socket Backlog`
- WebServer : Apache, Nginx
- Network Switch : LoadBalancer(L4)
- Client characteristics : HttpClient's internal retry logic

---

## Pattern 2 — Slow network

**Both the request and response spend time in network travel.** The server processing itself is short, but latency is added before and after it.

```text
        call start                                   call end
Client |################################################|
Server |                   ##########                   |
        └── request send ──┘        └── response recv ──┘
```

**Diagnosis**

- The Server bar sits in the **middle**, with symmetric inactive (network) windows on both sides.
- The server processed quickly, but the data takes time to travel back and forth.

**Checklist / Remedies**

- Suspect a server located far away (e.g., overseas)
- Check network traffic and the physical location of the server
- Use HTTP KeepAlive and HTTP/2
- Use compression such as Gzip

---

## Pattern 3 — The target server is slow to process

**The server processing itself is slow.** The Server active window fills almost the entire Client window.

```text
        call start                                   call end
Client |################################################|
Server |  ############################################  |
          └──────── server processing (slow) ────────┘
```

**Diagnosis**

- The Server bar is nearly the same length as the Client bar, running from start to end.
- The bottleneck is the **target server's processing time**, not the network or the connection.

**Checklist / Remedies**

- A delay in the target server may **cascade into a full outage on the client side**
- Set a `Socket Timeout` to avoid waiting indefinitely
- Apply a Circuit breaker : e.g., Netflix Hystrix

---

## Pattern 4 — Reading additional data from the stream after the response

**The response payload is large.** The server responds quickly, but the call stays long because the client keeps reading the stream.

```text
        call start                                   call end
Client |################################################|
Server |  ############                                  |
          response    └──── reading stream (large) ────┘
```

**Diagnosis**

- The Server bar is **short and at the front**, followed by a long data-reading tail.
- Commonly seen with large file downloads and similar cases.

**Checklist / Remedies**

- This is usually **normal** behavior.
- If this situation actually causes problems, consider building a **dedicated server** for large transfers.

---

### Summary

| Pattern | Server position | Likely cause | Key remedy |
|---------|-----------------|--------------|------------|
| 1 | Far right (late start) | Delay before response (TCP connect, backlog, LB, retry…) | Check ConnectTimeout, Backlog, LB, retry |
| 2 | Middle (gaps on both sides) | Network round-trip latency | KeepAlive/HTTP2, compression, server location |
| 3 | Spans almost the whole window | Server processing delay | SocketTimeout, Circuit breaker |
| 4 | Short at front (long tail) | Large response stream | Usually normal; dedicated server if needed |

> Source: DEVIEW 2015 — Pinpoint, *RPC Timeline Pattern* (slides 109–112) &nbsp
https://www.slideshare.net/slideshow/164-pinpoint/52739426#109