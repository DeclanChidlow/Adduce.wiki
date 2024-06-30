## Feed vs Standard
Both Adduce feed and Adduce standard use TOML configuration files but they are handled differently.

### Standard
- Configuration is per page.
- Files are created manually.
- Supports multiple markdown files.
- More configuration options.

### Feed
- Contains 'universal' HTML and CSS, that are used in generating all documents.
- Can be managed through a CLI.

## Block Conf fields

### Schema
main.block is the main vector for content of different kinds
It can be used in different ways.
```toml

[[main.block]]
# properties

[[main.block]]
# properties
```

#### Text Block
```toml
[[main.block]]
style = "h1"
text = "hello world!"
```

#### Embedded HTML
```toml
[[main.block]]
style = "html"
text = "<div>Hello, I am HTML</div>"
```

#### Embedded Markdown
```toml
[[main.block]]
style = "md"
text = "# hello world!"
```

#### Special Cases
```toml
[[main.block]]
style = "br"
```

#### Importing Files
```toml
[[main.block]]
text = "config/hello.md"
style = "md"
```
