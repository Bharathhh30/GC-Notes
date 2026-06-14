# Git Part 1: Comprehensive Study Notes

---

## 1. Git Setup & Configuration

### Technical Explanation
Before Git tracks code, it requires metadata: an author name and an email address. If unconfigured, Git attempts to guess them using the OS hostname, resulting in unidentifiable history. Git manages configuration files across three scopes:
* **`--system`:** Applies to all OS users (`/etc/gitconfig`).
* **`--global`:** Applies to your user profile across all repositories (`~/.gitconfig`).
* **`--local`:** Applies strictly to the active repository (`.git/config`). Local settings override global/system defaults.

### Full-Time Conversion Interview Question
**Q:** We have an automated CI/CD deployment pipeline that signs production releases using a dedicated corporate GPG key, but individual developers still need to sign off on their own commits within the same workspace. How do Git's configuration scoping rules help resolve this configuration conflict cleanly?
* **A:** Leverage Git's hierarchical override cascade (**Local ➔ Global ➔ System**). In the shared automated runner/workspace, configure the corporate pipeline keys and release email at the `--local` repository level. Developers configure their personal cryptographic profiles at the `--global` user level. Git automatically evaluates and selects the localized configurations for production builds without overwriting the developers' global defaults.

---

## 2. Git Internals (Plumbing vs. Porcelain)

### Technical Explanation

Git is a content-addressable filesystem built on top of an object database. Its architecture is separated into two layers:
* **Porcelain Commands:** User-facing, high-level commands optimized for human workflows (`git status`, `git checkout`, `git commit`).
* **Plumbing Commands:** Low-level commands interacting directly with the object database (`git hash-object`, `git cat-file`).
When a porcelain command is executed, it runs plumbing commands under the hood to calculate hashes, compress files into binary raw data chunks, and distribute them across directories to prevent operating system **inode busting** performance limits.

### Full-Time Conversion Interview Question
**Q:** During a heavily corrupted repository state where a porcelain `git log` fails to run or output history cleanly, how would you approach utilizing plumbing commands and checking raw disk states to inspect the integrity of the latest commit graph object?
* **A:** Bypass the broken porcelain layer and head straight to the file system. Navigate to the `.git/refs/heads/` directory and open the file corresponding to the active branch (e.g., `main`) to find the raw 40-character SHA-1 hash of the latest commit object. Then, use the plumbing command `git cat-file -t <hash>` to verify if Git recognizes it as a valid commit object, followed by `git cat-file -p <hash>` to print its raw internal metadata (tree hash, parents, and author data) to pinpoint where the structural corruption began.

---

## 3. Repositories (git init & .git states)

### Technical Explanation
Running `git init` does not boot up a background server; it creates a hidden directory named `.git` at the root of the folder. This directory contains the entire state, configuration, and isolated database history of your project. Core items generated include:
* **`objects/`:** The local database storing compressed blobs, directory trees, and commit records.
* **`refs/`:** Text files pointing to active branch tips, tags, and remote structures.
* **`HEAD`:** A text file tracking which branch pointer is currently checked out to your working directory.

### Full-Time Conversion Interview Questions
**Q1:** If a junior dev accidentally copies a `.git` folder from an old project into a completely brand-new, unrelated project directory, what will happen when they run `git status`?
* **A:** Git matches the brand-new files against the old project's historical database. `git status` will report all files from the old project as "deleted" (since they are physically missing from this new folder), and all the new project's actual files will show up as "untracked." The old branches, tags, and remotes will also be active in this directory.

**Q2:** If you want to completely erase the entire Version Control history of a local project and start tracking its files fresh from scratch, what terminal command would you use?
* **A:** Run `rm -rf .git` from the root of the project directory to delete the hidden database.

---

## 4. File States (Untracked, Staged, Committed)

### Technical Explanation

Files inside a Git repository traverse a strict state machine lifecycle:
* **Untracked:** Files existing in your folder that Git's database is entirely ignoring. They cannot be recovered by Git if deleted from disk.
* **Staged (The Index):** A binary cache sandbox. Running `git add` captures a snapshot of a file's current state and places it into this preparation queue for the next commit.
* **Committed:** Running `git commit` takes whatever is staged in the Index and bakes it into the permanent `.git/objects` database as an immutable historical record.

