# Buffers and Streams

## Overview

A Buffer represents bytes. A stream processes data incrementally rather than loading everything into memory.

```js
const buf = Buffer.from('hello', 'utf8');
console.log(buf.length); // 5 bytes
console.log(buf.toString('utf8'));
```

## Stream types

| Type | Example |
|---|---|
| Readable | File read stream |
| Writable | File write stream |
| Duplex | TCP socket |
| Transform | gzip compression |

```js
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
const { createGzip } = require('node:zlib');
async function compress() {
  await pipeline(
    fs.createReadStream('large.log'),
    createGzip(),
    fs.createWriteStream('large.log.gz')
  );
}
compress().catch(console.error);
```

Pipeline connects streams, handles backpressure and propagates errors. Backpressure occurs when the producer is faster than the consumer; streams coordinate flow to avoid unbounded buffering.

## Interview questions

**readFile vs createReadStream?** readFile loads the complete file; a stream reads chunks and is preferable for large files.

**Does streaming always make a task faster?** No. Its main benefits are bounded memory use and earlier processing.

**Real-world uses?** File downloads, uploads, compression and processing large logs.
