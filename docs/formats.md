# Binary formats

All text is converted to UTF-8 bytes. RLE emits unsigned count/value pairs with counts in 1..255. Long runs are split. Huffman starts with a big-endian uint32 original byte length, uint32 payload bit length and uint16 number of symbols. Each symbol record is a byte followed by a big-endian uint32 frequency. Records are ordered by symbol. The payload uses most-significant-bit-first packing; the final byte may have unused padding.

The Huffman tree is reconstructed from frequencies. Ties are broken by minimum symbol in each subtree to ensure deterministic encoding. A single-symbol stream uses a one-bit zero code. The empty stream has a ten-byte header.

Decoders validate bounds, structural consistency and frequency totals. They impose a default 1 MB output cap; there is no checksum or cryptographic integrity protection. Small inputs may grow because metadata costs more than the savings. RLE takes O(n) time; Huffman construction uses repeated sorting of at most 256 symbols, and encoding/decoding costs scale with the payload bit count.