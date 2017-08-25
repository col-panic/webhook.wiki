# Webhook example file transfer

## Webhook configuration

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
      	"filename": "filenameInHook",
      	"base64decode": true
      }
    ],
    "include-command-output-in-response": true
  }
]
</pre>

## Sample JSON content


## Sample curl script
<pre>
#!/bin/bash
curl -H "Content-Type:application/json" -X POST -d @testRequest.json http://localhost:9000/hooks/test-file-webhook
</pre>