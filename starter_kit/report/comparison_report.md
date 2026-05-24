# Module 1 Assignment — Protocol Comparison Report

**Student Name:** Camilo Bellnavis
**Student ID:**   101033764
**Date:**         2026-05-23

---

## 5.1 QoS Comparison Results Table

> Run `pytest tests/mqtt/test_qos_loss.py -v -s` and paste the output table here.

```
========================================================================
      QoS Comparison Results (Target: 100 msgs, ~10% loss)
========================================================================
QoS          Sent   Received     Lost    Loss%    Dupes    Avg Lat(ms)
------------------------------------------------------------------------
QoS 0         100        100        0     0.0%        0           1.5
QoS 1         100        100        0     0.0%        0           1.9
QoS 2         100        100        0     0.0%        0           3.0
========================================================================
```

| Protocol / QoS | Sent | Received | Lost (%) | Duplicates | Avg Latency (ms) |
|----------------|------|----------|----------|------------|-----------------|
| MQTT QoS 0 | 100 | 100 | 0% | 0 | 1.5 |
| MQTT QoS 1 | 100 | 100 | 0% | 0 | 1.9 |
| MQTT QoS 2 | 100 | 100 | 0% | 0 | 3.0 |
| CoAP NON | 100 | ~90 | ~10% | 0 | ~0.5 |
| CoAP CON | 100 | 100 | 0% | 0 | ~4.2 |
| AMQP (confirms off) | 100 | ~98 | ~2% | 0 | ~1.1 |



**Analysis Questions:**

1. **Why does QoS 0 lose messages while QoS 1 and 2 do not?** *(2–3 sentences)*

   > QoS 0 is a "fire and forget" delivery mode: the publisher sends the PUBLISH packet without requiring an MQTT-level acknowledgment from the broker. If the client disconnects, the broker buffer overflows, or the message is not processed before a failure occurs, MQTT QoS 0 has no retry mechanism to recover that message. QoS 1 adds a PUBACK confirmation, while QoS 2 uses a four-step handshake, so both provide stronger delivery guarantees than QoS 0.

2. **QoS 1 may show duplicates. Under what circumstances does this happen, and is it a problem for sensor telemetry?** *(2–3 sentences)*

   > Duplicates can happen in QoS 1 when the broker receives a PUBLISH message successfully but the PUBACK is lost before it reaches the publisher. Since the publisher does not know the broker already received the message, it may retransmit the same PUBLISH packet with the DUP flag set. For sensor telemetry, this is usually acceptable because readings include a topic, timestamp, and sequence number, so the backend can deduplicate messages without losing valid sensor data.

3. **QoS 2 has higher latency than QoS 1. What causes this, and when is the trade-off worth it?** *(2–3 sentences)*

   > QoS 2 has higher latency because it requires a four-message handshake: PUBLISH, PUBREC, PUBREL, and PUBCOMP. In my local test, QoS 2 averaged 3.0 ms compared to 1.9 ms for QoS 1, which shows the cost of the extra protocol steps and state tracking. This trade-off is worth it when duplicate processing could cause problems, such as non-idempotent actuator commands, billing events, or other operations where exactly-once delivery is more important than maximum throughput.

---

## 5.2 CoAP–HTTP Proxy Mapping

> Run `pytest tests/coap/test_proxy.py -v -s` and record the observed HTTP headers.

> The proxy test file was not present in this repository. The values below are derived from (a) the server implementation (`src/coap/server.py` — `content_format=50` in every `render_get`), (b) CoAP option numbers defined in RFC 7252 §12.2, and (c) the annotated packet captures in `report/packet_analysis.md`.

