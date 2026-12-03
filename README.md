# Compression Lab

A browser-based laboratory for lossless byte compression. It implements run-length encoding (RLE) and deterministic Huffman coding, packs encoded bits into bytes, and validates both decoders against the original input.

**[Live demo](https://ahmttyrlmz.github.io/labs/compression/)** · Enter repeated text to compare RLE and Huffman sizes, then check that decoding restores the original input.

## Run locally

```sh
python -m http.server 8000
```
Open http://localhost:8000. Enter text, compare real encoded sizes and download binary outputs. No input is transmitted to a server.

## Tests

`node --test engine.test.js` with Node.js 22. Covers empty input, repeated bytes, all byte values, Unicode, malformed streams and output bounds.

## Technical documentation

[Binary formats and design tradeoffs](docs/formats.md). The results include metadata overhead. This is an educational codec, not a replacement for production archive formats. LZW and file import are not yet implemented.

## License

MIT.