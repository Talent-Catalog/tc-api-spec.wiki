A GPG key is a cryptographic tool used to sign software artefacts. It is used to confirm authenticity and that an artefact hasn’t been tampered with. When publishing to Maven Central, we need to sign our artefacts with a GPG key to establish trust with users. Users can verify that the artefact indeed comes from the stated source and is intact.

## Creating and Configuring GPG Keys for Gradle Signing

This Wiki page explains how to create a GPG key pair, export the secret key for Gradle signing, distribute the public key, and configure the necessary environment variables for use in our build and artefact promotion to Maven Central. It is reference information in case we need to repeat these steps again. In practice, artefacts will be promoted from our CI pipeline (via a Git Action) for which a GPG key pair has already been generated using the steps below.

### 1. Install GPG

If you don't already have GPG installed on your machine, install it using Homebrew:

```bash
brew install gnupg
```

### 2. Generate a GPG Key Pair

Create a new key pair by running:

```bash
gpg --full-generate-key
```

Follow the prompts to choose the key type, key size, expiration date, and to enter a user ID and passphrase.

### 3. List Generated Keys

To list the generated secret keys along with their key IDs, use:

```bash
gpg --list-secret-keys --keyid-format LONG
```

Locate the key you wish to use for signing. Note the last 8 characters of the "sec" string value which will be used (prefixed with `0x`) as the GPG_SIGNING_KEY_ID environment variable (see below).

### 4. Export Your Secret Key for Gradle

Gradle requires the secret key to be available in memory for in-memory signing. Export the secret key to a file:

```bash
gpg --no-default-keyring --export-secret-keys KEY_ID > secret.gpg
```

Replace `KEY_ID` with the full key ID (the one shown in the key list in step 3).

### 5. Distribute Public Key

For others (and for repository verification) to access the public key, send it to a public key server. For example, you can use:

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys KEY_ID
```

Replace `KEY_ID` with the key’s ID. This publishes the public key so that others can verify signatures created with the associated private key.

### 6. Set Up Environment Variables

To use in-memory signing with Gradle, set the following environment variables must be set in the local environment (shared in the same way as other secrets) or as Git secrets for Git Actions:

- **GPG_SIGNING_KEY_ID:**  
  This should be the last 8 characters of the secret key’s ID (prefixed with `0x`). For example, if the key is `ABCD1234EF567890`, then set `GPG_SIGNING_KEY_ID` to `0xEF567890` (if that’s the last 8 characters).

- **GPG_SIGNING_PASSWORD:**  
  This is the passphrase used when generating the GPG key pair.

- **GPG_SECRET_KEY:**  
  This should contain the full contents of the `secret.gpg` file exported in step 4. This is loaded as a multi-line string environment variable, ensuring that the newlines are preserved.

For example, in a Unix-like shell you might set them temporarily with:

```bash
export GPG_SIGNING_KEY_ID="0xYOURKEYID"
export GPG_SIGNING_PASSWORD="your_passphrase_here"
export GPG_SECRET_KEY="$(cat secret.gpg)"
```

For GitHub Actions, these values are added as repository secrets and then referenced in the workflow file.
