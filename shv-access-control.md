
# Shv access control
## Access Grant find algorithm
1. Each user has list of roles defined and accessible to shvbroker. Each role has property `weight` of type `int` defined.
1. Each SHV method defines its `accessLevel` as a number > 0 or string which must be convertible to access level int by node, see method `ShvNode::grantToAccessLevel(...)`. `accessLevel == 0` means no-access.
1. When client calls the RPC method, then shvbroker check access list (ACL) for all the user's `roles sorted by weight DESC`. 
1. For `role` in roles sorted by `weight`, greatest first 
   1. For `access-rule` in acces-rules for `role` sorted by most specific rule first 
      1. if request `shvPath` matches `access-rule`
         1. then `grant` of this role is assigned to RPC request as `AccessGrant` meta-value and it is sent to the client. It is up to the client implementation whether it checks the `accessGrant` or not.
         1. stop searching with success
1. '_Operation not permitted_' RPC error is returned, because `shvPath` match is not found for any of `role` of any `weight`

## Access rule
Access rule consist of:
* service, which might have form:
  1. `` - NO service
  1. `*` - ANY service
  1. `service-name` - ONE service
* path-pattern, which might have form:
  1. `shv-path`
  1. `shv-path/**`
* method-pattern, which might have form:
  1. `method-name`
  1. `` (empty string)
* access-grant, will be explained later in [[Access Grant | shv-access-control#access-grant]]

Following access rules examples are sorted from most specific to least specific (see `bool AclAccessRule::isMoreSpecificThan(const AclAccessRule &other) const`)

1. ONE service is more specific than SOME or ANY service regardless of path or method
1. NO service is more specific than ANY service
1. Exact path is more specific than path with wild-card
1. If the paths are the same specific then more specific is one with method set

| spec.  | service | path pattern | method pattern | note |
|--------|---------|--------------|----------------|------|
|        |         | `foo/bar`    | `baz` | exact match |
|        |         | `foo`        | `baz` | (same specific as above) |
|        |         | `foo/bar`    | ` ` | (same specific as above) |
|        |         | `foo`        | ` ` | (same specific as above) |
|        |         | `foo/bar/**` | `baz` | longer path prefix match, exact method match | 
|        |         | `foo/bar/**` | ` ` | longer path prefix match, any method | 
|        |         | `bar/baz/**` | ` ` | (same specific as above, same path-pattern length) | 
|        |         | `foo/**`     | `baz` | shorter path prefix match, exact method match |  
|        |         | `foo/**`     | ` ` | shorter path prefix match, any method |  
|        |         | `**`         | `baz` | any path, exact method match |
|        |         | `**`         | ` ` | any path, any method |  

## Access Grant
Acces grant is rpc value of next forms:
* `Int`, then it is `accessLevel`.
* `String`, then id is `Role`.
* `IMap`, then it is `AccessGrant`, meta type `AccessGrant` is optional. 
  * Possible fields: Type = 1, NotResolved, Role, AccessLevel, User, Password, LoginType

Access grants in client requests are removed by broker form security reasons. Only broker can set this field in RpcRequest. 

* If slave broker receives RpcMessage 
  * if `grant` field IS SET, then RpcMessage is forwarded downstream with original grant unchanged. Request is authorized by master broker. 
  * if `grant` field IS NOT SET, then role `masterBroker` is used in access grant resolution using `access` table. This is used mainly for service calls as (un)subscribe propagation to slave brokers etc. 
* If client receives RpcMessage
  * Access grant from RpcMessage is converted to `accessLevel` by method `ShvNode::grantToAccessLevel(...)` on client implementation.
