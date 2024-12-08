## How to generate book.html

```shell
mkdir docs
cp -r src/site/resources/images docs/images
asciidoctor src/main/asciidoc/book.adoc -o docs/index.html \
  -a imagesdir=images \
  -a source-highlighter=coderay -a stylesheet=hbase.css -a docVersion={...}
```