# darling-DirectoryService

## Upstream URL

https://github.com/apple-oss-distributions/DirectoryService/tree/DirectoryService-655

This tree already contains `DirectoryService-655` (2011-05-25), which is the newest
release that
[`apple-oss-distributions/DirectoryService`](https://github.com/apple-oss-distributions/DirectoryService)
publishes — the repository has not been touched upstream since 2011 — so there is no
newer Apple release to import.  The sources under `APIFramework/`, `CoreFramework/`,
`Server/`, `PlugIns/`, `Proxy/`, `Threads/` and `CDSA/` are Apple's `DirectoryService-655`
tree; `include/`, `gen/`, the `.defs` files and the CMake build are Darling's own.  The
headers in `include/DirectoryService/` are pulled from the macOS SDK, as that directory's
own README explains.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
