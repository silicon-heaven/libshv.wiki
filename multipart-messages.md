
# DRAFT Multipart messages

First of all, the `rcid` idea is wrong. Caller cannot distinguish responses to own calls from tunnel/multipart messages responses. There is
request ID clash possibility.

### Bi-directional tunnel
1. There is `**/tunnel:create` method returning `tunid` as `String`
1. Upon successful tunnel creation, the `**/tunnel/tunid` node exists
1. client can sen data to the tunnel calling `**/tunnel/tunid:write`
1. All responses to `**/tunnel/tunid:write` are send with request-id of first call, but with increasing `SeqNo` attribute value

