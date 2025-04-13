
# DRAFT Multipart messages

First of all, the `rcid` idea is wrong. Caller cannot distinguish responses to own calls from tunnel/multipart messages responses. There is
request ID clash possibility.

### Long response result
1. Client calls method foo/bar:baz with some request ID, let say `123`
1. Device can answer more responses with increasing `SeqNo` attribute starting at `0` and `Part` attribute set to `true`.
1. Last part has `Part` attribute set to 0, note that single part message can have `Part` attribute omitted because default value is false.

Result concatenation:
1. `List`, `String`, `Blob` types are appended are appended to previous
1. `Map`, `IMap` types are merged, more recent keys override the old ones.

### Bi-directional tunnel
1. There is `**/tunnel:create` method returning `tunid` as `String`
1. Upon successful tunnel creation, the `**/tunnel/tunid` node exists
1. client can sen data to the tunnel calling `**/tunnel/tunid:write`
1. The tunnel data exchange is started by first `**/tunnel/tunid:write` call.
1. All responses to `**/tunnel/tunid:write` are send with request-id of first call, but with increasing `SeqNo` attribute value
1. Request-id of subsequent `**/tunnel/tunid:write` calls is not checked currently, request-id og first `write` should be reused. 
1. `SeqNo` is used just to check, that some message tunneled was not lost. This should not happen on TCP, but it might happen on CAN bus or Serial port. There is not correction mechanism defined when message lost occurs.
1. Tunnel is closed when:
   1. `**/tunnel/tunid:close` is called
   1. RpcError message is sent by one of side
   1. There is no traffic for 1 minute
1. Tunnel creation and destruction is signalized by `**/tunnel/tunid:ls:lsmod` signal
