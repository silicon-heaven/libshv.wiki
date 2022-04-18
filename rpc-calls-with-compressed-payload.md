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