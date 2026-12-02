1. WSL2 Architecture

WSL2 runs a real Linux kernel inside a lightweight virtual machine managed by Windows.

Each distribution has its own filesystem, users and installed packages.

Multiple WSL2 distributions share the Linux kernel.

Windows drives are accessible through /mnt/.

2. Basic Linux Commands

Command

Purpose

pwd

Display current working directory

ls -la

List files, including hidden files

cd

Change directory

mkdir

Create a directory

touch

Create an empty file or update timestamps

cat

Display file contents

cp

Copy files

whoami

Display current user

uname -r

Display kernel version

free -h

Display memory usage

df -h

Display filesystem usage

3. Users and Permissions

Linux permissions are divided into owner, group and others.

Read (r) = 4

Write (w) = 2

Execute (x) = 1

Examples:

chmod 600 file — Owner can read and write.

chmod 755 file — Owner has full permissions; others can read and execute.

chmod u+x file — Add executable permission for the owner.

chown user:group file — Change ownership.

sudo — Execute a command with elevated privileges, normally as root.

4. PATH Environment Variable

PATH contains directories that the shell searches to locate executable commands.

echo $PATH
export PATH="$HOME/.local/bin:$PATH"

The export command above temporarily adds a custom directory to the current shell's PATH.

5. Git and SSH

Git manages local version control.

GitHub hosts remote repositories.

SSH provides secure communication and authentication.

Windows and Ubuntu maintain separate Git and SSH configurations.

Repository-level Git configuration overrides global settings.

6. Practical Implementations

Created an executable Bash script: hello.sh.

Experimented with file permissions and ownership.

Created a custom system information command: sysinfo.

Configured personal GitHub authentication using SSH.
