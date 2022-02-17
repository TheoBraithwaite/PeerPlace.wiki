# PeerPlace XOR Encryption

PeerPlace uses the XOR encryption technique to hide passwords stored in the user list's CSV.
XOR encryption uses plain text and a key to encrypt information. A randomly generated key will ensure information is stored more securely than a static key that doesn't change.

For this example, my text will be **password** and my key will be **order**.
Converting the first letter, p, of my password to binary means that p would be 01110000, or ASCII 112.