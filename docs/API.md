# aniki-dl transfer API

Onii Mediaworks maintains this independent fork of aria2. The exported names
remain **libaria2**, C++ namespace **aria2**, **aria2c** and RPC **aria2.***.
This describes the implementation at f0db006. The fork additions relative to
upstream 9e72735 are HTTP range and raw upload options. They share the existing
job queue, result codes and events. There is no separate upload function or RPC.

[Public declarations](../src/includes/aria2/aria2.h) give exact C++ types.
[Implementation](../src/aria2api.cc) defines the behavior below. The checked-in
[command and RPC manual](../doc/manual-src/en/aria2c.rst) is part of this
reference for inherited option syntax, result dictionaries and exit codes.
Use this document for fork options and qualifications.

OniiDroid builds the mytop-android engine. Its native bridge calls libaria2
directly, including RUN_ONCE, events, add/control calls and handle queries.
mytop-downloads supplies higher-level requests and options. Android service,
JNI serialization and caller policy live outside this API. No RPC server or
aria2c subprocess is required by that bridge.

## Fork options

Pass string pairs to addUri, a dictionary to aria2.addUri or long switches
to aria2c. All three keys are initial options. Set them when creating the job.
They are absent by default. The HTTP path consumes them. Use one HTTP(S)
target per upload and a distinct output file for the response.

```sh
aria2c --byte-range=100-199 --out=part.bin https://example.org/object
aria2c --upload-method=PUT --upload-file=save.bin --out=reply.txt https://example.org/save
```

* **byte-range=START-END** requests inclusive remote byte offsets. Nonempty
  values are parsed at request creation as signed 64-bit integers with
  0 <= START <= END. Invalid syntax or ordering raises OPTION_ERROR (28).
  Keep END-START+1 representable. The engine adds START to local offsets,
  including on resume, and reports END-START+1 as the file size. For 200/206
  responses it requires 206, matching start and end for that request and no
  Transfer-Encoding. Mismatch raises CANNOT_RESUME (8). The remote total
  need not equal the local size. Ordinary HTTP error handling still applies.
* **upload-method=PUT** or **POST** selects the verb, case sensitive.
  **upload-file=PATH** supplies raw bytes, including an empty file. No multipart
  encoding. Use header for content type or authorization. The path is local
  to the engine, including for RPC. The parser expands `${HOME}`, checks
  existence and rejects directories. A dash has no stdin meaning. A path
  alone still undergoes validation but does not select upload. With a method,
  missing or non-file input at request creation raises OPTION_ERROR (28).
  Open failure raises FILE_OPEN_ERROR (15), short read FILE_IO_ERROR (17).
* Content-Length comes from the source size. Keep the file unchanged and
  readable through all attempts. The sender measures it again at open and
  reads at most 256 KiB per chunk as the socket buffer drains. A repeated
  request starts at byte zero and can repeat a POST side effect. Retry
  eligibility follows ordinary HTTP handling. There is no upload resume.
* Upload validation accepts 2xx, passes 400 and above to normal HTTP error
  handling and rejects other final statuses including redirects with
  HTTP_PROTOCOL_ERROR (22). The response body follows the ordinary download
  output path and can still fail locally. There is no bounded in-memory
  response return. Total and completed lengths describe the response.
  Avoid combining byte-range and upload. Both can affect request headers,
  but upload validation bypasses range validation.
* Upload speed reflects bytes counted before socket delivery. **HTTP
  uploadLength stays zero**, even on success. [NetStat](../src/NetStat.cc)
  fills sessionUploadLength while [RequestGroup](../src/RequestGroup.cc)
  populates allTimeUploadLength only for a BitTorrent runtime. Both the
  handle and RPC read the latter, including when saving stopped results.

See [option handlers](../src/OptionHandlerFactory.cc),
[request sender](../src/HttpRequestCommand.cc) and
[response checks](../src/HttpResponse.cc). The engine itself accepts plain
HTTP and does not restrict the source to an Android engine directory.
An RPC client able to add jobs can select files readable by the engine.

## C++ session and event loop