### Full-Time Conversion Interview Questions
**Q1:** You have a file named `auth.py` that is already committed. You make a change to it and run `git add auth.py`. Then, you immediately open the file again and add *one more line of code*. If you run `git status` right now, what state(s) will `auth.py` show up in?
* **A:** It will appear in **two states simultaneously**. It will show up under "Changes to be committed" (Staged) because the first batch of modifications was cached in the index, and it will also show up under "Changes not staged for commit" (Modified) because the final added line exists only in the working directory and hasn't been added yet. Git stages *changes*, not files.

**Q2:** A junior engineer accidentally added a giant binary log file named `debug.log` to the staging area using `git add .`, but they haven't committed it yet. They want to safely unstage it without deleting the file from their computer. What command should they run?
* **A:** `git rm --cached debug.log`

---

## 5. Commits

### Technical Explanation

A commit is not a list of file differences (deltas); **it is a snapshot of your entire project structure at a specific point in time**. When you execute `git commit`, Git seals the staging index into a permanent object identified by a **40-character SHA-1 hash**. This hash is a mathematical function of:
* The directory folder structure (the root `tree` object hash).
* Metadata consisting of the Author's name, email, and exact timestamp.
* The explicit commit text message.
* A pointer to its **parent commit hash(es)**.

### Full-Time Conversion Interview Questions
**Q1:** If two different developers on your team happen to commit the exact same code modifications to identical files, with the exact same commit message and at the exact same timestamp, will their commits have the same SHA-1 hash? Why or why not?
* **A:** No, their hashes will be completely distinct. Even if the files, messages, parent pointers, and timestamps match perfectly, the `author.name` and `author.email` configuration strings will act as distinct cryptographic inputs to the SHA-1 function, ensuring unique hashes.

**Q2:** When preparing a feature branch for a production code review, what are the primary pieces of information that make up a high-quality, professional commit message?
* **A:** A structured layout adhering to **Conventional Commits**: A concise **Header** summarizing the "what" with a semantic prefix (e.g., `feat:`, `fix:`); a **Body** explaining the "why" and business intent behind the modification; and a **Footer** referencing issue tracking numbers (e.g., `Resolves #420`).

---

## 6. Trees and Blobs

### Technical Explanation

Git's database models your directory using two primary structural objects:
* **Blobs (Binary Large Objects):** These store the compressed **raw text data contents** of a file. A blob contains zero metadata—no filenames, timestamps, or paths are stored inside it.
* **Trees:** These mirror your project's **directories**. A tree object stores a map of SHA-1 hashes to human-readable filenames. A tree can point to blobs (files) or other nested trees (subfolders).
This separation allows **de-duplication**. If a 50MB file is duplicated across three directories without modifications, Git writes a single blob once and updates three separate tree records to point to that same blob hash.

### Full-Time Conversion Interview Questions
**Q1:** If you create a brand-new, completely empty folder named `images` inside your project directory and run `git add .`, Git will completely ignore it. Based on how trees and blobs work, why can't Git track an empty directory?
* **A:** Git is a content-addressable system tracking files. To record a folder, it must generate a `tree` object whose sole job is to map names to underlying `blob` hashes or sub-trees. Since the folder is empty, there are no blobs to create or reference, leaving the `tree` object with a zero data payload to hash. Hence, Git ignores empty folders.

**Q2:** If you take an existing, committed file named `old_utils.py`, change its name to `new_utils.py` without altering a single character of the actual code inside, what happens inside the Git database in terms of Blobs and Trees?
* **A:** The underlying `blob` object and its hash remain completely identical; no new file contents are written. The only update happens at the `tree` object layer, which updates the filename text reference from `old_utils.py` to `new_utils.py` while pointing to that same existing blob hash.

---

## 7. Git Configuration Management

### Technical Explanation
Git resolves environment variables using a **Last-Write-Wins cascading hierarchy**:
1. **System Scope (`/etc/gitconfig`):** Base values for all users on the OS.
2. **Global Scope (`~/.gitconfig`):** Values specific to your user profile across all repos.
3. **Local Scope (`.git/config`):** Values unique to the active directory.
Specific local parameters overlay broader global definitions without deleting them. Duplicate keys under sections are parsed as an array or multi-valued configuration map unless explicitly handled.

