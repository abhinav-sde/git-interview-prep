# Git Internals: Interview Questions and Answers

## 1. How does Git store data internally?
Git is essentially a **content-addressable filesystem**. It stores data as objects in the `.git/objects` directory, where the filename is the SHA-1 hash of the file's content.

## 2. What are the four types of Git Objects?
1. **Blob**: Stores the actual file content (but not the filename).
2. **Tree**: Acts like a directory. It stores references to Blobs and other Trees, along with their filenames and permissions.
3. **Commit**: Stores a reference to a Tree (the project root at that time), the parent commit(s), author/committer info, and the message.
4. **Tag**: An object that points to a commit, containing tagger info and a message.

## 3. What is the `.git` directory?
It's the heart of the repository. It contains:
- `objects/`: All content blobs, trees, and commits.
- `refs/`: Pointers to commit hashes (branches and tags).
- `HEAD`: Points to the current branch.
- `config`: Repository-specific settings.
- `index`: The staging area.

## 4. What is the Git Object Model?
It's a Directed Acyclic Graph (DAG) of objects. Commits point to Trees, and Trees point to Blobs. Commits also point to their parent commits, forming a history chain.

## 5. What is the Staging Index internally?
The `index` is a binary file (`.git/index`) that lists every file in the current checkout and the SHA-1 of its version in the staging area. It is NOT a full copy of the files, but a list of references.

## 6. Difference between SHA-1 and SHA-256 in Git
- **SHA-1**: Historically used by Git to identify objects. While considered cryptographically insecure today, it is still the default for most Git repos because collision risks are extremely low for source code.
- **SHA-256**: Newer versions of Git support SHA-256 for improved security. Migration is slow because it changes all commit hashes.

## 7. How does Git ensure data integrity?
Through the use of **Hashes**. Since every object's name is a hash of its content, it is impossible to change a file or a commit without changing its hash. If a single bit in a file changes, the hash changes, and the whole history chain breaks.

***

## 💡 Pro Tip: Packfiles
To save space, Git occasionally "packs" multiple individual object files into a single **Packfile** (`.git/objects/pack`). It uses "delta compression" within the packfile to store only the differences between similar files, which is why `.git` folders are often much smaller than the working directory.
