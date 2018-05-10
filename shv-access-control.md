# Shv access control

1. Each user has list of roles defined and accessible to shvbroker
1. Each SHV method defines its `accessLevel` as a number >= 0
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's roles and picks record matching the request shvPath with highest accessLevel. If there is no such a record found, then 'Operation not permitted' RPC error is returned.
1. If access level for shvPath is found, it is added to RPC message metadata and sent to client. It is up to the client implementation whether it checks the `accessLevel` or not.
1. If client is slave shvbroker, the the `role` (instead of `accessLevel`) should be defined for requested `shvPath` in the master's broker ACL. RpcRequest is send to the slave shvbroker with the `role` for most specific `shvPath` match. Slave shvbroker checks its ACL for the `role` provided bu the master broker to find the 'accessLevel` for client on shv sub-path relative to slave shvbroker mount-point.
1. Tunnel RPC calls are not subject of access control. The fact that client knows tunnel `shvPath` is enough to authorize it for the tunnel operations. 