One live Session per process. Serialize all access, including shutdown, on
one thread at a time. No background pump is supplied. Use a live Session*
as the first argument to all session operations below. Invalid pointers
are programmer errors. Read-only queries return values unless marked borrowed.
Normal recoverable failures are listed below. The API has no blanket
exception barrier.

| Call | Effect and result |
| --- | --- |
| libraryInit() | Initialize process platform and quiet console before any session. Returns 0 or -1 on recoverable platform failure. |
| SessionConfig() | Defaults keepRunning=false, useSignalHandler=true, downloadEventCallback and userData null. Disable signal handling when the host owns signals. keepRunning keeps idle polling alive without enabling RPC. |
| sessionNew(options, config) | Parse startup options and prepare the engine. Returns owned opaque Session* or null on setup failure. Keep callback and caller-owned userData alive through finalization. |
| run(s, RUN_DEFAULT) | Poll and execute until drained or halted, returning 0. Can block indefinitely with keepRunning. |
| run(s, RUN_ONCE) | Poll and process work, including immediate iterations. May block about a second. Call again on 1, stop on 0. The header reserves negative errors. The current loop returns 0 or 1. Neither reports job success. |
| shutdown(s, force=false) | Request normal or forced halt and skip the next wait. Returns 0. Continue pumping to termination. |
| sessionFinal(s) | Collect results, perform configured saves and destroy s. Returns 0 for success, last error or 7 for unfinished work without another error. Save failure can be logged separately. Never reuse s. |
| libraryDeinit() | Release platform after finalization. Returns 0. Pair once with successful initialization. Repeated teardown is unsafe. |

DownloadEventCallback(s, event, gid, userData) runs synchronously on the
notifying thread. Return 0 (ignored). Copy data before returning, keep work
short and avoid recursive polling or teardown. DownloadEvent values with
prefix EVENT_ON_ are DOWNLOAD_START, DOWNLOAD_PAUSE, DOWNLOAD_STOP (halt),
DOWNLOAD_COMPLETE, DOWNLOAD_ERROR and BT_DOWNLOAD_COMPLETE (payload ready,
seeding may continue). Check status for details.

## Job submission and control

A2Gid is uint64_t. gidToHex(gid) returns 16 hexadecimal digits.
hexToGid(text) requires a full nonzero 16-digit hex ID and returns 0 on
invalid input. isNull(gid) tests zero. Conversion does not check job existence.

KeyVals is an ordered vector of string pairs, long names without `--`.
Adds copy session defaults then parse initial options. Unknown and ineligible
keys in add/change calls are silently skipped. Repeat cumulative keys such
as header. Recognized invalid values can fail parsing. See the handler flags
in OptionHandlerFactory.cc for build-dependent availability and mutability.

All adds take s, optional output pointer (pass nullptr to discard), inputs
below, KeyVals and optional zero-based waiting position (default -1, negative
appends). Return 0 on normal processing, -1 on caught option errors or
unsupported metadata feature. A zero return can leave outputs untouched
when no group was produced. Initialize IDs to zero and check them. Job errors
arrive later through status and events.

| Call after s | Input and result |
| --- | --- |
| addUri(&gid, uris, options, position) | Vector of alternative URIs for one object, or magnet with BT support. Ignores local paths and force-sequential. Queues first produced group and writes its GID. Group creation is outside the option error catch. |
| addTorrent(&gid, torrentFile, webSeedUris, options, position) | Local torrent path and vector of web seeds. Queues first group and writes GID. Recoverable creation failure returns -1. |
| addTorrent(&gid, torrentFile, options, position) | Same with empty web seeds. |
| addMetalink(&gids, metalinkFile, options, position) | Local Metalink path. Queues generated groups and appends IDs to the supplied vector. Recoverable creation failure returns -1. |

Controls return 0 for accepted requests and -1 for missing live GID, invalid
state or caught parse errors unless specified. Active changes may take effect
on a later poll. Force defaults to false.