### Full-Time Conversion Interview Questions
**Q1:** A developer accidentally runs `git config --global --add user.email "wrong@email.com"` without realizing they already had their correct email set up. Now they have two `user.email` entries in their global config. What command should they use to safely wipe out *all* entries for that key so they can start fresh?
* **A:** Use the `--unset-all` flag: `git config --global --unset-all user.email`. Standard `--unset` fails because Git cannot determine which duplicate entry to clear out.

**Q2:** If you run `git config --global user.name "Alice"` and then inside a specific project folder you run `git config --local user.name "Bob"`, what will be the exact string output when you run `git config user.name` from inside that project folder? What will it output if you step out to your desktop folder?
* **A:** Inside the repository, it will output `Bob`. Outside the repository on your desktop, it will output `Alice`. This occurs because Git searches for parameters from the most granular scope outward (**Local ➔ Global ➔ System**).

---

## 8. Branching Basics

### Technical Explanation
A branch in Git is not a heavy, duplicated folder of source files; **it is nothing more than a lightweight, mutable text file containing a 40-character SHA-1 hash pointing to a commit**. 
* **The Tip:** The latest commit object recorded on a given branch.
* **The Merge Base:** The best common ancestor commit where two timelines diverged.
* **HEAD:** A local reference tracking which branch pointer your file space currently sits on.
Modern Git introduces **`git switch`** as a dedicated tool to navigate between branch tips, replacing legacy `git checkout`, which suffered from muddy responsibilities (such as restoring modified files).

### Full-Time Conversion Interview Questions
**Q1:** When you look at your branch pointers inside the low-level file architecture of the database (`.git/refs/heads/`), what does a branch file actually look like inside, and what happens to that file when you add a new commit to that branch?
* **A:** The branch file is a raw, flat text file named after the branch. Inside sits a single 40-character SHA-1 hash string pointing to the branch's latest commit. When a new commit is made, Git writes the new commit object to the database and overwrites the text string inside that branch file with the new commit's hash.

**Q2:** If a developer runs `git switch feature/login`, writes some code, and then realizes their coworker deleted that branch from the remote server hours ago, did the developer just lose their uncommitted local work? Why or why not?
* **A:** No, the work is safe. Git strictly separates local repository structures from remote tracking pointers. A deletion on the remote server has no architectural capability to delete or alter files sitting in a developer's local **Working Directory** or **Staging Area**.

---

## 9. Inspecting History (Log Flags)

### Technical Explanation
The porcelain command `git log` parses the immutable commit history graph. To build high-level repository observability, engineers use specific flags:
* **`--oneline`:** Compresses output by truncating the 40-character hash to a unique 7-character shorthand and formatting the text to one line.
* **`--graph`:** Draws an interactive ASCII line art tree illustrating parallel feature tracks.
* **`--decorate`:** Displays visual markers showing where branches, tags, and `HEAD` sit.
* **`--parents`:** Appends parent commit hashes to diagnose multi-parent merge entries.

### Full-Time Conversion Interview Questions
**Q1:** When you use the `--oneline` flag, Git cuts your 40-character SHA-1 hash down to just 7 characters. How can Git guarantee that using a tiny 7-character shorthand won't accidentally cause a naming conflict (collision) inside a massive project with thousands of commits?
* **A:** Seven characters is simply the default minimum shorthand. Git actively checks its object database for uniqueness when running the command. If a repository grows large enough that two objects share the exact same first 7 characters, Git dynamically scales up the shorthand length for that specific hash (to 8, 9, or more characters) to prevent ambiguity.

**Q2:** If you execute `git log` and see the marker `(HEAD -> feature/login, origin/feature/login)` next to the top commit, what does this tell you about the exact status of your local feature branch compared to what is pushed up to the central remote server?
* **A:** This indicates complete synchronization. `HEAD -> feature/login` shows that your active working directory is checked out to the local `feature/login` branch, and because the remote pointer `origin/feature/login` is tied to the exact same commit hash, it proves your local workspace is completely up-to-date with the remote server.

---

## 10. Basic Merging

### Technical Explanation
Merging integrates historical streams from two branches by locating their common **Merge Base** ancestor.
* **Fast-Forward Merge:** If the target branch (`main`) has received zero new commits since the feature branch was split, Git skips combining code entirely. It simply slides the `main` pointer straight forward to match the feature branch tip.

