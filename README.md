# LSP

Start a language server with `LspClient.start` and send its initialization
request with `initialize`. Poll for responses, notifications, server
requests, and process exit. Request and response payloads are JSON text.
Use `answer` or `reject_request` to reply to a server request.

Open documents by URI, including virtual documents. Pass a document URI
when sending a request to check whether the response is stale. Restarting
the client opens its current documents on the replacement server.

Use the negotiated encoding to convert between byte offsets and protocol
positions. The workspace edit helpers group edits by file and apply text
edits to a supplied buffer. The caller decides when to write the result.

`LspWatched` tracks file watch registrations from the server. Pass file
events to `wants` to match their path and event kind against the registered
patterns before sending a notification.
