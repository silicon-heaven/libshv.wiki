# DRAFT: Multipart Messages and Bi-Directional Tunnel

## ❌ Issue with `rcid`

The `rcid` (request ID) concept is flawed.  
The caller cannot reliably distinguish between responses to its own requests and responses related to tunnel or multipart messages
The issue is that it is not possible to generate a unique `rqid` for the response based on `rcid`, as the tunnel side may already be using the same `rqid` for its own RpcCalls.
This introduces a potential **request ID collision**.

---

## Multipart Responses (Long Results)

### Sequence Behavior

1. The client sends a request (e.g., `foo/bar:baz`) with a request ID (e.g., `123`).
2. The device may respond with **multiple parts**, each with:
   - `SeqNo`: A sequential number starting at `0`
   - `Part`: Set to `true` for all intermediate parts
3. The **final part** has `Part` set to `false`, or the attribute may be omitted (defaults to `false`).

### Result Concatenation Rules

- For data types:
  - `List`, `String`, `Blob`: Values are **appended** to previous parts.
  - `Map`, `IMap`: Values are **merged**; keys in later parts override earlier ones.

---

## Bi-Directional Tunnel

### Tunnel Lifecycle

1. A tunnel is created by calling `**/tunnel:create`.
2. The response includes a `tunid` (string).
3. After creation, the node `**/tunnel/{tunid}` is available.
4. The client sends data using `**/tunnel/{tunid}:write`.
5. Tunnel communication **starts with the first `write` call**.
6. All responses to `**/tunnel/{tunid}:write`:
   - Use the **original request ID** from the first `write` call
   - Include an incrementing `SeqNo`

### Request ID Handling

- The request ID from the **first** `write` call **must be reused**.
- The request ID of subsequent `write` calls is **not currently validated**.

### Message Loss Detection

- `SeqNo` is used to detect **lost messages**, especially over unreliable transports (e.g., CAN bus, serial).
- **No retransmission or correction mechanism** is currently defined.

---

### Tunnel Closure Conditions

The tunnel is closed when any of the following occur:

- A call to `**/tunnel/{tunid}:close`
- Either side sends an `RpcError` message
- No data is exchanged for **1 minute**

---

### Tunnel Lifecycle Signals

- Tunnel creation and destruction are announced via the  
  `**/tunnel/{tunid}:ls:lsmod` signal

