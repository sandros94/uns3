# uns3

[![npm version](https://npmx.dev/api/registry/badge/version/uns3?name=true)](https://npmx.dev/package/uns3) [![npm downloads](https://npmx.dev/api/registry/badge/downloads/uns3)](https://npmx.dev/package/uns3) [![bundle size](https://npmx.dev/api/registry/badge/size/uns3)](https://npmx.dev/package/uns3)

A small S3 client with no dependencies, for Node, Deno, Bun and browsers. It works with AWS S3 and S3-compatible stores such as Cloudflare R2, Hetzner, Backblaze B2, Garage and Bunny Storage, using only `fetch` and Web Crypto.

Key features:

- The same API in every runtime, with responses as standard `Response` objects you can stream
- Reads, writes, listings, multipart uploads and presigned URLs
- Retries with backoff, per-attempt timeouts and clock skew correction
- Subpath imports, so a bundle holds only what you use

uns3 works on objects in a bucket you already have. It doesn't copy objects, delete several in one request, or create and configure buckets. Sign those requests yourself with [`uns3/signer`](#sign-requests-without-the-client).

## Install

`npx nypm install uns3` installs it with your project's package manager:

```bash
npx nypm install uns3
```

In Deno, run `deno add npm:uns3`. In a browser without a bundler, import it from a content delivery network (CDN), with the version pinned:

```typescript
import { S3Client } from "https://esm.sh/uns3@0.1";
```

## Quick start

A client needs the store's endpoint and, unless the bucket is public, your credentials. Set `region` to the one your store documents. Some stores, such as Cloudflare R2, accept the default, `"auto"`, while others, such as [Garage](#garage), refuse any region but their own.

```typescript
import { S3Client } from "uns3";

const client = new S3Client({
  endpoint: "https://s3.us-east-1.amazonaws.com",
  region: "us-east-1",
  credentials: {
    accessKeyId: "your_access_key_id",
    secretAccessKey: "your_secret_access_key",
  },
  defaultBucket: "my-bucket",
});

await client.put({ key: "hello.txt", body: "Hello, world!" });

const response = await client.get({ key: "hello.txt" });
console.log(await response.text()); // "Hello, world!"
```

Every request takes a `bucket`, and falls back to `defaultBucket` when it has none. The examples below reuse this `client`. [Client options](#client-options) lists everything else a client takes.

## Read objects

`get()` resolves with the store's `Response` once its headers arrive. Read the body as a stream with `response.body`, or all at once with `text()`, `json()` or `arrayBuffer()`:

```typescript
const response = await client.get({ key: "hello.txt" });
const text = await response.text();
```

A `range` reads part of an object, and the response is a `206`. Pass `start`, `end` or both, zero-based and inclusive, or `suffix` for the last bytes:

```typescript
const first = await client.get({ key: "big.zip", range: { end: 1023 } });
const tail = await client.get({ key: "big.zip", range: { suffix: 1024 } });
```

`head()` reads only the metadata, as response headers. A missing object throws an `S3Error` with `status` `404`:

```typescript
const response = await client.head({ key: "hello.txt" });
const size = Number(response.headers.get("content-length"));
```

Both methods take conditions: `ifMatch`, `ifNoneMatch`, `ifModifiedSince` and `ifUnmodifiedSince`. When the object hasn't changed, the store answers `304 Not Modified`, which counts as success. A failed `ifMatch` or `ifUnmodifiedSince` throws an `S3Error` with `status` `412`. A server can pass a browser's cache validators through this way, here from the incoming `request`:

```typescript
const response = await client.get({
  key: "logo.svg",
  ifNoneMatch: request.headers.get("if-none-match") ?? undefined,
});

if (response.status === 304) {
  // the copy the browser holds is current
}
```

## Write objects

`put()` writes an object, replacing any object with the same key. The body can be a string, a `Blob`, an `ArrayBuffer`, a typed array, a `ReadableStream`, or a plain object or array, which is sent as JSON:

```typescript
await client.put({ key: "hello.txt", body: "Hello, world!" });
await client.put({ key: "data.json", body: { hello: "world" } });

const blob = new Blob(["<h1>Hello</h1>"], { type: "text/html" });
await client.put({ key: "index.html", body: blob });
```

The content type is `contentType`, else a `content-type` header, else the body's own type (a Blob's, or JSON for a plain object), else the one inferred from the key's extension. When none applies, the store gets what `fetch` sets: `text/plain;charset=UTF-8` for a string, and nothing for bytes or a Blob without a type. `contentType: false` sends none.

`cacheControl`, `contentDisposition` and `contentEncoding` set the object's headers of the same names. Custom metadata goes in `headers`, as `x-amz-meta-*` headers, which `head()` and `get()` return. [Bunny Storage](#bunny-storage) refuses a metadata name with `_` in it:

```typescript
await client.put({
  key: "report.pdf",
  body: file,
  contentDisposition: 'attachment; filename="report.pdf"',
  headers: { "x-amz-meta-author": "ada" },
});
```

Here `file` is a `Blob` or `File`.

### Stream an upload

A `ReadableStream` body is sent as it's produced, without a payload signature or a checksum. It's never retried, since the first attempt consumed it. Pass `contentLength` when you know the length, here `size` bytes of `stream`:

```typescript
await client.put({ key: "large.bin", body: stream, contentLength: size });
```

The length is signed, so it must be exact: a wrong value fails the request. AWS S3 and [RustFS](#rustfs) refuse a stream without it with `411 MissingContentLength`, while [SeaweedFS](#seaweedfs) and [Bunny Storage](#bunny-storage) accept one.

In a browser, upload a `Blob` or `File` instead of a stream. Firefox can't send a stream body, so uns3 throws a `TypeError` before anything is sent. Chromium and WebKit send one only over HTTP/2, so against a store served over HTTP/1.1 the request fails.

### Write only under a condition

`ifNoneMatch: "*"` writes only if no object exists under the key yet, and `ifMatch` overwrites only the version with that entity tag (ETag), here an `etag` you read earlier. A failed condition throws an `S3Error` with `status` `412`:

```typescript
import { S3Error } from "uns3";

try {
  await client.put({ key: "doc.txt", body: "v2", ifMatch: etag });
} catch (error) {
  if (!(error instanceof S3Error) || error.status !== 412) throw error;
  // someone changed the object since you read it
}
```

ETags from `list()`, `uploadPart()` and `completeMultipart()` are always quoted (`"abc123"`), so you can pass one to `ifMatch` as it is. `get()`, `head()` and `put()` return the store's `Response`, with its `etag` header as the store sent it.

A store without conditional writes may ignore the condition and overwrite the object, so check yours before you rely on it. A write is retried when its response is lost, so a `412` on a retried `ifNoneMatch: "*"` write can mean the first attempt succeeded.

### Choose object keys

Keys are sent as written, the way the AWS SDKs send them: on AWS, `/a.txt` and `a.txt` are two different objects, and so are `a//b.txt` and `a/b.txt`.

Not every store keeps them apart. [SeaweedFS](#seaweedfs), [RustFS](#rustfs) and [Garage](#garage) store `/a.txt` as `a.txt`, and some stores merge `//` into `/` or refuse it. [Bunny Storage](#bunny-storage) answers both with `403 SignatureDoesNotMatch`, and rewrites other characters too. When your keys come from file paths or URLs, which often start with `/`, check your store's notes under [Provider notes](#provider-notes) and remove the extra slashes before you call the client.

On Bun, a virtual-hosted request for a key that starts with `/` fails with a signature mismatch, because Bun's `fetch` sends a path starting with `//` as `/` ([oven-sh/bun#45330](https://github.com/oven-sh/bun/issues/45330)).

A key with a `.` or `..` path segment, such as `dir/../evil.txt`, throws an `Error` before anything is sent: every URL parser removes such segments, so the request would write to another key. Dots inside a name, such as `archive.tar.gz`, are kept.

## Delete objects

`del()` deletes an object. Deleting a key that doesn't exist succeeds too:

```typescript
await client.del({ key: "hello.txt" });
```

## List objects

`list()` lists a bucket one page at a time. `prefix` limits it to keys that start with that string, and `delimiter` groups keys into `commonPrefixes`, such as folders:

```typescript
const page = await client.list({ prefix: "photos/", delimiter: "/" });

for (const object of page.contents) console.log(object.key, object.size);
console.log(page.commonPrefixes); // ["photos/2024/", "photos/2025/"]
```

`maxKeys` caps the keys on a page, and stores cap it too, AWS S3 at 1000. `startAfter` lists only the keys that sort after the one you give. On [Bunny Storage](#bunny-storage), every folder is also an object, so a listing includes keys ending in `/`.

While `isTruncated` is `true`, more pages follow. Pass `nextContinuationToken` back as `continuationToken`. A store that pages the older (V1) way reports `nextMarker` instead, which goes back as `query: { marker }`:

```typescript
let token: string | undefined;
let marker: string | undefined;
do {
  const page = await client.list({
    prefix: "photos/",
    continuationToken: token,
    query: marker ? { marker } : undefined,
  });
  for (const object of page.contents) console.log(object.key);
  token = page.isTruncated ? page.nextContinuationToken : undefined;
  marker = page.isTruncated && !token ? page.nextMarker : undefined;
} while (token || marker);
```

## Share objects with presigned URLs

`getSignedUrl()` creates a link that authorizes one method, `GET`, `PUT`, `HEAD` or `DELETE`, on one object until it expires, with no other credentials. Nothing is sent to the store:

```typescript
const download = await client.getSignedUrl({
  method: "GET",
  key: "report.pdf",
  expiresInSeconds: 3600,
});
const upload = await client.getSignedUrl({ method: "PUT", key: "in.zip" });
```

`expiresInSeconds` is 900 (15 minutes) by default, and must be an integer from 1 to 604800 (seven days). Anything else throws a `RangeError`. A client without credentials throws an `Error` instead of a URL.

The URL works as a plain link, in an `<img>`, or with `curl`. A presigned `PUT` accepts any body. Headers you pass in `headers` are signed, and whoever uses the URL must send them with the same values.

## Upload large objects in parts

A multipart upload sends an object in parts, which you can upload in any order and in parallel. Part numbers run from 1 to 10,000, and on AWS S3 every part but the last must be at least 5 MiB.

The parts of an upload you never complete or abort stay in the bucket, and AWS bills them, so call `abortMultipart()` when an upload fails.

Start the upload with `initiateMultipart()`, and send each part with `uploadPart()`. Here `file` is a `Blob` or `File`:

```typescript
const key = "video.mp4";
const { uploadId } = await client.initiateMultipart({ key });

const partSize = 8 * 1024 * 1024;
const count = Math.ceil(file.size / partSize);
const parts = [];
for (let partNumber = 1; partNumber <= count; partNumber++) {
  const body = file.slice((partNumber - 1) * partSize, partNumber * partSize);
  const part = await client.uploadPart({ key, uploadId, partNumber, body });
  parts.push({ ...part, partNumber });
}
```

`uploadPart()` resolves with the part's `etag`, and its `checksum` when one is configured and the store returns it. Keep them with the part number: `completeMultipart()` takes that list and assembles the object:

```typescript
const { etag } = await client.completeMultipart({ key, uploadId, parts });
```

S3 can report a failure inside a `200` on this call, so uns3 reads the response body, and throws a failure it finds there, or retries it when it's transient. `completeMultipart()` takes `ifMatch` and `ifNoneMatch` too. To discard the parts of an upload you won't complete, call `abortMultipart()`:

```typescript
await client.abortMultipart({ key, uploadId });
```

## Infer content types

A client infers content types from 31 common extensions by default: web pages and their assets, the image, audio and video formats browsers play, PDFs, and zip and gzip archives. For other formats, build a resolver from the groups your bucket holds. Your resolver replaces the default, so pass `common` first to keep its extensions:

```typescript
import { common, createContentTypeResolver } from "uns3/mime";
import { image } from "uns3/mime/image";
import { data } from "uns3/mime/data";

const client = new S3Client({
  endpoint: "https://s3.us-east-1.amazonaws.com",
  contentTypeResolver: createContentTypeResolver(common, image, data, {
    heic: "image/heic",
  }),
});
```

The groups are:

- `common`: the default set, also exported by `uns3/mime`
- `web`: pages, styles, scripts, JSON, feeds and the web manifest
- `image`, `audio`, `video` and `font`: media files. `video` includes HLS and DASH playlists and segments
- `document`: office documents, PDFs, PostScript, e-books and plain text
- `data`: Parquet, Arrow, CSV, JSON, YAML, TOML and GeoJSON
- `archive`: zip, tar, gzip, 7z, RAR, xz and zstd
- `model`: 3D models and scenes
- `all`: every group plus the other types the Internet Assigned Numbers Authority (IANA) registers, about 12 KB minified

A later table wins over an earlier one, and a record of your own works like any group. Each group module exports its table by name and as the default.

## Handle errors

When the store answers with a failure, the client throws an `S3Error`. That covers a status the method doesn't expect, an error inside a `200`, and a document that isn't the one requested:

```typescript
import { S3Error } from "uns3";

try {
  await client.get({ key: "missing.txt" });
} catch (error) {
  if (error instanceof S3Error && error.status === 404) {
    // the object doesn't exist
  }
}
```

An `S3Error` has:

- `status`: the response's status
- `code`: the S3 error code, such as `"NoSuchKey"` or `"AccessDenied"`. A response without an error document, such as every `head()`, gets the code a common status stands for, such as `"NotFound"` for `404`, and no `code` for other statuses, such as `401` or `429`
- `requestId` and `extendedRequestId`: what AWS support asks for
- `retriable` and `retryAfter`: whether the client would retry it, and the store's `Retry-After` in seconds
- `region` and `bucketRegion`: the region the error document names, and the bucket's own region when a request went to the wrong one
- `resource`: the resource the error document names
- `cause`: the response's URL, status, headers and body

A request that never got a response throws a plain `Error` that names the request, with the last failure as its `cause`.

A call uns3 can't send throws before anything reaches the store, and is never retried. It throws a plain `Error`, `TypeError` or `RangeError`, never an `S3Error`: a missing bucket or key, a key with a `.` or `..` segment, credentials that resolve without an access key ID or a secret, an empty or duplicated `parts` list, a body `fetch` can't send, or an option out of range, such as `partNumber` or `expiresInSeconds`.

Each method has default statuses that count as success, and any other throws. `get()` and `head()` accept `200`, `206` and `304`, `del()` accepts `200` and `204`, `abortMultipart()` accepts `200`, `202` and `204`, and every other method accepts `200`. Pass `expectedStatus` to replace the default, for example for a store that answers `201` to a write:

```typescript
await client.put({ key: "a.txt", body: "hi", expectedStatus: [200, 201] });
```

## Tune retries and timeouts

A failed request is sent again when the failure is transient: a `429`, a `5xx` other than `501` and `505`, a throttling or timeout error code, or a failure in transit. Any request is retried as long as its body can be sent again, which every body but a `ReadableStream` can. The delay doubles on each attempt, with jitter, and the client waits as long as a `Retry-After` from the store asks, up to `maxDelayMs`.

By default a request gets 3 attempts, the first included, with a base delay of 100 ms and waits of at most 20s. `jitter: false` makes the delays exact:

```typescript
const client = new S3Client({
  endpoint: "https://s3.us-east-1.amazonaws.com",
  retry: { maxAttempts: 5, baseDelayMs: 200, maxDelayMs: 10_000 },
});
```

`retry.retriable` replaces the default decision with your own. It gets the response, or `undefined` when the request failed in transit, and the error.

Every attempt of `head()`, `del()`, `list()` and the multipart calls but `uploadPart()` has a deadline: `timeoutMs` on the client, 30s by default. A timed-out attempt is retried. `get()`, `put()` and `uploadPart()` move object bytes and have no default deadline, but take `timeoutMs` per request. `timeoutMs: false` turns the deadline off. The deadline ends at the response, so it never cuts off a body you're still reading:

```typescript
await client.get({ key: "big.bin", timeoutMs: 5_000 });
```

Aborting a request's `signal` stops it, retries included, and the request rejects with the signal's reason. Redirects are never followed: a bucket in another region throws an `S3Error` whose `bucketRegion` names it. A browser hides the redirect from the client, so there the error has `status` `0` and no `bucketRegion`.

## Isolate signing key caches

Every client, and every `signRequest()` and `presignUrl()` call, keeps the signing keys it derives in `sharedSigningKeyCache`, each with the secret it came from, and reuses a key until its credentials, its day or its region change. Deriving a key takes four HMAC (hash-based message authentication code) operations, and signing with it one more. Give a client a `SigningKeyCache` of its own so a tenant's keys never evict another's, and so you can drop them together:

```typescript
import { SigningKeyCache } from "uns3/signer";

const tenantKeys = new SigningKeyCache({ size: 4 });
const client = new S3Client({
  endpoint: "https://s3.us-east-1.amazonaws.com",
  credentials,
  signingKeyCache: tenantKeys,
});
```

A cache holds 16 keys by default and drops the one used least recently. Once you revoke an access key, call `delete(accessKeyId)` on every cache that signed with it, `sharedSigningKeyCache` included. `clear()` drops every key in one cache. `signingKeyCache: false` derives a key on every request.

## Sign requests without the client

`uns3/signer` signs requests you send with your own `fetch`, and `uns3/endpoint` builds their URLs. Neither pulls in the client:

```typescript
import { buildRequestUrl } from "uns3/endpoint";
import { signRequest } from "uns3/signer";

const { url, headers } = await signRequest({
  method: "GET",
  url: buildRequestUrl({
    endpoint: "https://s3.us-east-1.amazonaws.com",
    bucketStyle: "virtual",
    bucket: "my-bucket",
    key: "hello.txt",
  }),
  region: "us-east-1",
  credentials,
  unsignedPayload: true,
});
const response = await fetch(url, { headers });
```

Send the `url` that `signRequest()` returns, not your own: its query is encoded the way it was signed. `presignUrl()` presigns a URL the same way `getSignedUrl()` does.

## Client options

`endpoint` is the only option a client requires. The others are:

- `region`: the region requests are signed for, `"auto"` by default. See [Quick start](#quick-start).
- `credentials`: an object with `accessKeyId`, `secretAccessKey` and, for temporary credentials such as those from AWS STS, `sessionToken`. It can also be a function, sync or async, that the client calls before every request. Leave it out to send requests unsigned.
- `defaultBucket`: the bucket of every request that names none.
- `bucketStyle`: `"virtual"` (the default) puts the bucket in the host name, `"path"` in the path. Virtual style falls back to path style where a subdomain can't work: bucket names that aren't DNS-compatible, dotted names over HTTPS, and IP or `localhost` endpoints.
- `checksum`: `{ algorithm: "sha256" | "crc32c" }` adds an integrity checksum to every `put` and `uploadPart` body of 16 MiB or less, and the store refuses a body that doesn't match it. A larger body, a stream, `FormData` or `URLSearchParams` is sent without one. Add `requireOnPut: true` to throw on those bodies instead. [Bunny Storage](#bunny-storage) doesn't verify part checksums.
- `clockSkewMs`: milliseconds added to the local clock when signing. The client also corrects its clock once the store's is five minutes or more away.
- `retry` and `timeoutMs`: see [Tune retries and timeouts](#tune-retries-and-timeouts).
- `contentTypeResolver`: how the content type of an upload is inferred from its key. See [Infer content types](#infer-content-types).
- `signingKeyCache`: where derived signing keys are kept. See [Isolate signing key caches](#isolate-signing-key-caches).
- `fetch`: the `fetch` requests are sent with, `globalThis.fetch` by default.

Every method also takes `headers`, `query`, `signal` and `expectedStatus`. `headers` and `query` reach the request parameters uns3 has no option for, such as `versionId`.

## Provider notes

Where a store behaves differently from AWS S3, measured with uns3 against the real store, at the version named. A store missing from this list hasn't been measured.

### Bunny Storage

Bunny Storage rewrites some object keys, so two different keys can name the same object, and writing one overwrites the other. No client can avoid this, since the store itself loses the difference. Remove these characters from your keys before you call the client:

| Key you send | What happens |
| --- | --- |
| `/photos/cat.jpg` or `photos//cat.jpg` | The request fails with `403 SignatureDoesNotMatch`, because Bunny checks the signature against the path with `//` merged into `/`. Bunny can only store such a key as `photos/cat.jpg`. |
| `photos/cat<1>.jpg` or `photos/cat"1".jpg` | Bunny removes `<`, `>` and `"`, and stores the key as `photos/cat1.jpg`. |
| `photos/cat?size=2.jpg` | Bunny cuts the key off at the `?` and stores it as `photos/cat`. |

Bunny also differs from AWS S3 in ways you can work around:

- **Folder objects**: Bunny creates an empty `folder/` object for each folder in a key. Flat listings include these objects and count them toward `maxKeys`, and they stay after you delete the files inside. Skip keys ending in `/` when you read a listing, and delete them, deepest first, to remove a folder.
- **Checksums**: Bunny doesn't verify the signed payload hash, so set `checksum: { algorithm: "sha256" }` to have a `put` verified: Bunny then refuses a body that doesn't match. On `uploadPart()` it ignores the checksum and returns none, so the part's `checksum` is `undefined`. Send a `Content-MD5` header through `headers` to have a part verified, or compare the part's `etag`, which is the MD5 of the part.
- **Metadata names**: a metadata header with `_` in its name, such as `x-amz-meta-file_name`, fails with `403 SignatureDoesNotMatch`. Use `-` instead.

Bunny accepts a streamed `put` without `contentLength`, and any `region`.

### Garage

Measured on Garage 2.1.0:

- **Region**: Garage refuses a signature for any region but its configured `s3_region` with `400 AuthorizationHeaderMalformed`, so `"auto"` and `"us-east-1"` fail. Set `region` to the value in its configuration.
- **Leading slashes**: Garage stores `/a.txt` as `a.txt`, so the two keys name the same object. It keeps `a//b.txt` and `a/b.txt` apart.

### RustFS

Measured on RustFS 1.0.6:

- **Leading and double slashes**: RustFS stores `/a.txt` as `a.txt`, so the two keys name the same object, and refuses a key with `//` with `400 InvalidArgument`.
- **Control characters**: RustFS refuses a key containing a newline with `400 InvalidArgument`.
- **Streamed uploads**: like AWS S3, RustFS refuses a stream without `contentLength` with `411 MissingContentLength`.

### SeaweedFS

Measured on SeaweedFS 4.54:

- **Leading and double slashes**: SeaweedFS stores `/a.txt` as `a.txt` and `a//b.txt` as `a/b.txt`, so each pair names the same object.
- **Streamed uploads**: SeaweedFS accepts a streamed `put` without `contentLength`.

## Development

<details>

<summary>Local development</summary>

1. Clone this repository.
2. Install the latest LTS version of [Node.js](https://nodejs.org/en/).
3. Enable [Corepack](https://github.com/nodejs/corepack) with `corepack enable`.
4. Install dependencies with `pnpm install`.
5. Run `pnpm dev:prepare`, which stubs the build and installs the git hooks.
6. Run the unit tests with `pnpm test:unit`. `pnpm test` also runs the integration tests against real stores in containers, so it needs Docker or another container runtime.

</details>

## Credits

- `mrmime` by [Luke Edwards](https://github.com/lukeed/mrmime), the source of the IANA-registered types in `uns3/mime/all`

## License

<!-- automd:contributors license=MIT -->

Published under the [MIT](https://github.com/sandros94/uns3/blob/main/LICENSE) license. Made by [community](https://github.com/sandros94/uns3/graphs/contributors) 💛 <br><br> <a href="https://github.com/sandros94/uns3/graphs/contributors"> <img src="https://contrib.rocks/image?repo=sandros94/uns3" /> </a>

<!-- /automd -->

<!-- automd:with-automd -->

---

_🤖 auto updated with [automd](https://automd.unjs.io)_

<!-- /automd -->
