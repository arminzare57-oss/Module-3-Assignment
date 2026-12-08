# Module 3 Assignment
# Text Encryption and Decryption Script by Armin Zare zadeh

I created a python script with the job to take text from a user and be able to sucessfully encrypt the user's text
With the addition providing the user who encrypted the text with a key that they can also use to decrypt their message using the same script.

# Requirements 
- Python
- Cryptography Module:
You must install the cryptography module before running the script or you'll end up getting a error due to you not having it installed.
---
# What Modules did I use

I used one and only one module; the cryptography module, the module uses fernet and from my research it's symmetric encryption so the same key it uses to encrypt can be used to decrypt the same file/text

# How do you run my script

I personally did all my building in thonny so all I had to do was press F5 to run my script.  However if your planning on running it on a terminal you could use the command:

---

# Encrypting the message

For Encryption
```text
Would you like to encrypt or decrypt today? encrypt
Enter the name of the file you like encrypt or decrypt: MyStudentNumber
Enter the message you want to encrypt: 000881169
Encrypted: gAAAAABrF4iZd2f615rGrlHKXnkMzAHGZHQfB11dDIONTC8hVmRPG4jq7yKA_a75NKCJyROhQ_-Vxqw5R8gg6rKTHcV_bH_3ng==
Message saved to MyStudentNumber.txt
The key for your file is saved to MyStudentNumberkey.txt. Your gonna need it to decrypt your message.
```

# For Decryption 

Your going to need to go inside the file where your key is saved, and copy it to your clipboard and paste it into the script for it to work

```text
Would you like to encrypt or decrypt today? decrypt
Enter the name of the file you like encrypt or decrypt: MyStudentNumber
You can now enter your key to decrypt: RJ1P8lHLwLnT_z7bZlITvf38zN9yEEYPNai3jQH4VVI=
Decrypted: 000881169
```

# Where are your file saved too
I personally did everything inside Thonny so it would automatically save it to the C:\Users\Armin\Python\PythonFiles folder which is Thonny's default spot to save files.  However if you were to run it through a terminal it would save the file to whichever directory your inside when running the script