| Call after s | Effect and result |
| --- | --- |
| removeDownload(gid, force) | Request halt or forced halt of active work. Remove waiting work immediately if dependencies resolved, else fail. |
| pauseDownload(gid, force) | Request pause, optionally forcing a halt. Fails if the transition is refused. |
| unpauseDownload(gid) | Clear pause on a paused waiting group and request scheduling. |
| changePosition(gid, pos, how) | Move waiting item by signed offset from first, current or last (OFFSET_MODE_SET, OFFSET_MODE_CUR, OFFSET_MODE_END). Return clamped zero-based position, -1 for missing item or bad mode. |
| changeOption(gid, options) | Apply active or reserved changeable keys according to state. The C++ active call skips reserved-only changes. |
| changeGlobalOption(options) | Apply globally mutable keys to engine settings. |
| getGlobalOption(name), getGlobalOptions() | Borrowed string, empty for unknown/unset, or copied KeyVals of defined recognized settings. Copy references before mutation or teardown. |
| getActiveDownload() | Copied vector of active GIDs, possibly empty. |
| getGlobalStat() | GlobalStat with downloadSpeed and uploadSpeed in bytes/s and numActive, numWaiting (includes paused), numStopped (retained results). |

## DownloadHandle

getDownloadHandle(s, gid) allocates a handle for a live group or retained
result, or returns nullptr if unavailable. Call deleteDownloadHandle(handle)
once **before the next run or finalization**. Deletion accepts nullptr.
Copy borrowed references before changing state or deleting the handle.
Live speed statistics are captured at acquisition. Reacquire after polling.
Getters have no separate failure channel.

| Getter | Result |
| --- | --- |
| getStatus() | DOWNLOAD_ACTIVE, DOWNLOAD_WAITING, DOWNLOAD_PAUSED, or retained DOWNLOAD_COMPLETE, DOWNLOAD_REMOVED, DOWNLOAD_ERROR. |
| getErrorCode() | Last engine code for live jobs, final result for stopped jobs. See [error_code.h](../src/error_code.h), including -1 undefined, 0 finished, 31 removed. |
| getTotalLength(), getCompletedLength(), getUploadLength() | Total (can be zero before known), completed and all-time uploaded bytes. See HTTP limitation above. |
| getDownloadSpeed(), getUploadSpeed(), getConnections() | Bytes/s and connection count. All zero for stopped jobs. |
| getPieceLength(), getNumPieces(), getBitfield() | Piece size in bytes, count and binary availability string, high bit first from piece 0, spare bits clear. Empty when unavailable. |
| getInfoHash(), getBtMetaInfo() | Borrowed binary BT hash or empty. BtMetaInfoData copies announceList tiers, comment, creationDate (Unix seconds), mode (BT_FILE_MODE_NONE, SINGLE or MULTI with same prefix) and name when known. Non-BT or stopped jobs lack usable metadata. |
| getFollowedBy(), getFollowing(), getBelongsTo() | Borrowed vector of successor IDs, predecessor ID and parent ID respectively. Empty vector or zero when absent. |
| getDir(), getOption(name), getOptions() | Borrowed directory and option strings (empty for unavailable option), copied KeyVals for defined initial options. |
| getNumFiles(), getFiles(), getFile(index) | Count, copied vector or one FileData. Only 1 through count are valid. Indexing is unchecked and invalid input has undefined behavior. |

FileData carries index, path, length and completedLength in bytes, selected
flag and uris. Each UriData holds uri and status URI_USED or URI_WAITING.
File completion is computed from piece availability.

## Command line and RPC

Run `aria2c [OPTIONS] [URI | MAGNET | TORRENT_FILE | METALINK_FILE]...`.
URI alternatives normally describe one object. Use --force-sequential for
separate objects or --input-file for job lines with indented per-job options.
--dir and --out select local output. --header is repeatable. --help and
--version print information and exit. The process owns its loop, files and
diagnostics. Wait for exit and use the manual's EXIT STATUS table, not
progress text. Zero indicates success, nonzero indicates a problem such
as option parsing (28), I/O or a failed transfer. For multiple jobs inspect
individual results. The final status alone cannot identify each failure.

