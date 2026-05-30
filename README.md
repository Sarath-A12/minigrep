This is a program which provides grep like search feature
by searching through a file with given text

Usage

```bash
cargo run -- <key-to-be-searched> <path/to/file>
```

It also supports case insensitive search by setting appropriate environment values

```bash
IGNORE_CASE=1 cargo run -- <case-insensitive-word> <path/to/file>
```
