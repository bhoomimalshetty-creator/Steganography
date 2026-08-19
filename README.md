# Image Steganography

## 📌 Description

Image Steganography is a C-based project that hides secret information inside a BMP image without noticeably changing the appearance of the image.

The project uses the Least Significant Bit (LSB) technique to encode and decode secret data within the image.

## 🎯 Objective

The main objective of this project is to securely hide confidential information inside an image and retrieve the hidden information when required.

## ✨ Features

- Encode secret text into a BMP image
- Decode hidden text from a BMP image
- Uses LSB-based steganography
- Preserves the visual appearance of the image
- Supports command-line arguments
- Performs file handling using C

## 🛠️ Technologies Used

- C Programming
- File Handling
- Bitwise Operations
- Pointers
- Structures
- Command Line Arguments
- BMP Image Format

## ⚙️ Working

### Encoding

1. Read the source BMP image.
2. Open the secret file containing the message.
3. Copy the BMP header and required image data.
4. Hide the secret data bits inside the image pixels using the LSB technique.
5. Store the encoded data in a new BMP image.

### Decoding

1. Open the encoded BMP image.
2. Read the hidden data from the LSBs of the image pixels.
3. Extract the secret information.
4. Store the decoded message in the output file.

## 📂 Project Structure

```text
Image-Steganography/
│
├── main.c
├── encode.c
├── encode.h
├── decode.c
├── decode.h
├── types.h
├── common.h
└── README.md
