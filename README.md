Upload to the WEBSITE repo (www.aisleagent.co.uk), not the app repo:
- invite.html -> /invite.html (serve at /invite)
- .well-known/assetlinks.json -> /.well-known/assetlinks.json
Verify fingerprints in Play Console > Setup > App integrity before
publishing; assetlinks must contain upload + Play app-signing SHA-256.
