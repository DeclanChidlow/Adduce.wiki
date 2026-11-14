Adduce uses TOML files for configuration. The configurations here apply to both the individual, and feed functionality.

## Document Output
Adduce outputs a complete HTML document, including the document `head` and `body`. A UTF-8 charset is added automatically when one is not specified, and `lang` sets the document language.

```toml
lang = "en"
```

Head content can be added with `head`, which accepts a list of HTML files:

```toml
head = ["head.html"]
```

Alternatively, use blocks under `[head]`:

```toml
[head]

[[head.block]]
format = "html"
content_file = "head.html"
```

CSS files listed in `style` are inlined in a `<style>` element in the head:

```toml
style = ["style.css"]
```

## Blocks
To place content in Adduce, you need to use blocks. Blocks should be placed under `[main]`, and formatted as such:

```toml
[[main.block]]
key = "value"
```

The order of the blocks in your file matters, as that is the order the content will be generated in the output file. All blocks will also be placed on a newline.

`main.block` is optional, and `format` defaults to `html` when omitted.

### Inline Blocks

#### Text
Inline text will contain the content but be wrapped in the contents of the format. For example, the bellow would output `<p>Hello World</p>`.

```toml
[[main.block]]
format = "p"
content = "Hello World"
```

You can also include an id on the tag by specifying one. The bellow would output `<p id="example">Hello World</p>`.

```toml
[[main.block]]
format = "p"
id = "example"
content = "Hello World"
```

#### HTML
Inline HTML content will be untouched and outputted as is.

```toml
[[main.block]]
format = "html"
content = "<p>Hello World</p>"
```

#### Markdown
Inline markdown content will be parsed and outputted as HTML.

```toml
[[main.block]]
format = "md"
content = "# Hello World"
```

#### Special Cases
These are special items included for convenience.

##### Line Break
This will add a `<br/>` to your output HTML.

```toml
[[main.block]]
format = "br"
```

##### Horizontal Rule
This will add a `<hr/>` to your output HTML.

```toml
[[main.block]]
format = "hr"
```

Other void elements, such as `img` and `meta`, can also be used as `format` values.

### Imported Blocks
These will import a file into your output HTML.

#### Imported HTML
Imported HTML files will be untouched and outputted as is.

```toml
[[main.block]]
format = "html"
content_file = "example.html"
```

#### Imported Markdown
Imported markdown files will be parsed and outputted as HTML.

```toml
[[main.block]]
format = "md"
content_file = "example.md"
```
