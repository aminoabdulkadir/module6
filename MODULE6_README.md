README.md

Module 6: Modifying ls and whoami

1. Problem Statement
--------------------
In this module, we modified the source code for the `ls` and `whoami` commands. 

- `ls`: The default output now shows the long format (like `ls -l`).  
- `whoami`: The command now prints "You are: " followed by the user name.

2. Solution
-----------
- Edited `ls.c` to set `format = long_format` by default.  
- Edited `whoami.c` to include `printf("You are: %s\n", getlogin());`.  
- Compiled the code using the provided build scripts (`build_on_mac.sh` for Mac).  
- Verified that the modified commands display the new behavior.

3. Pros and Cons
----------------
Pros:
- `ls` shows detailed file information by default.
- `whoami` clearly identifies the logged-in user.
- Easy to verify and reproduce with the provided scripts.

Cons:
- Hard-coded defaults may override user preferences for `ls`.  
- Modifications are local and require compilation to see changes.

4. Screenshots
--------------
Included:
- `ls long format output screenshot.png`
- `whoami custom output screenshot.png`
