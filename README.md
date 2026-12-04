# repository-checks

The admin and backup jobs of the Enterprise Data Labs artefact repository at
`https://maven.enterprisedatalabs.org`. They live here, apart from the library mirrors. The
verifier has a repository of its own, `repository-verifier`, so that the GitHub App the repository
uses to start it can start nothing else.

| Job | What it does | When it runs |
|---|---|---|
| `admin.yml` | Promote (copy a verified release from the private staging store into the served store, write `maven-metadata.xml`), withdraw, unwithdraw, quarantine (hide the version's files; the locked copies stay as evidence) and unquarantine. | By hand, after the owner approves |
| `backup.yml` | Exports the repository's database, encrypts it to the owner's offline backup key, stores it and reads it back. | Every night |

Nothing here is secret. The credentials live in this repository's environments, each limited to
the `main` branch:

- `admin` (and `admin-dev` for the dev repository): required reviewer the owner. A storage key that
  reads the staging store and writes the served store, nothing else (secrets `STORE_KEY_ID`,
  `STORE_SECRET`), and the store's endpoint, region and two bucket names (variables
  `STORE_ENDPOINT`, `STORE_REGION`, `STAGING_BUCKET`, `ARTEFACTS_BUCKET`). The repository trusts
  this workflow, on `main`, by its OIDC identity.
- `backup`: a Cloudflare token for the database export, a storage key limited to the backup
  bucket (secrets `BACKUP_S3_KEY_ID`, `BACKUP_S3_SECRET`), the bucket's endpoint, region and name
  (variables `BACKUP_S3_ENDPOINT`, `BACKUP_S3_REGION`, `BACKUP_S3_BUCKET`), and the public half of
  the backup key.

Every action is pinned by commit SHA and every tool by version and SHA-256. No job prints a token,
key or other secret, because the logs of this repository are public.
