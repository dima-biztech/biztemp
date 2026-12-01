# biztemp

Share a password with a colleague without sending it in clear text.
The password is encrypted with [age](https://github.com/FiloSottile/age) to the recipient's public SSH key. The recipient posts this key in the team channel. Only the matching private key can open the `.age` file. You can send the file in a direct message or by e-mail.

## Setup (once)

1. Install age. macOS: `brew install age`. Ubuntu: `sudo apt install age zsh`.
2. Make an Ed25519 SSH key if you have none: `ssh-keygen -t ed25519`.
3. Download `biztemp-encrypt` and `biztemp-decrypt` from this repository and run `chmod +x biztemp-encrypt biztemp-decrypt`.

## Receive a password

1. Run `cat ~/.ssh/id_ed25519.pub` and post the one line that it prints in the team channel. The line starts with `ssh-ed25519`. Use the key of the computer where you will open the file.
2. Post only the line from the file that ends with `.pub`. Never post the other file (it starts with `-----BEGIN`): that is your private key.
3. When you get the `.age` file, run `./biztemp-decrypt <path to the .age file>`. It tries the private keys in `~/.ssh` and prints the password. If your key has a passphrase, type it when age asks for it.

The password is shown on the screen. Do not run the script while you share your screen. Clear the terminal after you copy the password.

## Send a password

1. Copy the key line from the recipient's own message in the team channel.
2. Run `./biztemp-encrypt`. Paste the key line and press Return. Then paste the password and press Return. The password is not shown while you paste.
3. The script saves `biztemp.<8 characters>.age` in the current folder. Send this file to the recipient. If the recipient does not have `biztemp-decrypt` yet, send it too, or the recipient downloads it from this repository.

If the script ends before you paste the password, do not paste the password anywhere: delete the `.age` file if the script made one, check the key line and run again.

## If it does not work

1. "Paste one line that starts with ssh-ed25519 or ssh-rsa": the line is not complete or is not a public key.
2. biztemp-decrypt cannot open the file: your private key must be a file in `~/.ssh` and must match the line that you posted. Post the correct line and ask the sender to encrypt the password again.

## Notes

1. Security depends on the key line. Use only a line that the recipient posted from their own account. Anyone with the matching private key can open the file, also later. Delete the message and the file after the recipient has the password. If the wrong person can open a file, change the password.
2. The scripts need zsh and age. They run on macOS and Linux.
3. Only Ed25519 and RSA keys are used.
4. This repository holds no secrets.
