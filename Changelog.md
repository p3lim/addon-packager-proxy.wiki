This part is completely optional, if you don't proceed here the tool won't mess with your changelogs on WowInterface.

However, if you want the tool to mess with your changelog, continue reading.

### Fair warning

The functionality for uploading changelogs will never be perfect, simply because the app has to convert Markdown into BBCode.
This will hopefully change in the future, as the administrators at WowInterface have been bombarded with requests to add support for Markdown lately.

### As simple as it gets

So, to make the tool use your changelog, make sure you meet the following criteria:
- File named `CHANGELOG.md` in the root of your addon's directory (next to the .toc file)
- Contents of this file is written in Markdown. I strongly suggest taking a look at [keepachangelog.com](http://keepachangelog.com/) as well.

And that's it!

### But, what about Curse/CurseForge?

If you want the same changelog file to be applied to Curse/CurseForge and you'd like to get rid of the Changelog file the packager generates, follow these steps:

1. Create a `.pkgmeta` file in the root directory of your addon.
2. Add the following bit of text to it:
```YAML
manual-changelog:
   filename: CHANGELOG.md
   markup-type: markdown
```

And voilá, you've got the same changelog on Curse/CurseForge as well!

