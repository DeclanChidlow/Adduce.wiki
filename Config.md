## Feed vs Standard
Both Adduce feed and Adduce standard use TOML configuration files but they are handled differently.

### Standard
- Configuration is per page
- Files are created manually
- Supports multiple markdown files
- More configuration options

### Feed
- Can be generated using a wizard
- Contains 'universal' HTML and CSS, that are used in generating all documents

## Main Configuration fields 

### Style
Style is an optional vector of strings, these strings are the path for CSS files
```toml
style = ["config/global/style.css"]
```

### head
Head is an optional vector of strings, these strings are the path for HTML files that will be placed in head
```toml
head = ["config/global/head.html"]
```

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
