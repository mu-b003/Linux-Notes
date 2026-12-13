

---

# 1. Navigation and Directory Commands

## 1.1 `pwd` – Print Working Directory

**Purpose:** Displays the full path of the current working directory.

**Syntax:**

```
pwd
```

**Example:**

```
pwd
```

**Explanation:**

- Displays the directory you are currently working in.
    
- Helps you identify your current location in the Linux filesystem.
    

**Expected Result:**

```
/home/user
```

The result depends on your username and current directory.

---

## 1.2 `ls` – List Directory Contents

**Purpose:** Displays files and directories in the current location.

**Syntax:**

```
ls
```

**Example:**

```
ls
```

**Explanation:**

- Lists files and directories.
    
- Does not display hidden files by default.
    

**Expected Result:**

```
Documents  Downloads  Music  Pictures
```

---

## 1.3 `ls -l` – Detailed Directory Listing

**Purpose:** Displays files and directories with detailed information.

**Example:**

```
ls -l
```

**Explanation:**  
Displays:

- File permissions.
    
- Number of links.
    
- Owner.
    
- Group.
    
- File size.
    
- Modification date.
    
- File or directory name.
    

**Expected Result:**

```
-rw-r--r-- 1 user user 1200 Dec 2 10:30 notes.txt
```

---

## 1.4 `ls -a` – Show Hidden Files

**Purpose:** Displays all files, including hidden files.

**Example:**

```
ls -a
```

**Explanation:**

- Linux hidden files usually start with a dot (`.`).
    
- This command displays hidden configuration files.
    

**Expected Result:**

```
.  ..  .bashrc  .profile  Documents
```

---

## 1.5 `cd` – Change Directory

**Purpose:** Moves from one directory to another.

**Syntax:**

```
cd directory_name
```

**Example:**

```
cd linux-practice
```

**Explanation:**  
Moves into the `linux-practice` directory.

---

## 1.6 `cd ..` – Move to Parent Directory

**Purpose:** Moves one directory level upward.

**Example:**

```
cd ..
```

**Explanation:**  
If you are inside:

```
/home/user/linux-practice
```

Running `cd ..` takes you to:

```
/home/user
```

---

## 1.7 `cd ~` – Go to Home Directory

**Purpose:** Takes you directly to your personal home directory.

**Example:**

```
cd ~
```

**Explanation:**  
Regardless of your current location, this command takes you to your home directory.

---

## 1.8 `clear` – Clear Terminal Screen

**Purpose:** Clears the visible terminal screen.

**Example:**

```
clear
```

**Explanation:**  
Removes previously displayed terminal output from the screen. It does not delete files or command history.

---

# 2. File and Directory Management Commands

## 2.1 `mkdir` – Make Directory

**Purpose:** Creates a new directory.

**Syntax:**

```
mkdir directory_name
```

**Example:**

```
mkdir linux-practice
```

**Explanation:**  
Creates a directory named `linux-practice` in the current location.

**Verify:**

```
ls
```

You should see:

```
linux-practice
```

---

## 2.2 `touch` – Create an Empty File

**Purpose:** Creates a new empty file if it does not exist.

**Syntax:**

```
touch filename
```

**Example:**

```
touch notes.txt
```

**Explanation:**  
Creates an empty file called `notes.txt`.

**Verify:**

```
ls
```

---

## 2.3 `cp` – Copy Files

**Purpose:** Copies a file from one location to another.

**Syntax:**

```
cp source destination
```

**Example:**

```
touch original.txt
cp original.txt backup.txt
```

**Explanation:**

- `original.txt` is the source file.
    
- `backup.txt` is the new copied file.
    
- The original file remains unchanged.
    

**Verify:**

```
ls
```

Expected:

```
original.txt  backup.txt
```

---

## 2.4 `mv` – Move or Rename Files

**Purpose:** Moves files or directories, or changes their names.

**Example 1 – Rename a file:**

```
touch old-name.txt
mv old-name.txt new-name.txt
```

**Explanation:**  
Changes the filename from `old-name.txt` to `new-name.txt`.

**Example 2 – Move a file:**

```
mkdir documents
mv new-name.txt documents/
```

**Explanation:**  
Moves `new-name.txt` into the `documents` directory.

**Verify:**

```
ls documents
```

---

## 2.5 `rm` – Remove Files

**Purpose:** Deletes files.

**Syntax:**

```
rm filename
```

**Example:**

```
touch unwanted.txt
rm unwanted.txt
```

**Explanation:**

- Creates `unwanted.txt`.
    
