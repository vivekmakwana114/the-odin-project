# Configure GitHub SSH to PC

## Useful when cloning a project using the SSH link. It's differ PC to PC.

### Generate an Ed25519 key :

```powerhshell ssh-keygen -t ed25519 -C "your-github@email.com"
```

- Press Enter to a ccept the default file location.
- Set a passphrase if desired.
- Confimr the passphrase.

### Start SSH Agent :

```powershell eval "$(ssh-agent -s)"```

### Add Your Key :

```powershell ssh-add ~/.ssh/id_ed25519```

### Copy Your Public Key :

```powershell cat ~/.ssh/id_ed25519.pub```

### Copy The Key and Add into GitHub Account

1. Go to GitHub SSH keys
2. Click new SSH key
3. Give it a title
4. Select authentication key
5. Paste your public key and save


### Test The Connection :
ssh -T git@github.com



