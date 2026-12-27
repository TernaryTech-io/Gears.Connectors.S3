# Gears.Connectors.S3

Use S3-compatible buckets as connected storage in Gears: AWS S3, MinIO, Wasabi, Cloudflare R2 and Backblaze B2.

This is the S3 connector for Gears, a self-hosted low-code builder for data-driven applications.
It ships with Gears, so there's nothing to install.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a bucket on AWS or an S3-compatible service.
- **Bucket picker:** choose the bucket from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **S3 access key** | An access key for AWS S3 or an S3-compatible service. |

## Pipeline nodes

| Node | Description |
| --- | --- |
| **S3: Create bucket** | Makes a bucket, unless it's there already. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.S3.Tests
```

Some tests start a server in Docker, and are skipped without it.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`.

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.S3/blob/main/LICENSE). Dependencies keep their own licenses.
