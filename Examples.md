# Detailed explanation
## Using Turinga for the first time
### Generating rotors
After you downloaded or compiled the executable you need rotors.
1. Open a terminal (`Strg + Alt + T` on Linux, `Windows + R` and then enter `cmd` on Windows`).
2. Use `cd` command to navigate to the directory containing the executable.
3. Type `./turinga21 genRot -r` to generate all possible rotors with a random seed or
   type `./turinga21 genRot -a <seed>` to generate all possible rotors for the seed `<seed>`.
   Remember to alter the command if you are working on Windows or your executable is named differently.

## Encrypt/ Decrypt
In order to decrypt properly the same rotors as for encryption must be used. In case you don't have them, generate them as described above using the correct seed.
Encryption and decryption can be don using the command `./turinga21 crypt <input_file> <key> <rotors> <output_file>`.
Explanation for the arguments and shortcuts can be found by the command `./turinga21 help crypt`.