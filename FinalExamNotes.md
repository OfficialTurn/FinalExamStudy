# Final Exam Study Notes - CIS 106

---

# 1. How to Clone a GitHub Repository

Git is used to download and manage projects from GitHub.  
The `git clone` command creates a copy of a repository on your local machine.

## Syntax

```bash
git clone repository-url
```

## Example

```bash
cd ~

git clone https://github.com/MajorTortaLover/cis106.git
```

### Explanation

- `cd ~` moves to your home directory.
- `git clone` downloads the repository.
- The repository will appear as a folder in your current directory.

## Screenshot Used

The screenshot below matches the `git clone` command example above.

![Git Clone Example](GitClone.png)

**Used on this line of code:**

```bash
git clone https://github.com/MajorTortaLover/cis106.git
```

---

# 2. How to Use Git Commands

Git commands are used to track file changes and upload work to GitHub.

## Common Workflow

```bash
git status
git add .
git commit -m "Updated notes"
git push
```

## Explanation

### `git status`

Checks which files were modified.

### `git add .`

Stages all modified files.

### `git commit -m`

Creates a save point with a message.

### `git push`

Uploads your changes to GitHub.

---

# 3. How to Write Markdown Files

Markdown is a lightweight formatting language used for notes and documentation.

## Examples

```markdown
# Heading 1
## Heading 2

**Bold Text**

*Italic Text*

`inline code`
```

## Adding Images

```markdown
![Image Name](image.png)
```

### Example

```markdown
![Git Clone Example](GitClone.png)
```

---

# 4. How to Convert Markdown to PDF

Markdown files can be converted into PDFs using VS Code or Pandoc.

## VS Code Method

1. Open `FinalExamNotes.md`
2. Right-click inside the file
3. Select:
   - **Markdown PDF: Export (pdf)**

## Pandoc Method

```bash
pandoc FinalExamNotes.md -o FinalExamNotes.pdf
```

## Install Pandoc

```bash
sudo apt install pandoc -y
```

---

# 5. How to Compress (Zip) a Folder

The `zip` command compresses folders into a `.zip` file.

## Syntax

```bash
zip -r zipname foldername
```

## Example

```bash
zip -r FinalExamNotes.zip FinalExamNotes/
```

## Explanation

- `-r` means recursive.
- Includes all files and folders inside.

---

# 6. Absolute Paths vs Relative Paths

## Absolute Path

Starts from `/` and works from anywhere.

### Example

```bash
ls /etc/passwd
```

## Relative Path

Depends on your current directory.

### Example

```bash
ls ../../etc/passwd
```

## Screenshot Used

This screenshot relates to Linux terminal navigation and paths.

![Linux Terminal Example](LinuxTerminal.png)

**Used with these commands:**

```bash
ls /etc/passwd
```

```bash
ls ../../etc/passwd
```

---

# 7. Using Manual Pages (`man`)

The `man` command opens the manual page for Linux commands.

## Syntax

```bash
man command
```

## Example

```bash
man ls
```

## Explanation

- Shows command information.
- Includes options and examples.
- Press `q` to quit.

---

# 8. Searching Inside Manual Pages

You can search inside a manual page.

## Example

```bash
man grep
```

Then type:

```bash
/color
```

## Explanation

- `/color` searches forward.
- `n` jumps to the next match.

---

# 9. Output Redirection

Linux can redirect output into files.

## Symbols

```bash
>    overwrite file
>>   append to file
|    send output to another command
```

---

# 10. Appending Output to Files

## Example

```bash
ls -la >> files.txt
```

## Explanation

- `>>` adds output to the end of the file.
- Does not erase existing content.

---

# 11. Pipes (`|`)

Pipes send the output of one command into another command.

## Example

```bash
ls -la | grep ".md"
```

## Explanation

- `ls -la` lists all files.
- `grep ".md"` filters only markdown files.

---

# 12. Creating Files with `echo`

## Example

```bash
echo "Hello World" > hello.txt
```

## Explanation

- Creates `hello.txt`
- Saves the text into the file.

---

# 13. Wildcards

Wildcards allow commands to affect multiple files.

## Example

```bash
cp *.txt backups/
```

## Explanation

- `*` matches all `.txt` files.

---

# 14. Brace Expansion

Brace expansion creates multiple files or folders quickly.

## Example

```bash
mkdir {project1,project2,project3}
```

## Explanation

Creates:

- `project1`
- `project2`
- `project3`

---

# 15. Hello World Shell Script

## Create Script

```bash
touch hello.sh
chmod +x hello.sh
```

## Script Content

```bash
#!/bin/bash

echo "Hello World!"
```

## Run Script

```bash
./hello.sh
```

---

# 16. Variables in Shell Scripts

Variables store information.

## Example

```bash
#!/bin/bash

name="Eric"

echo "Hello $name"
```

## Explanation

- `name="Eric"` creates variable.
- `$name` displays its value.

---

# 17. Command Definitions and Examples

---

# `ls`

## Definition

Lists files and directories.

## Syntax

```bash
ls [options]
```

## Examples

```bash
ls
```

```bash
ls -la
```

```bash
ls *.md
```

## Explanation

- `-l` shows detailed information.
- `-a` shows hidden files.
- `*.md` filters markdown files.

## Screenshot Used

![LS Command Example](LSCommandExample.png)

**Used on these lines of code:**

```bash
ls
```

```bash
ls -la
```

```bash
ls *.md
```

---

# `tree`

## Definition

Displays folders in a tree structure.

## Syntax

```bash
tree
```

## Examples

```bash
tree
```

```bash
tree -L 2
```

## Explanation

- `-L 2` limits depth to 2 levels.

## Screenshot Used

![Tree Command Example](TreeCommandExample.png)

**Used on these lines of code:**

```bash
tree
```

```bash
tree -L 2
```

---

# Suggested Folder Structure

This screenshot shows how your project folder should look inside VS Code.

![Suggested Folder Structure](SuggestedFolderStructure.png)

