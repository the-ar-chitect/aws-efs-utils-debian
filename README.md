# Amazon EFS Utils for Debian 13 - Transparent builds

**Debian 13 (trixie) packages of the official AWS Elastic File System and S3 Utilities**

This repository automatically builds and publishes clean, verified `.deb` packages of [`amazon-efs-utils`](https://github.com/aws/efs-utils) for Debian 13.

- **Upstream version**: always the latest official AWS release (the newest `vX.Y.Z` tag of `aws/efs-utils`)
- **Checked every 6 hours**: a new version is built and verified on a clean Debian 13 container, then published
- **GCC 13 + current stable Rust** (required for current AWS SDK crates)
- **TRANSPARENCY**: no modifications to the upstream code; only the package release gets a `.debian13` suffix. The [workflow file](.github/workflows/build-efs-utils.yml) that produces every build is in this repository, and each release links to the run that built it.

---

> [!IMPORTANT]
> **Breaking change (December 2026): if you download with the old URL, please update it.**
>
> The rolling `amazon-efs-utils-debian13` release is retired: it no longer gets new versions and will be deleted. This old URL therefore stops serving the newest package:
>
> `https://github.com/the-ar-chitect/aws-efs-utils-debian/releases/download/amazon-efs-utils-debian13/amazon-efs-utils-latest.debian13_amd64.deb`
>
> Use this one instead (same file name, only the path changes); it always serves the newest version:
>
> `https://github.com/the-ar-chitect/aws-efs-utils-debian/releases/latest/download/amazon-efs-utils-latest.debian13_amd64.deb`

---

### 📥 Downloads

| What | Link |
|------|------|
| **Newest version** (stable URL) | [amazon-efs-utils-latest.debian13_amd64.deb](https://github.com/the-ar-chitect/aws-efs-utils-debian/releases/latest/download/amazon-efs-utils-latest.debian13_amd64.deb) |
| A specific version | [Releases](https://github.com/the-ar-chitect/aws-efs-utils-debian/releases): one release per version, e.g. `amazon-efs-utils-4.0.1-1.debian13_amd64.deb` |

Each release holds the same package twice: once with its version in the file name, and once under the fixed name `amazon-efs-utils-latest.debian13_amd64.deb`, which is what the stable URL serves from the release marked **Latest**.

---

### 🚀 Quick Install

```bash
# 1. Download the newest package
wget https://github.com/the-ar-chitect/aws-efs-utils-debian/releases/latest/download/amazon-efs-utils-latest.debian13_amd64.deb

# 2. Install
sudo apt-get install -y ./amazon-efs-utils-latest.debian13_amd64.deb

# 3. (Optional) Configure region
sudo mkdir -p /etc/amazon/efs
sudo tee /etc/amazon/efs/efs-utils.conf > /dev/null <<EOF
[default]
region = us-east-1
EOF
```

Now you can mount EFS the normal way:

```bash
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs
```

---

### 🔐 Verify a Download (optional)

Every release after `4.0.1-1` comes with a signed [build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations). With the [GitHub CLI](https://cli.github.com/):

```bash
gh attestation verify amazon-efs-utils-latest.debian13_amd64.deb --repo the-ar-chitect/aws-efs-utils-debian
```

This confirms the file was built by this repository's workflow and shows the exact run and commit. The SHA-256 of every file is also listed next to it on its release page.

---

### 🔧 How It Works

- Every 6 hours (or when started by hand), GitHub Actions looks up the newest `vX.Y.Z` tag of `aws/efs-utils` and the package version (`VERSION-RELEASE`) in its `build-deb.sh`
- If that version has no release here yet, the workflow:
  - builds it from that exact upstream commit inside a clean `debian:trixie` container, with the `.debian13` release suffix (e.g. `4.0.1-1.debian13`)
  - installs the package and checks its binaries
  - publishes a release `amazon-efs-utils-debian13-v<version>` with the package and its attestation, and marks it **Latest**
- Published releases are never changed afterwards
- The build has read-only access; only the publish step can write to this repository. Actions are pinned to commit SHAs and kept up to date by Dependabot

To build and verify the current version again without publishing anything, run the workflow by hand with **rebuild** ticked.

---

### 🛠️ Building Locally

If you want to build it yourself:

```bash
git clone https://github.com/the-ar-chitect/aws-efs-utils-debian.git
cd aws-efs-utils-debian
# (see the build job in .github/workflows/build-efs-utils.yml for the exact steps)
```

---

### 📜 License

- The packages are built from the official [`amazon-efs-utils`](https://github.com/aws/efs-utils), which is licensed under the [MIT License](https://github.com/aws/efs-utils/blob/master/LICENSE).
- This repository (the build automation) is also MIT licensed; see [LICENSE](LICENSE).

---

### 🙏 Credits

- Official AWS EFS Utils: [aws/efs-utils](https://github.com/aws/efs-utils)
- Built and maintained with ❤️ using GitHub Actions

---

**Questions or issues?** Open an issue or just ping me — happy to help!
