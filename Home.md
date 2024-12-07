## How to generate book.html

```shell
mkdir docs
asciidoctor src/main/asciidoc/book.adoc -o docs/index.html
ln -s src/site/resources/images/* docs/
```