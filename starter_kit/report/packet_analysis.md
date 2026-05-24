# Module 1 Assignment — Packet Analysis
## Task 4: Wire-Level Protocol Annotation

The following annotations were completed from the captured files:

- `captures/mqtt.pcap`
- `captures/coap.pcap`
- `captures/amqp.pcap`

> Note: The assignment PDF marks AMQP as ignored in some sections. I still included the AMQP capture annotations as optional supporting evidence.

---

## 4.2 MQTT Packet Annotations

### CONNECT Packet

**Capture used:** `captures/mqtt.pcap`  
**Observed MQTT packet:** CONNECT from publisher client to Mosquitto broker  
**Raw MQTT CONNECT bytes:**

```text
10 45 00 04 4D 51 54 54 04 2C 00 3C 00 1A
73 6D 61 72 74 66 61 63 74 6F 72 79 2D 70
75 62 6C 69 73 68 65 72 2D 30 30 31 00 14
66 61 63 74 6F 72 79 2F 6C 69 6E 65 31 2F
73 74 61 74 75 73 00 07 6F 66 66 6C 69 6E 65
```

| Field | Offset (bytes) | Raw Hex | Decoded Value |
|-------|---------------|---------|---------------|
| Frame type + flags (byte 1) | 0 | `10` | Type=CONNECT (`0001`), flags=`0000` |
| Remaining length (byte 2) | 1 | `45` | 69 bytes |
| Protocol name length | 2–3 | `00 04` | 4 |
| Protocol name | 4–7 | `4D 51 54 54` | `MQTT` |
| Protocol version | 8 | `04` | 4, MQTT 3.1.1 |
| Connect flags | 9 | `2C` | Binary `00101100`; see breakdown below |
| Keep-alive | 10–11 | `00 3C` | 60 seconds |
| Client ID length | 12–13 | `00 1A` | 26 bytes |
| Client ID | 14–39 | `73 6D 61 72 74 66 61 63 74 6F 72 79 2D 70 75 62 6C 69 73 68 65 72 2D 30 30 31` | `smartfactory-publisher-001` |

**Connect Flags byte breakdown:** `0x2C = 00101100`

| Bit | Name | Value | Meaning |
|-----|------|-------|---------|
| 7 | Username flag | 0 | No username included |
| 6 | Password flag | 0 | No password included |
| 5 | Will retain | 1 | Last Will message is retained |
| 4–3 | Will QoS | `01` | Last Will uses QoS 1 |
| 2 | Will flag | 1 | Last Will and Testament is enabled |
| 1 | Clean session | 0 | Persistent session enabled (`clean_session=False`) |
| 0 | Reserved | 0 | Reserved bit correctly set to 0 |

The CONNECT packet confirms that the MQTT publisher used a persistent session and configured a retained Last Will message for the line status topic.

---

### QoS 1 PUBLISH Packet

**Capture used:** `captures/mqtt.pcap`  
**Observed MQTT packet:** QoS 1 PUBLISH from publisher client to Mosquitto broker  
**Topic:** `factory/line1/temperature`  
**Raw MQTT PUBLISH bytes, beginning of packet:**

```text
32 A0 01 00 19 66 61 63 74 6F 72 79 2F 6C 69 6E 65 31 2F 74
65 6D 70 65 72 61 74 75 72 65 00 03 7B 22 6C 69 6E 65 22 3A
20 22 6C 69 6E 65 31 22 2C 20 22 73 65 6E 73 6F 72 22 3A 20
22 74 65 6D 70 65 72 61 74 75 72 65 22 ...
```

| Field | Offset (bytes) | Raw Hex | Decoded Value |
|-------|---------------|---------|---------------|
| Fixed header byte 1 | 0 | `32` | Type=PUBLISH (`0011`), DUP=0, QoS=`01`, RETAIN=0 |
| Remaining length | 1–2 | `A0 01` | 160 bytes |
| Topic length | 3–4 | `00 19` | 25 bytes |
| Topic string | 5–29 | `66 61 63 74 6F 72 79 2F 6C 69 6E 65 31 2F 74 65 6D 70 65 72 61 74 75 72 65` | `factory/line1/temperature` |
| Packet Identifier | 30–31 | `00 03` | 3 |
| Payload | 32–… | `7B 22 6C 69 6E 65 22 3A ...` | JSON sensor reading |

**Fixed header byte 1 bit expansion:** `0x32 = 00110010`

| Bits 7–4 (packet type) | Bit 3 (DUP) | Bits 2–1 (QoS) | Bit 0 (RETAIN) |
|------------------------|-------------|----------------|----------------|
| `0011` = PUBLISH (3) | `0` = not duplicate | `01` = QoS 1 | `0` = not retained |

**Payload decoded:**

```json
{"line": "line1", "sensor": "temperature", "value": 67.619, "unit": "C", "timestamp": "2026-05-24T01:37:46.025700+00:00", "seq": 1}
```

This packet is a QoS 1 PUBLISH because the fixed header byte is `0x32`. QoS 1 requires the broker to respond with a PUBACK containing the same Packet Identifier.

---

### PUBACK Packet