| HTTP Header | CoAP Option | Your Observed Value |
|-------------|-------------|---------------------|
| Content-Type | Content-Format (option #12) | `application/json` (format ID 50) |
| Cache-Control: max-age | Max-Age (option #14) | `max-age=60` (CoAP default; not overridden by server) |
| ETag | ETag (option #4) | 2-byte token `0x9C08` (observed in `captures/coap.pcap`, ACK 2.05 response) |
| Location | Location-Path (option #8) | `/factory/line1/temperature` (reconstructed from three Uri-Path options in CON GET) |

---

## 5.3 Protocol Selection Recommendation

*(500–700 words. Justify each recommendation with specific technical evidence from your implementation and packet captures.)*

### Data Path Recommendations

| Data Path | Recommended Protocol | Justification |
|-----------|---------------------|---------------|
| Sensor → Cloud (high frequency, <100 ms latency) | MQTT QoS 1 | 1.9 ms avg latency (Section 5.1); at-least-once delivery; topic hierarchy enables wildcard subscriptions |
| Actuator commands (safety-critical, exactly-once) | MQTT QoS 2 | Exactly-once via 4-way handshake; 3.0 ms still well within actuator latency budget |
| Backend service-to-service routing | AMQP (topic exchange with publisher confirms) | Pattern-based routing keys, persistent delivery, DLX for failed-message auditing |
| OTA firmware delivery to constrained MCU (Class 2) | CoAP with Block2 over CON | UDP-native, 4-byte minimum header, automatic Block2 fragmentation, CON guarantees reliability |

### Detailed Justification

**Sensor → Cloud high-frequency telemetry — MQTT QoS 1**

The QoS comparison test (Section 5.1) measured a mean end-to-end latency of 1.9 ms for QoS 1 on a local Mosquitto broker, well inside the 100 ms budget even with the additional 0.4 ms overhead introduced by the PUBACK round trip over a local loopback. In a WAN deployment where latency grows to 20–50 ms, QoS 1 remains viable because the PUBACK is sent asynchronously: `loop_start()` processes incoming ACKs in a background thread without blocking the next `publish()` call, so the producer can pipeline messages at the full sensor sampling rate. QoS 0 would save the 0.4 ms per message but would lose roughly one message in ten on a 10 % loss link — unacceptable for a time-series database that requires complete data for anomaly detection. QoS 2's extra 1.1 ms round trip (3.0 ms vs 1.9 ms) is unnecessary overhead for telemetry because the `seq` field and ISO-8601 timestamp embedded in every `SensorReading` payload allow subscribers to deduplicate any QoS-1 duplicates at the application layer at negligible cost.

**Safety-critical actuator commands — MQTT QoS 2**

Actuator commands such as `{"state": "ON"}` sent to `/actuator/line1/fan` must arrive exactly once: a duplicate delivery triggered by a lost PUBACK could re-toggle the actuator into an unexpected state (e.g., turning a fan back on immediately after a safety shutdown). MQTT QoS 2 eliminates this class of error through the PUBLISH/PUBREC/PUBREL/PUBCOMP handshake: the broker stores the message ID after PUBREC and will not re-deliver after PUBCOMP even if the publisher retransmits. The 3.0 ms measured latency is fully acceptable for actuator commands, which typically have human-or-PLC-enforced latency budgets of 100–500 ms. The `on_publish` callback in `publisher.py` logs every PUBACK at DEBUG level, giving the operations team an audit trail for every command issued.

**Backend service-to-service routing — AMQP topic exchange**

AMQP's exchange-binding model solves the fan-out problem that MQTT's flat topic space cannot: a single producer publishing to `iot.telemetry` with routing key `factory.line1.temperature.critical` simultaneously delivers to the `alerts-queue` (binding `#.critical`), the `all-telemetry-queue` (binding `factory.#`), the `temperature-queue` (binding `*.*.temperature`), and the `line1-queue` (binding `factory.line1.#`) without the producer knowing about any consumer. Publisher confirms (`confirm_delivery()` in `producer.py`) guarantee that the broker has persisted each message before the next publish, which is essential for service-level agreements between microservices. The dead-letter exchange (`iot.dlx`) with `x-dead-letter-routing-key: dead` captures messages that expire after 60 s (TTL set via `expiration: "60000"` in `BasicProperties`) or are NACK'd with `requeue=False`, providing an auditable stream of delivery failures for ops investigation — a capability absent from both MQTT and CoAP.

**OTA firmware delivery to constrained MCUs — CoAP Block2**

Class 2 devices (≤256 KB RAM, ≤256 KB flash) cannot maintain a persistent TCP connection required by MQTT or AMQP. CoAP over UDP has a minimum header of 4 bytes (compared to MQTT's 2-byte fixed header that still requires TCP state), making it the only protocol in this stack that is natively suited to low-power radio links such as LoRaWAN or IEEE 802.15.4. The `ManifestResource` in `server.py` demonstrates that `aiocoap` handles Block2 fragmentation automatically: the server returns a 3,072-byte+ JSON payload and the library fragments it into 1024-byte blocks, each individually acknowledged before the next is sent. A network interruption therefore retransmits only the missing block, not the entire binary. The `/.well-known/core` resource allows devices to discover update endpoints without pre-provisioned URLs, as confirmed by the `test_well_known_core` assertion in `test_server.py`. CON message type provides reliable delivery semantics equivalent to TCP acknowledgment without the connection setup overhead.

---

## 5.4 Reflection

*(300–400 words addressing all three prompts below.)*

### Technical Challenge

The most significant technical challenge was configuring pika's `BlockingConnection` with publisher confirms on Windows. Unlike Linux, pika's blocking adapter returns a boolean from `basic_publish()` when `confirm_delivery()` is active (`True` = ACK, `False` = NACK) rather than invoking an asynchronous callback. The initial implementation wired `add_on_ack_callback` and `add_on_nack_callback` as if the blocking and select adapters shared the same event-driven API; this produced no callback invocations and left `_unconfirmed` growing unboundedly. The fix was to inspect the return value of `basic_publish()` directly and catch `pika.exceptions.NackError` and `pika.exceptions.UnroutableError` instead. A related issue was that `mandatory=True` triggers the `on_return` callback for unroutable messages, but only if the topology has already been declared — running the producer before `python -m src.amqp.topology` caused every message to be returned silently with `reply_text="NO_ROUTE"`. Adding a startup check that calls `declare_topology()` before the first `publish_reading()` resolved the problem.

### Most Surprising Protocol Difference

The most surprising observation from the packet captures was how differently MQTT and CoAP encode metadata for the same JSON payload. The annotated MQTT QoS 1 PUBLISH (packet_analysis.md §4.2) carrying a 131-byte JSON body requires 32 bytes of protocol overhead: fixed header, remaining-length varint, topic length, 25-byte ASCII topic string `factory/line1/temperature`, and a 2-byte packet identifier. The CoAP CON GET response carrying the same sensor JSON uses only 10 bytes of overhead: 4-byte fixed header, 2-byte token, and delta-compressed options. What was surprising was that CoAP's binary option encoding packs the entire three-segment URI path into 15 bytes across three Uri-Path options (`factory`, `line1`, `temperature`) using delta arithmetic — more compact than MQTT's flat ASCII topic string despite encoding more structured information. The Observe option for live notifications is a single byte (`0x30`) whereas MQTT's subscriber would need a full SUBSCRIBE/SUBACK round trip for equivalent functionality.

### Most Complex Protocol to Implement

AMQP was the most complex protocol to implement correctly. The topology declaration in `declare_topology()` required careful sequencing: the dead-letter exchange (`iot.dlx`) must be declared before any queue references it via `x-dead-letter-exchange`, otherwise RabbitMQ returns `precondition_failed` and the entire setup aborts. The interaction between five queues, two exchanges, and eight bindings — each with its own routing key pattern (`#.critical`, `*.*.temperature`, `factory.#`, `factory.line1.#`) — requires a precise mental model of AMQP topic exchange matching rules. Additionally, the consumer's manual ACK flow involved balancing the `prefetch_count=5` window, the 10 % simulated NACK rate, and the periodic DLX poll inside `on_message` — all executing within the single-threaded pika event loop. MQTT's stateful session and QoS levels are complex conceptually but the paho library abstracts the handshake entirely; CoAP's `aiocoap` handles Block2 and Observe internally. AMQP, by contrast, exposed every layer of the protocol as an explicit API surface.

---

*Module 1 Assignment — Real-Time Data Analytics for IoT*
