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
   - `SeqNo`: A sequential number starting at `0`. It is set to `true` for all intermediate parts.
3. The **final part** has `SeqNo` missing, what is compatible with single-part response.

### Result Concatenation Rules

- For data types:
  - `List`, `String`, `Blob`: Values are **appended** to previous parts.
  - `Map`, `IMap`: Values are **merged**; keys in later parts override earlier ones.

---

