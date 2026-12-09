# crnlib

[![crates.io](https://img.shields.io/crates/v/crnlib.svg)](https://crates.io/crates/crnlib)
[![Documentation](https://docs.rs/crnlib/badge.svg)](https://docs.rs/crnlib/latest/crnlib/)
[![Build Status](https://github.com/clouds56/crnlib/actions/workflows/rust.yml/badge.svg)](https://github.com/clouds56/crnlib/actions/workflows/rust.yml)

`crnlib` is a Rust library for unpacking `.crn` textures into block-compressed mip levels. It is a port of the [Crunch texture decoder](https://github.com/BinomialLLC/crunch).

Supported formats include DXT1, DXT5 and its swizzled variants, DXT5A, and DXN in XY and YX channel order.

## Usage

Add the dependency to a Cargo project.

```sh
cargo add crnlib
```

Place a CRN texture at `texture.crn` and run the example to unpack its full-resolution mip level.

```rust
use crnlib::Header;
use std::{error::Error, fs};

fn main() -> Result<(), Box<dyn Error>> {
  let input = fs::read("texture.crn")?;
  let header = Header::parse(&input)?;
  if !header.check_crc(&input) {
    return Err("CRN checksum mismatch".into());
  }

  let tables = header.get_table(&input)?;
  let mip = 0;
  let (width, height) = header.get_level_info(mip).ok_or("missing mip level")?;
  let blocks = header.unpack_level(&tables, &input, mip)?;

  println!("{width}x{height} {:?}, {} bytes", header.format, blocks.len());
  Ok(())
}
```

Reuse `tables` to unpack other mip levels. The returned bytes are compressed texture blocks. Use the format reported by the header when uploading them to a GPU or decoding them into pixels.

## Huffman table encoding

A table starts with a 14-bit symbol count for the main tree. For a nonempty table, a 5-bit count gives the number of 3-bit code lengths for a temporary Huffman tree, read in this order.

```text
ShortZero, LongZero, ShortRepeat, LongRepeat, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15, 16
```

The temporary tree decodes the main tree's code lengths. Symbols `0..=16` give a length directly. `ShortZero` and `LongZero` encode runs of zeros with 3 and 7 extra bits. `ShortRepeat` and `LongRepeat` repeat the previous length with 2 and 6 extra bits. Canonical Huffman codes are assigned in order of increasing code length, then by symbol value.

## License

The Rust port is licensed under MIT. The original Crunch license and attribution terms are reproduced below. [MIT license](LICENSE-MIT) · [Crunch license](LICENSE-ZLIB)

```
crunch/crnlib uses a modified ZLIB license. Specifically, it's the same as zlib except that
public credits for using the library are *required*.

Copyright (c) 2010-2016 Richard Geldreich, Jr. All rights reserved.

This software is provided 'as-is', without any express or implied
warranty.  In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
claim that you wrote the original software.

2. If you use this software in a product, this acknowledgment in the product
documentation or credits is required:

"Crunch Library Copyright (c) 2010-2016 Richard Geldreich, Jr."

3. Altered source versions must be plainly marked as such, and must not be
misrepresented as being the original software.

4. This notice may not be removed or altered from any source distribution.
```