* **Three-Way Merge:** If the target branch has diverged with new commits, Git evaluates three snapshots: the target branch tip, the feature branch tip, and the common ancestor merge base. It blends the structural states into a brand-new **Merge Commit** featuring **two parent pointers**.


### Full-Time Conversion Interview Questions
**Q1:** Many engineering teams explicitly configure their repositories to prevent fast-forward merges, forcing a true merge commit every single time using `git merge --no-ff`. Why would a team want to deliberately avoid a clean fast-forward merge?
* **A:** To safeguard historical context. Forcing a true 3-way merge commit using `--no-ff` preserves the clear visual group structure of a feature branch in the history log graph. If a feature causes an incident later, having it grouped under a single merge commit makes it significantly easier for the team to identify, isolate, or cleanly revert the entire feature at once.

**Q2:** After successfully merging your feature branch `feature/payment-fix` into the `main` branch locally, what happens to that local feature branch pointer? Does Git delete it automatically? If not, what command do you use?
* **A:** Git leaves the branch pointer intact to prevent accidental data loss. To clean it up manually, run `git branch -d feature/payment-fix`. If the branch was not fully merged and you need to force its deletion, use the capital flag: `git branch -D feature/payment-fix`.

---

## 11. Introduction to Rebasing

### Technical Explanation


While merging creates a new stabilizing intersection commit, **rebasing rewrites history by moving the entire starting point (the merge base) of a branch to a new target commit**.
When running `git rebase main`, Git copies your feature commits to a temporary cache, resets your branch tip forward to match `main`'s latest commit, and replays your cached commits one-by-one onto that new foundation.
* **CRITICAL ARCHITECTURAL REALITY:** Because the replayed commits are given a completely new parent commit, their cryptographic SHA-1 hashes change entirely—even if the underlying code modifications are identical.

### Full-Time Conversion Interview Questions
**Q1:** There is a strict golden rule in the industry: *"Never rebase a public branch like main."* Based on what happens to SHA-1 hashes during a rebase, why would rebasing a shared public branch completely wreck a repository for the rest of your engineering team?
* **A:** Rebasing rewrites history and replaces existing commit hashes with brand-new ones. If you rebase a shared branch like `main` and force-push it to GitHub, you invalidate the baseline history your teammates are working on. When they try to run a `git pull`, Git will see the old hashes and the new hashes as two completely separate, conflicting branches of work. It will attempt to merge them, leading to massive duplicate commits in the log, widespread file corruption, and hours of manual repository recovery.

**Q2:** If you have a feature branch with 5 separate small commits on it, and you run a rebase against a heavily updated `main` branch that causes file line conflicts, how many times might you potentially have to pause and resolve that same conflict file during the rebase process?
* **A:** Up to **5 times**. Because a rebase works by lifting and replaying your changes sequentially, **one commit at a time**, Git stops to evaluate conflicts at each distinct snapshot step.

---

## 12. Undoing Changes (Soft vs. Hard Reset)

### Technical Explanation
The command `git reset` shifts your current branch pointer backward to a specified historical snapshot, but the flag determines the fate of the code changes left behind:
* **`git reset --soft <commit-hash>`:** Moves the branch pointer back but leaves all your code modifications perfectly intact and staged directly inside the **Staging Area / Index**. It undoes the act of committing, letting you modify or re-bundle files easily.
* **`git reset --hard <commit-hash>`:** A destructive action. It forces the branch pointer back and completely clears out everything inside your **Staging Index** and your **Working Directory** to match the target snapshot exactly. Uncommitted work in tracked files is destroyed.

### Full-Time Conversion Interview Question
**Q:** If you have a brand-new file named `scratchpad.log` that is completely **untracked** (you haven't run `git add` on it), and you accidentally execute a destructive `git reset --hard HEAD~1`, will Git delete your `scratchpad.log` file? Why or why not?
* **A:** No, Git **will not delete** the untracked file. Git commands only interact with data structures tracked within its database ecosystem. Because the file is completely untracked, Git has no historical record or map for it. A `git reset --hard` overwrites tracked paths to match a past commit snapshot, but leaves unknown, untracked disk entries completely untouched as a built-in safety boundary.