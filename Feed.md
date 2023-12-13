Adduce feed is a managed version of Adduce, with the purpose of creating blogs or other simple documents. Most of the same functionality of Adduce is in Adduce feed but not all.

## Generate Feed Configuration
While it is possible to create your own config by hand, it is much easier to use Adduce's inbuilt wizard. Unlike Standard, Feed uses one config file for all documents. To create a config with the wizard, you can use the bellow commands. 

```bash
adduce feed conf generate
```

## Create and Manage Documents
Adduce feed only supports one editable markdown file per document. A new document can be set using the bellow command. Replace document with your chosen document name.

```bash
adduce feed new document
```

## Publish Document
Currently the only supported exporting option is HTML. Once again, replace document with your chosen document name.

```bash
adduce feed publish document
```

### RSS functionality
Adduce Feed also outputs an feed.rss file based on your content. With it comes some extra options for conf.toml that aren't yet handled by the wizard.

This is what you will need to include in your configuration file.
``` toml
title = "RSS Feed Name"
link = "https://example.com"
description = "Brief description of the feed."
```


## Advanced Usage
For more complex workloads or advanced usage you can manually include some of [Adduce's standard configuration options](https://github.com/DeclanChidlow/Adduce/wiki/Config) in the conf.toml.