--enable-rpc starts the server (default port 6800). JSON-RPC 2.0 uses
/jsonrpc over HTTP or WebSocket, XML-RPC uses /rpc where compiled.
Use positional parameters. Prepend "token:SECRET" to aria2 calls when
rpc-secret is set, including each protected subcall. Use unique request IDs.
JSON replies carry result or error with code and message. XML uses faults.
Authorization, invalid required arguments, unavailable methods, ambiguous
or unknown GIDs and invalid state can produce faults. A successful submission
only admits work. Check tellStatus for subsequent errors. GIDs may be unique
hex prefixes on RPC input. Use full IDs to avoid ambiguity.

The following calls use the aria2. prefix unless qualified. Brackets denote
optional trailing arguments. Options are long-name dictionaries with string
values or lists for cumulative entries. Supply integer positions and counts.
Status counters, sizes and speeds usually arrive as decimal strings.
Results are serialized snapshots. A job outlives its client connection.
Stopped results disappear on eviction, purge or engine exit. The manual's
RPC INTERFACE section specifies nested fields and examples for each call.

| Method and inputs | Result and conditions |
| --- | --- |
| addUri(uris[, options[, position]]) | GID for one object. Empty or unusable URI list fails. Explicit insert positions for adds must be nonnegative. |
| addTorrent(torrent[, uris[, options[, position]]]) | Torrent bytes (base64 in JSON) and optional web seeds to GID. Requires BT and parseable input. |
| addMetalink(metalink[, options[, position]]) | Metalink bytes (base64 in JSON) to GID list. Requires Metalink and valid metadata. |
| remove(gid), forceRemove(gid) | Live GID on normal or forced removal request. Unresolved waiting dependencies can prevent removal. |
| pause(gid), forcePause(gid), unpause(gid) | GID on accepted pause, forced pause or resume. Resume requires paused waiting state. |
| pauseAll(), forcePauseAll(), unpauseAll() | Apply corresponding request to eligible groups and return OK. |
| tellStatus(gid[, keys]) | Live or retained status dictionary including requested available fields such as status, files, lengths, speeds, errorCode and errorMessage. Omit key list for all available fields. |
| tellActive([keys]), tellWaiting(offset, num[, keys]), tellStopped(offset, num[, keys]) | Lists of status dictionaries. Waiting includes paused. Offset starts at zero or counts backward from -1 at the end. Negative offset reverses traversal. Request a nonnegative count. |
| getFiles(gid), getUris(gid) | Live or retained file list with 1-based indices and URIs. getUris requires a live group and returns only the first file's URI/status pairs. |
| getPeers(gid), getServers(gid) | BT peer records for a live group with BT enabled, or per-file in-flight server records for an active job. Lists may be empty. |
| changePosition(gid, pos, how) | Waiting queue index after move. POS_SET, POS_CUR and POS_END correspond to C++ offset modes. Bad mode fails. |
| changeUri(gid, fileIndex, delUris, addUris[, position]) | Remove then insert URIs for a live file. Returns [removed count, added count]. Invalid 1-based file index fails. |
| getOption(gid), getGlobalOption() | Job (live or retained) or engine option dictionary. |
| changeOption(gid, options), changeGlobalOption(options) | OK on accepted live job or global edits. Ineligible keys can be ignored. RPC can pause and restart active work for reserved-only edits. |
| getGlobalStat() | Speeds and active, waiting, retained stopped and cumulative stopped counts. |
| purgeDownloadResult(), removeDownloadResult(gid) | OK after clearing history or deleting one retained result. Missing individual result fails. Files remain. |
| getVersion(), getSessionInfo() | Version and enabledFeatures, or sessionId for the current engine. |
| saveSession() | OK on serialization. Missing save-session filename or write failure faults. |
| shutdown(), forceShutdown() | OK on scheduled normal or forced engine halt. Connection may subsequently close. |
| system.multicall(methods) | Array of methodName/params records to ordered single-element success arrays or fault objects. Recursive calls fail. No rollback. |
| system.listMethods(), system.listNotifications() | Arrays of supported names for this build. |

WebSocket events carry an object containing gid in the params array.
aria2.onDownloadStart, onDownloadPause, onDownloadStop, onDownloadComplete,
onDownloadError and onBtDownloadComplete (each under aria2.) correspond to
the C++ events. No reply or durable replay. Refresh status after reconnect.
See [dispatch](../src/RpcMethodFactory.cc) and [handlers](../src/RpcMethodImpl.cc).