**Capture used:** `captures/mqtt.pcap`  
**Corresponding PUBACK bytes:**

```text
40 02 00 03
```

| Field | Offset | Raw Hex | Decoded Value |
|-------|--------|---------|---------------|
| Fixed header | 0 | `40` | Type=PUBACK (`0100`) |
| Remaining length | 1 | `02` | 2 bytes |
| Packet Identifier | 2–3 | `00 03` | 3 |

**Packet Identifier match:** PUBLISH PKT ID = 3 ; PUBACK PKT ID = 3 ; **Match? Yes**

---

## 4.3 CoAP Packet Annotations

### CON GET Request

**Capture used:** `captures/coap.pcap`  
**Observed CoAP request:** Confirmable GET from observer client to server  
**Requested URI:** `/factory/line1/temperature`  
**Raw CoAP GET bytes:**

```text
42 01 7C 54 9C 08 39 6C 6F 63 61 6C 68 6F 73 74
30 57 66 61 63 74 6F 72 79 05 6C 69 6E 65 31
0B 74 65 6D 70 65 72 61 74 75 72 65
```

```text
Bytes: 42 01 7C 54  9C 08  39 6C 6F 63 61 6C 68 6F 73 74 30 57 ...
       [   Header   ] [Token] [Options...]
```

| Field | Bits/Bytes | Raw Value | Decoded Value |
|-------|-----------|-----------|---------------|
| Version (bits 7–6) | 2 bits | `01` | 1 |
| Type (bits 5–4) | 2 bits | `00` | 0 = CON |
| TKL (bits 3–0) | 4 bits | `0010` | Token length = 2 |
| Code (byte 1) | 8 bits | `01` | 0.01 = GET |
| Message ID (bytes 2–3) | 16 bits | `7C 54` | `0x7C54` / 31828 |
| Token (bytes 4–TKL+3) | 2 bytes | `9C 08` | `0x9C08` |
| Option Delta | 4 bits | `3` from option byte `39` | Delta = 3, Option# = 3 (Uri-Host) |
| Option Length | 4 bits | `9` from option byte `39` | 9 bytes |
| Option Value | 9 bytes | `6C 6F 63 61 6C 68 6F 73 74` | `localhost` (Uri-Host) |

**Additional CoAP options observed:**

| Raw Option Byte | Delta | Length | Cumulative Option Number | Option Name | Raw Value | Decoded Value |
|---|---:|---:|---:|---|---|---|
| `39` | 3 | 9 | 3 | Uri-Host | `6C 6F 63 61 6C 68 6F 73 74` | `localhost` |
| `30` | 3 | 0 | 6 | Observe | _(empty)_ | Register Observe = 0 |
| `57` | 5 | 7 | 11 | Uri-Path | `66 61 63 74 6F 72 79` | `factory` |
| `05` | 0 | 5 | 11 | Uri-Path | `6C 69 6E 65 31` | `line1` |
| `0B` | 0 | 11 | 11 | Uri-Path | `74 65 6D 70 65 72 61 74 75 72 65` | `temperature` |

**Byte 0 full expansion:** `0x42 = 01000010`

| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
|-------|-------|-------|-------|-------|-------|-------|-------|
| Ver | Ver | T | T | TKL | TKL | TKL | TKL |
| `0` | `1` | `0` | `0` | `0` | `0` | `1` | `0` |

The Uri-Path options reconstruct `/factory/line1/temperature`. The Observe option with value 0 registers the client for live notifications.

---

### ACK 2.05 Content Response

**Capture used:** `captures/coap.pcap`  
**Observed CoAP response:** ACK 2.05 Content from server to observer client  
**Raw CoAP response bytes, beginning of packet:**

```text
62 45 7C 54 9C 08 60 61 32 FF 7B 22 6C 69 6E 65 22 3A 20 22
6C 69 6E 65 31 22 2C 20 22 73 65 6E 73 6F 72 5F 74 79 70 65
22 3A 20 22 74 65 6D 70 65 72 61 74 75 72 65 22 ...
```

| Field | Bytes | Raw Hex | Decoded Value |
|-------|-------|---------|---------------|
| Fixed header byte 0 | 0 | `62` | Ver=`01`, T=`10` (ACK), TKL=2 |
| Code byte 1 | 1 | `45` | 2.05 = Content |
| Message ID | 2–3 | `7C 54` | `0x7C54` / 31828 (matches request? Yes) |
| Token | 4–5 | `9C 08` | `0x9C08` (matches request? Yes) |
| Option: Observe | 6 | `60` | Option# = 6, Value = 0 |
| Option: Content-Format | 7–8 | `61 32` | Option# = 12, Value = 50 (JSON) |
| Payload Marker | 9 | `FF` | 0xFF |
| Payload | 10–… | `7B 22 6C 69 6E 65 22 3A ...` | JSON sensor reading |

**Payload decoded:**

```json
{"line": "line1", "sensor_type": "temperature", "value": 66.596, "unit": "C", "ts": "2026-05-24T01:46:20.955097+00:00"}
```

The response token and Message ID both match the original CON GET request. The `FF` payload marker appears before the JSON body.

---

