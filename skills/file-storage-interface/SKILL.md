---
name: file-storage-interface
description: Provider-agnostic AntelopeJS file storage with presigned upload/download URLs, staged uploads with promotion, metadata, existence checks, and multi-bucket support. Use when code imports "@antelopejs/interface-file-storage", when an AntelopeJS module handles file uploads, downloads, avatars, or attachments, or when you encounter CreateUploadUrl, CreateReadUrl, PromoteFile, MoveFile, DeleteFile, FileExists, GetFileMetadata, STAGING_PREFIX, UploadRequest, or PresignedUploadResponse.
category: antelopejs-interface
tags: [file-storage, presigned-url, upload, s3, antelopejs]
---

# file-storage interface

Presigned-URL file storage: clients PUT and GET file bytes with URLs that your module mints. `@antelopejs/file-storage-s3` points those URLs at the bucket; `@antelopejs/file-storage-local` serves them from the application's own API server. `WriteFile` and `ReadFile` move bytes through your module without a URL. Each storage operation (`CreateUploadUrl`, `PromoteFile`, ...) forwards to the `internal.*` handler of the same name, so every call is async and queues until a provider module attaches. Only the staging key helpers (`isStagedKey`, `toStagedKey`, `stripStagingPrefix`) run in this package.

## Imports

Single root export — add `@antelopejs/interface-file-storage` to the module's `dependencies`:

```ts
import {
  CreateUploadUrl,
  CreateReadUrl,
  WriteFile,
  ReadFile,
  DeleteFile,
  FileExists,
  GetFileMetadata,
  MoveFile,
  PromoteFile,
  STAGING_PREFIX,
  isStagedKey,
  toStagedKey,
  stripStagingPrefix,
  UploadValidationError,
  FileConflictError,
  FileNotFoundError,
  IsFileNotFoundError,
} from "@antelopejs/interface-file-storage";
import type {
  UploadRequest,
  UploadConstraints,
  PresignedUploadResponse,
  PresignedReadResponse,
  PromoteFileResponse,
  WriteFileResponse,
  ReadFileResponse,
  FileMetadata,
  Visibility,
} from "@antelopejs/interface-file-storage";
```

## Consuming: staged upload flow

```ts
const { uploadUrl, resourceKey, headers } = await CreateUploadUrl(
  {
    filename: "book-cover.png",
    size,
    mimetype: "image/png",
    path: "book-covers",
    visibility: "private",
    staging: true,
  },
  { maxSize: 5 * 1024 * 1024, allowedMimetypes: ["image/png", "image/jpeg"] },
);
// Client PUTs the file bytes to uploadUrl, sending `headers` unmodified.
// Once the client confirms, move the file out of the auto-expiring staging area:
const { resourceKey: finalKey } = await PromoteFile(resourceKey);
const { url } = await CreateReadUrl(finalKey, 3600);
```

Omit `staging` for a direct, permanent upload (no promotion step needed).

## Providing a backend

A storage backend module declares `"antelopeJs": { "implements": ["@antelopejs/interface-file-storage"] }` in its `package.json` and attaches implementations onto the `internal` namespace only:

```ts
import { ImplementInterface } from "@antelopejs/interface-core";
import { internal } from "@antelopejs/interface-file-storage";

ImplementInterface(internal, {
  createUploadUrl: async (request, constraints, storage) => ({ /* ... */ }),
  writeFile: /* ... */,
  createReadUrl: /* ... */,
  readFile: /* ... */,
  deleteFile: /* ... */,
  fileExists: /* ... */,
  getFileMetadata: /* ... */,
  moveFile: /* ... */, // MUST no-op on a missing source (idempotent)
  promoteFile: /* ... */,
});
```

Every handler is required: a provider that omits one fails to construct. `PromoteFile` has no fallback to `moveFile` plus `fileExists`. `promoteFile` must publish the complete object without overwriting the destination, as `docs/3.provider-contract.md` states.

## Gotchas

- The upload URL signs `Content-Type` and `Content-Length`: the client PUT must send the returned `headers` and the exact declared size/mimetype, or the signature is rejected.
- Every function is async and queues until a provider attaches — always `await`; never treat results as synchronous values at module-load time.
- `CreateUploadUrl` throws `UploadValidationError` (`code` is `"SIZE_EXCEEDED"` or `"MIMETYPE_NOT_ALLOWED"`) when constraints are violated; `GetFileMetadata` throws `FileNotFoundError` for missing keys; test for it with `IsFileNotFoundError(error)`, never `instanceof`, so an error thrown by another copy of this package still matches.
- Staged files live under `STAGING_PREFIX` (`"__staging__/"`) so backends can auto-expire abandoned uploads; anything you intend to keep must be promoted. `PromoteFile` is safe to call twice, but throws `FileNotFoundError` if the staged object expired before promotion.
- Visibility (`"public"` | `"private"`) defaults to the storage configuration. `UploadRequest.visibility` overrides it for one file and survives staging/promotion. Omitting the field preserves storage-wide behavior. Public files return a permanent `url` with `expiresAt` undefined; private files return a presigned URL plus `expiresAt`.
- The optional trailing `storage` parameter on every storage operation selects a bucket/backend in multi-storage setups; omit it for the default storage.

## Deeper reference

Exact signatures and TSDoc live in the shipped `dist/index.d.ts`. This package's `docs/` covers the rest in three chapters: _Introduction_ (concepts, visibility, error classes), _File Operations_ (upload flow, server reads and writes, staging and promotion, request and response tables) and _Provider promotion contract_. Do not guess beyond them.