- Deletes `unwanted.txt`.
    
- The file is removed from the directory.
    

**Verify:**

```
ls
```

**Warning:** `rm` can permanently delete files. Always check the filename before executing it.

---

## 2.6 `rmdir` – Remove Empty Directories

**Purpose:** Deletes an empty directory.

**Example:**

```
mkdir empty-folder
rmdir empty-folder
```

**Explanation:**

- Creates `empty-folder`.
    
- Removes it because it contains no files.
    

**Important:** `rmdir` cannot remove a directory containing files or subdirectories.

---

## 2.7 `rm -r` – Remove Directories Recursively

**Purpose:** Deletes a directory and everything inside it.

**Example:**

```
mkdir -p test-folder/subfolder
touch test-folder/file.txt
touch test-folder/subfolder/data.txt
rm -r test-folder
```

**Explanation:**

- Creates a directory named `test-folder`.
    
- Creates a subdirectory and two files.
    
- Deletes the entire directory structure and its contents.
    

**Warning:** This command is destructive. Only use it on directories you intentionally want to delete.

---

# 3. File Reading and Editing Commands

## 3.1 `cat` – Display File Contents

**Purpose:** Displays the contents of a text file.

**Example:**

```
echo "Welcome to Linux" > welcome.txt
cat welcome.txt
```

**Explanation:**

- Creates `welcome.txt` containing the text `Welcome to Linux`.
    
- Displays the contents of the file.
    

**Expected Result:**

```
Welcome to Linux
```

---

## 3.2 `less` – Read Files Page by Page

**Purpose:** Opens a file for interactive reading.

**Example:**

```
less welcome.txt
```

**Explanation:**

- Opens the file in a scrollable viewer.
    
- Use the arrow keys or Page Up and Page Down to navigate.
    
- Press `q` to exit.
    

---

## 3.3 `head` – Display First Lines

**Purpose:** Displays the first 10 lines of a file by default.

**Example:**

```
seq 1 20 > numbers.txt
head numbers.txt
```

**Explanation:**

- Creates a file containing numbers from 1 to 20.
    
- Displays the first 10 lines.
    

**Expected Result:**

```
1
2
3
4
5
6
7
8
9
10
```

---

## 3.4 `tail` – Display Last Lines

**Purpose:** Displays the last 10 lines of a file by default.

**Example:**

```
tail numbers.txt
```

**Explanation:**  
Displays the last 10 lines of `numbers.txt`.

**Expected Result:**

```
11
12
13
14
15
16
17
18
19
20
```

---

## 3.5 `nano` – Text Editor

**Purpose:** Opens a terminal-based text editor.

**Example:**

```
nano notes.txt
```

**Explanation:**

- Opens or creates `notes.txt`.
    
- Type your text into the editor.
    
- Press `Ctrl + O` to save.
    
- Press `Enter` to confirm the filename.
    
- Press `Ctrl + X` to exit.
    

---

# 4. System Information Commands

## 4.1 `whoami` – Current User

**Purpose:** Displays the username of the currently logged-in user.

**Example:**

```
whoami
```

**Expected Result:**

```
user
```

---

## 4.2 `uname` – Kernel Information

**Purpose:** Displays the operating system kernel name.

**Example:**

```
uname
```

**Expected Result:**

```
Linux
```

---

## 4.3 `uname -a` – Detailed System Information

**Purpose:** Displays detailed kernel and system information.

**Example:**

```
uname -a
```

**Explanation:**  
Shows information such as:

- Kernel name.
    
- Hostname.
    
- Kernel release.
    
- Kernel version.
    
- Hardware architecture.
    

---

## 4.4 `date` – Display Date and Time

**Purpose:** Displays the current system date and time.

**Example:**

```
date
```

---

## 4.5 `cal` – Calendar

**Purpose:** Displays a calendar in the terminal.

**Example:**

```
cal
```

**Explanation:**  
Displays the current month's calendar. Install the `ncal` package if the command is unavailable on your distribution.

---

## 4.6 `uptime` – System Running Time

**Purpose:** Displays how long the system has been running.

**Example:**

```
uptime
```

**Explanation:**  
Shows:

- Current time.
    
- System uptime.
    
- Number of logged-in users.
    
- System load averages.
    

---

## 4.7 `hostname` – Computer Name

**Purpose:** Displays the system's hostname.

**Example:**

```
hostname
```

---

# 5. System Resource Monitoring Commands

## 5.1 `top` – Monitor Running Processes

**Purpose:** Displays running processes and system resource usage in real time.

**Example:**

