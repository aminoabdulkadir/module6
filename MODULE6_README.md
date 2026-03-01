Module 6 – Modifying ls and whoami Commands

1. Problem Statement
In this module, the goal was to modify the source code of two coreutils commands:

1. ls – change the default output so that it always displays in long format (as if ls -l was used).
2. whoami – change the output so it prints a custom string “You are:” followed by the current user’s username.

These modifications demonstrate understanding of C system programming and command-line option parsing in GNU coreutils.

2. Solution
ls.c Modification
- Located the enum format and the format_opt variable in ls.c.
- Set the default format_opt = long_format; so that even when no options are passed, ls prints in long format.
- Rebuilt the binary using bash build_on_mac.sh.
- Tested with:
  build/coreutils-9.7/src/ls
- Output now includes permissions, owner, group, size, modification date, and filename by default.

whoami.c Modification
- Located the main() function.
- Added the line:
  printf("You are: %s\n", getlogin());
  after all initialization functions, so it prints the username with a custom message.
- Rebuilt the binary.
- Tested with:
  build/coreutils-9.7/src/whoami
- Output now shows:
  You are: <username>

3. Pros and Cons
Pros
- ls now immediately displays detailed information without additional flags.
- whoami provides a clear, customized message for the user.
- Both modifications are minimal and maintain all original functionality.

Cons / Limitations
- The whoami command may still print a second line in some environments due to GNU coreutils standard option parsing.
- Any future updates to the coreutils source may overwrite these changes.

4. Instructions to Compile and Run
1. Clone this repository to your local machine.
2. If on Mac:
   bash build_on_mac.sh
3. If on Windows:
   bash build_on_wsl.sh
4. Run the modified commands to validate:
   build/coreutils-9.7/src/ls
   build/coreutils-9.7/src/whoami
5. Take screenshots of the output for submission.

5. Screenshots
Uploaded into module6 folder)
