# Adduce Config

## Example
[here](https://github.com/toastxc/Adduce/blob/rss/config/index/conf.toml)


## Feed vs Standard
Both Adduce feed and Adduce standard use conf.toml files but they are handled differently

### Standard
- conf is per page
- files are created manually
- supports multiple markdown files
- more configuration options

### Feed
- generated using a wizard
- contains 'universal' HTML and CSS, that are used in generating all documents
- less options for config
- is intended to be used by Adduce-Feed not the end user

## Main Conf fields 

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

### Author
Headd is an optional string for crediting the author, note: this field currently does not do anything
```toml
author = 'ToastXC'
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
text = "&lt;h1&gt;Hello i am HTML&lt;/h1&gt;"
```

#### Embedded Markdown
```toml
[[main.block]]
style = "md"
text = "# hello world!"
```

#### Special cases
```toml
[[main.block]]
style = "br"
```

#### Importing Files
```toml
[[main.block]]
style = "md"
text = "config/hello.md"
```
