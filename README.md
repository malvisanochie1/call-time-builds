# call-time-builds

Build and deploy jobs for a private project. The code itself is not here: each job
reads it with a read-only token kept as a secret, and the logs print no code, keys,
addresses or results.

| Job | When |
|---|---|
| Deploy face training | On request |
| GPU worker image | On request |
| Face engine (CPU check) | On request |
| Scheduled jobs | Every 15 minutes |
| Database backup | Nightly |
| Check secrets | On request |
