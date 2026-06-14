# vigenere-cipher-app

A Vigenère Cipher encryption and decryption tool built with HTML, CSS, and JavaScript.

## About

Implements the classical Vigenère polyalphabetic substitution cipher from scratch — no libraries used. Enter a plain text message and a key to encrypt it, then decrypt it back and compare with the original.

## Features

- [x] Plain text input field
- [x] Encryption key input field (letters only)
- [x] Encrypt button to cipher the message
- [x] Decrypt button (disabled until encryption is done)
- [x] Encrypted and decrypted results displayed in the result field
- [x] Compare button shown after decryption to verify match (bonus)
- [x] Error message shown if Compare detects differences (bonus)
- [x] Step indicator showing current stage (Input → Encrypted → Decrypted)
- [x] Input validation with clear error messages
- [x] Non-letter characters preserved as-is during encryption
- [x] Developer security reflection answers included on the page

## How It Works

The Vigenère Cipher shifts each letter in the plain text by an amount determined by the corresponding letter in the repeating key:
- Encrypt: `(plainChar + keyChar) mod 26`
- Decrypt: `(cipherChar - keyChar + 26) mod 26`

No `eval()` and no external libraries used.

## Tech Stack

- HTML
- CSS
- JavaScript (vanilla)

## How to run

Open `index.html` in your browser — no build tools needed.
