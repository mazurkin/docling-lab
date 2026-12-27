# Spleeter

Bootstrap for https://github.com/docling-project/docling

Converts PDF, DOCX, XLSX, HTML, images, and more into multiple formats

# notes

The models are downloaded to `~/.cache/huggingface`

## installation

```shell
make env-create
make env-poetry-install
```

## run

```shell
# convert PDF to MD
$ bin/docling --output output --to md https://arxiv.org/pdf/2206.01062

# help
$ bin/docling --help
```
