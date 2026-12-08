# Image Steganography in C

## Project Overview

Image Steganography is a C programming project that hides secret information inside a BMP image using the **Least Significant Bit (LSB)** technique. It also allows extracting the hidden information from the encoded image.

The main objective is to provide a simple way to hide text data inside an image without significantly changing its visual appearance.

## Features

- Encode secret text into BMP images.
- Decode hidden information from encoded images.
- Uses the Least Significant Bit (LSB) technique.
- Supports secret text files.
- Stores hidden file extension and file size.
- Checks image capacity before encoding.
- Uses a magic string to identify encoded data.

## Technologies Used

- Programming Language: C
- Concepts: Pointers, File Handling, Structures, Bitwise Operations
- Image Format: BMP
- Compiler: GCC
- IDE: VS Code

## 📂 Project Structure

```text
Image-Steganography-C/
│
├── encode.c
├── decode.c
├── main.c
├── types.h
├── common.h
├── beautiful.bmp
├── secret.txt
├── Makefile
└── README.md
```

*Note: File names may vary according to your project implementation.*

## ⚙️ How It Works

### Encoding

1. Read the source BMP image.
2. Check whether the image has enough capacity.
3. Encode the magic string.
4. Encode the secret file extension.
5. Encode the secret file size.
6. Encode the secret file data using LSB.
7. Generate the output stego image.

### Decoding

1. Read the encoded BMP image.
2. Verify the magic string.
3. Extract the secret file extension.
4. Extract the secret file size.
5. Decode the hidden data.
6. Restore the original secret file.

##  Compilation

Compile using GCC:

```bash
gcc *.c -o steganography
```

Or use the provided Makefile if available.

## Usage

Run the executable:

```bash
./steganography
```

Choose the encoding or decoding operation and provide the required input files according to the program prompts.

## Applications

- Data hiding
- Information security
- Digital communication
- Educational understanding of steganography

## Learning Outcomes

- Improved understanding of C file handling.
- Practical implementation of bitwise operations.
- Experience with pointers and structures.
- Understanding of image-based data hiding.
- Improved debugging and problem-solving skills.

##  Author

**Thippeswamy H R**

GitHub: https://github.com/ThippeswamyHR

##  License

This project is intended for educational and learning purposes.
	
