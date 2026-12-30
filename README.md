# rust-markdown-toc

Print a Markdown table of contents from ATX headings (`#` through `######`). Heading links use lowercase Unicode-aware slugs; repeated headings receive numeric suffixes.

```sh
cargo run -- README.md
cargo test
```

This tool writes the generated TOC to standard output and leaves the source file unchanged.

## License

MIT.
