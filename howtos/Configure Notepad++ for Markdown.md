## Syntax highlighting

[Edditoria/markdown_npp](https://github.com/Edditoria/markdown_npp/) provides a good set of language definitions for Markdown.

## Preview

These instructions are adapted from [this article](https://www.dropbox.com/s/vkimp893j80pgxz/PryrtMarkdown.md?dl=0) (originally [posted in the Notepadd++ forums](https://notepad-plus-plus.org/community/topic/10957/looking-for-markdown-plugin#4)). Primarily, I've replaced the Python script with a [pandoc](http://pandoc.org/) command.

1.  Install the [PreviewHTML](http://fossil.2of4.net/npp_preview/home) plugin **from the web site** - Plugin Manager has an old version.
2.  Install `pandoc` for converting from Markdown to HTML. I recommend [using Chocolatey](https://chocolatey.org/packages/pandoc)
3.  Configure PreviewHTML
    1.  _Plugins_ -> _Preview HTML_ -> _Edit filter definitions_ (this opens `Filters.samples.ini`)
    2.  Add the following section, then _Save As_ `Filters.ini`:

```ini
[Markdown]
Extension=.md .markdown
Language=Markdown
Command=pandoc -f markdown -t html "%1"
```

## More

See [this post](https://www.dropbox.com/s/vkimp893j80pgxz/PryrtMarkdown.md?dl=0) ([alternate link](https://notepad-plus-plus.org/community/topic/10957/looking-for-markdown-plugin#4)) for more configuration options like context menus, hot keys, etc.