### Observe Notification

**Capture used:** `captures/coap.pcap`  
**Observed CoAP notification:** server to observer client  
**Raw notification bytes, beginning of packet:**

```text
42 45 03 E4 9C 08 61 01 61 32 FF 7B 22 6C 69 6E 65 22 3A 20
22 6C 69 6E 65 31 22 2C 20 22 73 65 6E 73 6F 72 5F 74 79 70
65 22 3A 20 22 74 65 6D 70 65 72 61 74 75 72 65 22 ...
```

| Field | Value |
|-------|-------|
| Observe option number | 6 |
| Observe sequence value | 1 |
| Message type | CON |
| Response code | 2.05 Content |
| Message ID | `0x03E4` |
| Token | `0x9C08`, same observation token as the original GET |
| Content-Format | 50 = JSON |

**Notification payload decoded:**

```json
{"line": "line1", "sensor_type": "temperature", "value": 69.575, "unit": "C", "ts": "2026-05-24T01:46:25.964747+00:00"}
```

The notification uses the same token as the original Observe registration but a new Message ID. The Observe value increased to 1, confirming it is a live update.

---

## 4.4 AMQP Frame Annotations

> The assignment document marks AMQP as ignored in some places. This section is included as optional evidence because an AMQP capture was produced.

### basic.publish Method Frame

**Capture used:** `captures/amqp.pcap`  
**Observed frame:** `basic.publish` from producer to RabbitMQ broker  
**Exchange:** `iot.telemetry`  
**Routing key:** `factory.line1.temperature`  

```text
Bytes: 01  00 01  00 00 00 2F  [payload]  CE
       [T] [Ch] [Payload Sz] [.........] [End]
```

**Method frame payload bytes:**

```text
00 3C 00 28 00 00 0D 69 6F 74 2E 74 65 6C 65 6D 65 74 72 79
19 66 61 63 74 6F 72 79 2E 6C 69 6E 65 31 2E 74 65 6D 70
65 72 61 74 75 72 65 01
```

| Field | Bytes | Raw Hex | Decoded Value |
|-------|-------|---------|---------------|
| Frame Type | 0 | `01` | 1 = Method |
| Channel | 1–2 | `00 01` | 1 |
| Payload Size | 3–6 | `00 00 00 2F` | 47 bytes |
| Class ID | 7–8 | `00 3C` | 60 = basic |
| Method ID | 9–10 | `00 28` | 40 = basic.publish |
| Reserved (ticket) | 11–12 | `00 00` | — |
| Exchange name length | 13 | `0D` | 13 |
| Exchange name | 14–26 | `69 6F 74 2E 74 65 6C 65 6D 65 74 72 79` | `iot.telemetry` |
| Routing key length | 27 | `19` | 25 |
| Routing key | 28–52 | `66 61 63 74 6F 72 79 2E 6C 69 6E 65 31 2E 74 65 6D 70 65 72 61 74 75 72 65` | `factory.line1.temperature` |
| Mandatory + Immediate | 53 | `01` | mandatory=1, immediate=0 |
| Frame End | last | `CE` | 0xCE ✓ |

---

### Content Header Frame

**Observed frame:** AMQP Content Header frame immediately following `basic.publish`  
**Content header payload bytes:**

```text
00 3C 00 00 00 00 00 00 00 00 00 83 91 40 10 61 70 70 6C 69
63 61 74 69 6F 6E 2F 6A 73 6F 6E 02 05 36 30 30 30 30 00
00 00 00 6A 12 59 0C
```

| Field | Bytes | Raw Hex | Decoded Value |
|-------|-------|---------|---------------|
| Frame Type | 0 | `02` | 2 = Header |
| Channel | 1–2 | `00 01` | 1 |
| Payload Size | 3–6 | `00 00 00 2E` | 46 bytes |
| Class ID | 7–8 | `00 3C` | 60 = basic |
| Weight | 9–10 | `00 00` | unused |
| Body Size | 11–18 | `00 00 00 00 00 00 00 83` | 131 bytes |
| Property Flags | 19–20 | `91 40` | bits set: content_type, delivery_mode, expiration, timestamp |
| delivery_mode | after content_type | `02` | 2 = persistent |
| content_type length | after flags | `10` | 16 bytes |
| content_type | after length | `61 70 70 6C 69 63 61 74 69 6F 6E 2F 6A 73 6F 6E` | `application/json` |
| expiration length/value | after delivery mode | `05 36 30 30 30 30` | `60000` ms TTL |
| Frame End | last | `CE` | 0xCE ✓ |

---

### Heartbeat Frame

| Field | Value |
|-------|-------|
| Frame Type | `08` = Heartbeat |
| Channel | `00 00` = 0 |
| Payload Size | `00 00 00 00` = 0 bytes |
| Payload | _(empty)_ |
| Frame End | `CE` |

**Why is the Heartbeat payload empty?**

> AMQP heartbeat frames are used only to check that the connection between the client and RabbitMQ is still alive. They do not carry application data or sensor messages, so the payload size is 0 and the frame has no message body.

---

*Module 1 Assignment — Real-Time Data Analytics for IoT*
