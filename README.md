# biztemp

Share a password with a colleague without sending it in clear text.
The password is encrypted with [age](https://github.com/FiloSottile/age) to the public SSH keys on the recipient's GitHub account. Only a private key that matches one of these keys can open the `.age` file. You can send the file in a direct message or by e-mail.

## Setup (once)

1. Install age. macOS: `brew install age`. Ubuntu: `sudo apt install age zsh`.
2. Make an Ed25519 SSH key if you have none: `ssh-keygen -t ed25519`.
3. Add the public key (`~/.ssh/id_ed25519.pub`) to your work GitHub account: Settings, SSH and GPG keys, New SSH key.
4. Download `biztemp-encrypt` and `biztemp-decrypt` from this repository and run `chmod +x biztemp-encrypt biztemp-decrypt`.

## Send a password

Ask the recipient for their work GitHub user name. Run `./biztemp-encrypt`, type the user name, paste the password and press Return. The password is not shown while you paste.
The script saves `<recipient user name>.<8 characters>.age` in the current folder. Send this file to the recipient.
The recipient gets `biztemp-decrypt` from this repository, not from a message.

## Receive a password

Run `./biztemp-decrypt <path to the .age file>`. It tries the private keys in `~/.ssh` and prints the password. If your key has a passphrase, type it when age asks for it.
The password is shown on the screen. Do not run the script while you share your screen. Clear the terminal after you copy the password.

## If it does not work

1. "has no public Ed25519 or RSA SSH keys": the recipient must do setup steps 2 and 3 first.
2. biztemp-decrypt cannot open the file: your private key must be a file in `~/.ssh`, and its public key must be on your GitHub account before the sender encrypts. Fix this, then ask the sender to encrypt the password again.

## Notes

1. Security depends on the recipient's GitHub account. If another person controls that account when you encrypt, that person can add a key and open the file. Anyone with one of the recipient's private keys can open the file, also later. Delete the message and the file after the recipient has the password. If the wrong person can open a file, change the password.
2. `biztemp-encrypt` uses macOS tools. On Linux only `biztemp-decrypt` works.
3. Only Ed25519 and RSA keys are used.
4. This repository holds no secrets.
