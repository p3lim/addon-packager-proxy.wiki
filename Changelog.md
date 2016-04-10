So you want to let the app update your changelog on WowInterface, you're brave!

Let's start off with the requirements:

- Changelog file must be written in [Markdown](http://daringfireball.net/projects/markdown).
- It must be present in the repository on CurseForge.
- Changelogs must be enabled (per addon) in the [addon list](https://github.com/p3lim/addon-packager-proxy/wiki/AddonList#gists).

The app will take the changelog file, convert its contents to BBCode, then upload that to WowInterface along with the zip file.

__Fair warning__: The converter is in alpha quality and is prone to mistakes.

Hopefully that won't be an issue in the future, as the administrators at WowInterface have been bombarded with requests to add support for Markdown lately.

-

The CurseForge packager normally takes the commit log since the last tag and makes a changelog of it's own, then provides that in the zip file.

To get rid of that behavior and make packager and everything else Curse use your shiny changelog in markdown, please follow these steps:

1. Create a `.pkgmeta` file in the root directory of your addon.
2. Add the following bit of text to it (spaces are important):
```YAML
manual-changelog:
   filename: CHANGELOG.md
   markup-type: markdown
```

Change `CHANGELOG.md` to whatever the name is for your file is.

And voilá, you've got the same changelog across Curse as well!  
Please see the [CurseForge knowledge base](http://www.curseforge.com/wiki/projects/pkgmeta-file/) for more information about the .pkgmeta file.
