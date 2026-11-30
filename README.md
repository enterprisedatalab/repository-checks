# repository-checks

The jobs that check and look after the Enterprise Data Labs artefact repository at
`https://maven.enterprisedatalabs.org`. They live here, apart from the library mirrors, so that a
mirror can never change the checks applied to its own files.

| Job | What it does | When it runs |
|---|---|---|
| `verify.yml` | Downloads every newly published file and checks its SHA-256, our OpenPGP signature, our cosign signature and GitHub's build attestation. Only verified files are ever served. | Started by the repository after each accepted publish, once a day as a safety net, and by hand |
| `admin.yml` | Promote, withdraw, unwithdraw, quarantine and unquarantine. A quarantine also keeps a checked forensic copy and removes the release from the mirror. | By hand, after the owner approves |
| `backup.yml` | Exports the repository's database, encrypts it to the owner's offline backup key, stores it and reads it back. | Every night |

Nothing here is secret. The credentials live in this repository's environments, each limited to
the `main` branch:

- `verify`: none. The repository trusts this workflow by its GitHub OIDC identity.
- `admin`: required reviewer the owner. The operations GitHub App (it may change contents of the
  mirrors it is installed on), and a storage key limited to the forensic bucket.
- `backup`: a Cloudflare token for the database export, a storage key limited to the backup
  bucket, and the public half of the backup key.

Every action is pinned by commit SHA and every tool by version and SHA-256. No job prints a token,
key or other secret, because the logs of this repository are public.
