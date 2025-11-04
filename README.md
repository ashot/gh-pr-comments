# gh-pr-comments

A command-line tool for managing GitHub PR comments.

## Features

- List all PR comments (general comments, inline review comments, and review-level comments)
- Show detailed view of specific comments
- Reply to comments
- Resolve/unresolve review comments
- Filter resolved comments

## Installation

```bash
curl -o ~/bin/gh-pr-comments https://raw.githubusercontent.com/ashot/gh-pr-comments/main/gh-pr-comments
chmod +x ~/bin/gh-pr-comments
```

Ensure `~/bin` is in your PATH.

## Requirements

- `gh` - GitHub CLI tool
- `git`
- `jq` - JSON processor

## Usage

```bash
# List comments in current PR
gh-pr-comments list

# List comments in specific PR
gh-pr-comments list 42

# List all comments including resolved
gh-pr-comments list --all

# Show details of comment #3
gh-pr-comments show 3

# Reply to comment #3
gh-pr-comments reply 3 "Your reply text here"

# Resolve comment #3
gh-pr-comments resolve 3

# Unresolve comment #3
gh-pr-comments unresolve 3
```

## Comment Types

The tool handles three types of comments:

1. **General comments** - PR-level comments not tied to code
2. **Inline review comments** - Comments on specific lines of code
3. **Review comments** - Comments submitted as part of a review but not tied to specific lines

## License

MIT
