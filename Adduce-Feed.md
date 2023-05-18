# Adduce Feed
Adduce feed is a managed version of Adduce, with the purpose of creating blogs or other simple documents. Most of the same functionality of Adduce is in Adduce feed but not all

## Generate feed conf
cont.toml in this context is the config for all documents, it can contain stylesheets, preloaded html/md and an authors name
This can be created manually, or with a wizard using conf generate
```bash
adduce feed
adduce feed conf generate
```

## Make and manage documents
Each document has a unique name, and can all be managed in feed edit / new
Adduce feed only supports one editable markdown file per document.
```bash
adduce feed new document
adduce feed edit document
```

## Publish document
Currently the only supported schema is HTML
```bash
adduce feed publish document
firefox --new-tab ./feed/export/document.html
```

## Workflow Example
This is a simple example of how adduce feed could be used
```bash
nohup watch "adduce feed publish document html" &
firefox --new-tab ./feed/export/document.html
adduce feed edit document
```

## Advanced Usage
For more complex workloads or more control over Adduce we recommend reading [Conf Documentation](https://github.com/toastxc/Adduce/wiki/Adduce-Config) or trying out [Adduce standard](https://github.com/toastxc/Adduce/wiki/Adduce-Standard)
