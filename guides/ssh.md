# SSH

SSH lets you open a terminal session on another machine. You need an account with access, the machine's hostname or IP address, and an SSH server running on it.

## Connect to another machine

Replace `alice` with your username **on the remote machine**. Use the machine's hostname or IP address. If the server uses a custom port, add `-p` followed by the port number provided by its administrator. The default port is 22.

```bash
ssh alice@server.example.com
ssh alice@192.0.2.10
ssh -p 2222 alice@server.example.com
```

On your first connection, compare the displayed host key fingerprint with the fingerprint provided by the administrator before accepting it. Type `exit` to close the session. [`ssh` manual](https://man.openbsd.org/ssh)

## Generate an SSH key on your computer

Run this command in a terminal on macOS or Linux, or in Windows PowerShell with the OpenSSH client installed.

```bash
ssh-keygen -t ed25519 -C "my-computer"
```

Press Enter to accept the default path if it's available. If a key already exists at that path, reuse it or choose a different filename and update the paths in the examples below. Choose a passphrase to protect the new private key.

- `id_ed25519.pub` is the public key you can add to GitHub or the remote machine.
- `id_ed25519` is the private key you keep on your computer.

[`ssh-keygen` manual](https://man.openbsd.org/ssh-keygen)

## Add the key to another machine

On macOS or Linux, use the following command if `ssh-copy-id` is available and you already have a way to sign in to the remote machine.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@server.example.com
```

If `ssh-copy-id` is unavailable, ask the administrator to add the full line of your public key to the `~/.ssh/authorized_keys` file for your account on the Linux server.

To display that line, run `cat ~/.ssh/id_ed25519.pub` on macOS or Linux, or `Get-Content ~/.ssh/id_ed25519.pub` in PowerShell.

Test the connection using public key authentication. The `-i` option points to your local private key, and SSH may ask for its passphrase.

```bash
ssh -o PreferredAuthentications=publickey -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 alice@server.example.com
```

[Ubuntu Server OpenSSH guide](https://ubuntu.com/server/docs/how-to/security/openssh-server/)

## Add the key to GitHub

1. Display the public key using the command in the previous section and copy the entire line.
2. On GitHub, go to **Settings → SSH and GPG keys → New SSH key** and paste the public key as an authentication key. [GitHub guide to adding a key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
3. Test the connection with the command below. On your first connection, compare the displayed fingerprint with GitHub's published fingerprints before accepting it. GitHub confirms authentication by displaying your username. [GitHub SSH fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) · [GitHub guide to testing the connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

```bash
ssh -T git@github.com
```

If you chose a custom filename, load the corresponding private key into your SSH agent so Git can use it. [Set up the SSH agent on macOS, Windows, or Linux](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

You can now [clone a repository](git.md#clone-a-github-repository) using the SSH URL provided by GitHub.

[Back to contents](../README.md)
