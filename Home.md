# Webhook example file transfer

<pre>
[
  {
    "id": "test-file-webhook",
    "execute-command": "/bin/ls",
    "command-working-directory": "/tmp",
    "pass-file-to-command":
    [
      {
      	"source": "payload",
      	"name": "binary",
      	"filename": "filenameInHook",
      	"base64decode": true
      }
    ],
    "include-command-output-in-response": true
  }
]
</pre>