```
top
```

**Explanation:**  
Shows:

- CPU usage.
    
- Memory usage.
    
- Running processes.
    
- Process IDs.
    
- System load.
    

Press `q` to exit.

---

## 5.2 `free -h` – Memory Usage

**Purpose:** Displays RAM and swap memory information.

**Example:**

```
free -h
```

**Explanation:**

- `free` displays memory information.
    
- `-h` displays values in a human-readable format such as MB and GB.
    

---

## 5.3 `df -h` – Disk Space Usage

**Purpose:** Displays available and used disk space.

**Example:**

```
df -h
```

**Explanation:**  
Shows:

- Filesystem.
    
- Total disk size.
    
- Used space.
    
- Available space.
    
- Usage percentage.
    
- Mount point.
    

---

## 5.4 `du -sh` – Directory Size

**Purpose:** Displays the total size of a file or directory.

**Example:**

```
mkdir storage
dd if=/dev/zero of=storage/sample.bin bs=1K count=100 status=none
du -sh storage
```

**Explanation:**

- Creates a directory named `storage`.
    
- Creates a test file of approximately 100 KB.
    
- Displays the total size of the directory.
    

---

## 5.5 `ps` – Display Processes

**Purpose:** Displays processes associated with the current terminal session.

**Example:**

```
ps
```

**Explanation:**  
Shows information such as:

- Process ID (PID).
    
- Terminal.
    
- CPU time.
    
- Command name.
    

---

## 5.6 `ps aux` – Display All Processes

**Purpose:** Displays a detailed list of running processes.

**Example:**

```
ps aux
```

**Explanation:**  
Shows processes from all users, including:

- User.
    
- PID.
    
- CPU usage.
    
- Memory usage.
    
- Process status.
    
- Command.
    

---

# 6. Search Commands

## 6.1 `find` – Search for Files and Directories

**Purpose:** Searches for files and directories by name or other conditions.

**Example:**

```
mkdir search-lab
touch search-lab/report.txt
touch search-lab/notes.txt
find search-lab -name "*.txt"
```

**Explanation:**

- Creates two text files.
    
- Searches inside `search-lab`.
    
- Displays files ending in `.txt`.
    

**Expected Result:**

```
search-lab/report.txt
search-lab/notes.txt
```

---

## 6.2 `grep` – Search Text Inside Files

**Purpose:** Searches for specific text inside a file.

**Example:**

```
printf "Linux is powerful\nWindows is popular\nLinux is flexible\n" > operating-systems.txt
grep "Linux" operating-systems.txt
```

**Explanation:**

- Creates a text file with three lines.
    
- Searches for the word `Linux`.
    
- Displays only the lines containing that word.
    

**Expected Result:**

```
Linux is powerful
Linux is flexible
```

---

## 6.3 `locate` – Find Files by Name

**Purpose:** Searches for files using an indexed database of filesystem locations.

**Example:**

```
locate operating-systems.txt
```

**Explanation:**

- Searches the location database.
    
- May return results faster than `find`.
    
- Results depend on the database being updated.
    

**Note:** If unavailable, install the appropriate package for your distribution. On Debian and Ubuntu, this is commonly `plocate`.

---

# 7. User and Permission Commands

## 7.1 `sudo` – Execute as Administrator

**Purpose:** Runs a command with elevated privileges.

**Example:**

```
sudo apt update
```

**Explanation:**

- Runs the package-list update operation with administrator privileges.
    
- May ask for your password.
    
- Does not normally display password characters while typing.
    

**Important:** Only use `sudo` with commands you understand.

---

## 7.2 `su` – Switch User

**Purpose:** Switches to another user account.

**Example:**

```
su username
```

**Explanation:**  
Attempts to switch to the account named `username`.

To return to your previous shell:

```
exit
```

**Note:** Replace `username` with an existing account name. Authentication may be required.

---

## 7.3 `chmod` – Change File Permissions

**Purpose:** Changes read, write, and execute permissions.

**Example:**

```
touch permission-test.txt
chmod 644 permission-test.txt
ls -l permission-test.txt
```

**Explanation:**

`644` means:

- Owner: Read and write.
    
- Group: Read only.
    
- Others: Read only.
    

**Expected Permission:**

```
-rw-r--r--
```

---

## 7.4 `chown` – Change File Ownership

**Purpose:** Changes the owner or group of a file.

**Syntax:**

```
sudo chown username filename
```

**Example:**


sudo chown nobody permission-test.txt
ls -l permission-test.txt


