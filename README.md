# My Workspace Docker Image

A minimal Ubuntu-based Docker image for command-line work.

## Usage

Build the image:
```bash
docker build -t my-workspace .
```

Run interactively:
```bash
docker run -it --rm my-workspace
```

Run with a mounted volume:
```bash
docker run -it --rm -v $(pwd):/workspace my-workspace
```
```

## 4. Optional: Add .dockerignore
```
.git
.gitignore
README.md
*.md
