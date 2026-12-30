Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-toc
```

Then write this where the table should be:

```go-html-template
{{< toc >}}
```

Which headings it lists is up to [Hugo's settings](https://gohugo.io/configuration/markup/#table-of-contents), the second and third level if not set:

```yaml
markup:
  tableOfContents:
    startLevel: 2
    endLevel: 3
```
