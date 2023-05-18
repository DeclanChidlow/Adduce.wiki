# Adduce standard

## Config file
Each project needs its own directory with a conf.toml file, examples of  this conf can be found
[here](https://github.com/toastxc/Adduce/blob/rss/config/index/conf.toml)
The available options for conf.toml can be found 
[here](https://github.com/toastxc/Adduce/wiki/Adduce-Config)

```bash
mkdir index
cd index
touch conf.toml
```

## Generating HTML using the Adduce CLI
C = config directory
N = file name
O = output directory
```bash
adduce -c config/index -n index.html -o output
```


## Multipage usage
Adduce is intended to be used in a bash script, here is an example of multipage generation
```bash
#!/bin/bash
adduce -c config/404 -n 404.html -o output
adduce -c config/index -n index.html -o output
adduce -c config/minecraft -n minecraft.html -o output
adduce -c config/projects -n projects.html -o output
adduce -c config/report -n report.html -o output
```