pwd (Print Working Directory) — Shows the exact folder path you're currently in. Example: pwd

ls (List) — Lists files and folders in a directory. Use ls -la to see hidden files (starting with .) and extra details like permissions and sizes.

cd (Change Directory) — Moves you between folders. Use cd .. to go up one level or cd ~ to jump straight back to your home folder.

mkdir (Make Directory) — Creates a new folder. Add -p (mkdir -p app/src/utils) to create nested parent folders automatically.

touch — Creates a new, empty file or updates an existing file's timestamp. Example: touch notes.txt

cp (Copy) — Copies files or folders. Use cp -r folder_a folder_b (-r for recursive) when copying directories.

mv (Move) — Moves files or folders to a new location, and also acts as the standard way to rename them (mv old.txt new.txt).

rm (Remove) — Deletes files permanently (there's no recycle bin in the terminal). Be careful with rm -rf folder/, which force-deletes a folder and everything inside it.

Viewing & Searching Text and Files
cat (Concatenate) — Prints an entire file's contents straight to the terminal. Best for short files; for long ones, use less.

less — Opens a file in a scrollable reader so you can move up and down easily. Press q to quit.

head & tail — head shows the first 10 lines of a file; tail shows the last 10. Running tail -f /var/log/syslog streams new lines live—super handy for watching logs.

grep — Searches inside files or command output for matching text patterns. Example: grep -i "error" app.log (-i ignores case).

find — Searches for files and folders on disk by name, size, type, or modified time. Example: find . -name "*.py"

Permissions & System Health
sudo (Superuser Do) — Runs a command with administrator (root) privileges, usually asking for your password.

chmod (Change Mode) — Changes read, write, and execute permissions on a file or folder. Example: chmod +x script.sh makes a script executable.

chown (Change Owner) — Changes who owns a file or group. Example: chown user:group report.pdf

ps & top — ps aux takes a snapshot of running processes; top (or htop, if installed) gives a live, updating view of CPU and memory usage.

kill — Stops a running process using its Process ID (PID) from ps or top. Example: kill -9 4821 forces an immediate stop.

df & du — df -h shows free and used disk space across drives in human-readable units (GB/MB); du -sh folder/ shows the total size of a specific folder.

Networking & Help
ping & curl — ping example.com checks if a host is reachable and measures response time; curl transfers data over URLs—great for testing APIs or downloading files (curl -O [https://example.com/file.zip](https://example.com/file.zip)). (Tip: whenever you want details on any command, type man <command> to open its built-in manual.)