**Explanation:**  
Changes the owner of the test file to `nobody`, if that account exists and you have permission.

---

## 7.5 `passwd` – Change Password

**Purpose:** Changes a user's password.

**Example:**

```
passwd
```

**Explanation:**

- Requests your current password when required.
    
- Requests a new password.
    
- Asks you to confirm the new password.
    

**Note:** Password characters are not displayed while typing.

---

# 8. Networking Commands

## 8.1 `ip addr` – Display IP Addresses

**Purpose:** Displays network interfaces and their IP addresses.

**Example:**

```
ip addr
```

**Explanation:**  
Shows:

- Network interfaces.
    
- IPv4 addresses.

- IPv6 addresses.
    
- Interface status.
    

---

## 8.2 `ping` – Test Network Connectivity

**Purpose:** Tests connectivity to another device or server.

**Example:**

```
ping -c 4 google.com
```

**Explanation:**

- Sends four network requests.
    
- Measures response time.
    
- Displays packet loss information.
    

**Expected Result:**  
You should see replies if the destination is reachable and ICMP traffic is allowed.

---

## 8.3 `ip route` – Display Routing Table

**Purpose:** Displays network routes used by the system.

**Example:**

```
ip route
```

**Explanation:**  
Shows:

- Default gateway.
    
- Network routes.
    
- Interfaces used for communication.
    

---

## 8.4 `ss -tuln` – Display Listening Ports

**Purpose:** Displays TCP and UDP listening sockets.

**Example:**

```
ss -tuln
```

**Explanation:**

- `-t`: TCP sockets.
    
- `-u`: UDP sockets.
    
- `-l`: Listening sockets.
    
- `-n`: Numeric addresses and ports.
    

Useful for basic network and security inspection.

---

## 8.5 `curl` – Transfer Data from a URL

**Purpose:** Sends requests to URLs and retrieves responses.

**Example:**

```
curl https://example.com
```

**Explanation:**

- Sends an HTTP request.
    
- Displays the server response in the terminal.
    
- Useful for testing websites and APIs.
    

---

## 8.6 `wget` – Download Files

**Purpose:** Downloads files from the internet.

**Example:**

```
wget https://example.com
```

**Explanation:**  
Downloads the requested resource to the current directory, usually using the filename derived from the URL.

---

# 9. Package Management Commands (Debian / Ubuntu)

## 9.1 `sudo apt update` – Update Package Lists

**Purpose:** Refreshes the package information from configured repositories.

**Example:**

```
sudo apt update
```

**Explanation:**  
Checks available package versions and updates the local package index.

It does not upgrade installed applications.

---

## 9.2 `sudo apt upgrade` – Upgrade Installed Packages

**Purpose:** Upgrades installed packages to available newer versions.

**Example:**

```
sudo apt upgrade
```

**Explanation:**

- Checks available updates.
    
- Shows packages that can be upgraded.
    
- Requests confirmation before proceeding when appropriate.
    

---

## 9.3 `sudo apt install` – Install Software

**Purpose:** Installs a package.

**Example:**

```
sudo apt install tree
```

**Explanation:**  
Installs the `tree` utility, which displays directories in a tree structure.

**Test:**

```
tree
```

---

## 9.4 `sudo apt remove` – Remove Software

**Purpose:** Removes an installed package.

**Example:**

```
sudo apt remove tree
```

**Explanation:**  
Removes the installed `tree` program.

Review the packages that APT proposes to remove before confirming.

---

## 9.5 `sudo apt search` – Search for Packages

**Purpose:** Searches available package repositories.

**Example:**

```
sudo apt search firefox
```

**Explanation:**  
Displays packages matching the search term `firefox`.

---

# 10. Help and Terminal Commands

## 10.1 `man` – Manual Pages

**Purpose:** Opens the official manual page for a command.

**Example:**

```
man ls
```

**Explanation:**  
Displays documentation about:

- Command purpose.
    
- Syntax.
    
- Available options.
    
- Usage information.
    

Press `q` to exit.

---

## 10.2 `--help` – Display Command Help

**Purpose:** Displays a short help message.

**Example:**

```
ls --help
```

**Explanation:**  
Shows available options and usage information for the `ls` command.

---

## 10.3 `history` – Command History

**Purpose:** Displays previously executed shell commands.

**Example:**

```
history
```

**Explanation:**  
Shows commands recorded in the current shell's history.

---

## 10.4 `exit` – Exit the Shell

**Purpose:** Closes the current shell session.

**Example:**

```
exit
```

**Explanation:**  
Terminates the current shell or exits the current user session.

---

