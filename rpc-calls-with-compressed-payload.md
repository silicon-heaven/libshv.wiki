# RPC calls with compressed payload (DRAFT)
## zlib compression
http://tools.ietf.org/html/rfc1950 (zlib format), rfc1951 (deflate format) and
rfc1952 (gzip format).
* zlib
  * C zlib https://zlib.net/
  * C++ gzstream https://www.cs.unc.edu/Research/compgeom/gzstream/
* miniz
  * C https://github.com/richgel999/miniz
  * Rust https://crates.io/crates/miniz_oxide
  * Rust https://crates.io/crates/flate2

## ShvBroker support
1. Who will make compression if client will ask for compressed payload, but device will not support the payload compression? Broker?
1. What if device compress payload without client request?
1. Should the client advertise, if it can received compressed data or not?
1. It might be better to keep the result compression on application side, like 'getFileContent(copressed=zlib)'. In other case, the ShvBroker must be able to convert compressed payload between CPON and CHAINPACK, possibly JSON