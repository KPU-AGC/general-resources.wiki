## Introduction
Our lab has a computational server (`Deoxys`) which we use for some medium-to-large scale processing. The safe and efficient way that we access this server is via SSH key authentication. This document provides step-by-step documentation for setting up and accessing the computational server.

## Table of contents
 * [Preamble](#preamble)
 * [Generating an SSH key](#generating-an-ssh-key)
 * [Transferring your public SSH key to the server](#transferring-your-public-ssh-key-to-the-server)
 * [Logging in with your SSH key](#logging-in-with-your-ssh-key)
 * [Managing your SSH keys](#managing-your-ssh-keys)
 * [Troubleshooting](#troubleshooting)

## Preamble
SSH (Secure Shell) is a cryptographic network protocol that allows secure data communication between two networked computers. Using SSH keys, you can automate the authentication process without needing to type in a password every time.

Ensure that you have an SSH client installed. For Windows users, you can use the built-in SSH client in Windows 10 or later, or install a third-party tool like Putty. For macOS and Linux, SSH is typically pre-installed.

## Generating an SSH key
The first step is to generate your key.
This is the most straightforward way to do so:
Open your terminal or SSH client. Enter the following command:
```
ssh-keygen
```
Follow the on-screen instructions. You'll be prompted to choose a save location for your keys. By default, they're saved to `~/.ssh/id_rsa`.
Set a passphrase for an extra layer of security (optional). It provides an extra layer of comfort to have a passphrase, but this is technically not required for access. If you do decide to use a passphrase, make sure to remember it--you will be required to enter it when accessing the server.

At the end of this process, you'll have two files: a public key (`id_rsa.pub`) and a private key (`id_rsa`). Never share your private key.

## Transferring your public SSH key to the server
To be allowed access, your key must be added to the list of authenticated keys on the server. For this, contact one of the server administrators and send them your public key (`id_rsa.pub`).

## Logging in with your SSH key
Once you've set up your SSH key on the server, you can log in using:
```
ssh <username>@<server_address>
```
If you set a passphrase when generating your key, you'd be prompted to enter it now.

## Managing your SSH keys
To add more keys, repeat the key generation process with a different filename. Remember, NEVER share your private key. It's like a password, and if someone gets it, they can access the server as you.

## Troubleshooting
- Permission Denied (publickey): This error usually means the server doesn't have your public key. Make sure you've correctly transferred your public key.
- For any additional issues or advanced setup, contact the systems administrators.


## Changelog
- 1.0.0 (October 4 2023): Initial draft of document.