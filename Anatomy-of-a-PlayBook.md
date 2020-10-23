A **PlayBook** is a folder that contains a collection of **Acts** that contain **Methods** for configuring a device in a specific way. A valid **PlayBook** is organized like so:

```
[PLAYBOOK_FOLDER_NAME]
 |-> LICENSE
 |-> README.md
 |-> metadata.json5
 |-> Acts/
 |   |-> main.act
 |   |-> other_assorted_act_files.act
 |-> Attributes/
 |   |-> default/
 |       |-> attributes.json5
 |-> Files/
 |-> Templates/
 |-> Tests/
     |-> Default/
         |-> 00-default.rb
```

What each thing in a typical **PlayBook** is is documented in the next section.

## LICENSE

Like any other type of software, **PlayBooks** should ship with a license file that explains the terms and conditions for using or modifying it. Most publicly available **PlayBooks** should be licensed under permissive open-source licenses to allow their wide use by other adopters of the StageManager configuration management system. Generally, either the Artistic, BSD (two clause), or Apache Public License version 2 should be used. This file should contain the complete text of the license, and should be the official text from the original drafters of the license.

## README.md

This file, along with an optional `Docs` directory that houses other markdown files should detail your **PlayBook's** use and any attributes that can be modified to configure the behaviour of the **Performance**. These should be written in GitHub-styled Markdown.

## metadata.json5

The `metadata.json` file contains various bits of metadata about the **PlayBook**, such as it's name, version, license, description, dependencies, supported platforms, and supported architectures. This file should be written using [JSON5](https://json5.org/) syntax. This variant of JSON allows for comment characters and other, more human friendly markup. For example, the following `metadata.json` details the hostsfile Act:

```json5
{
  "name": "hostsfile",
  "version": 0.0.1,
  "description": "An Act to manage the /etc/hosts file on a Linux host",
  "Author": "YggdrasilSoft, LLC",
  "OriginWebSite": "https://github.com/StageManagerCommunity/hostsfile/",
  "IssuesURL": "https://github.com/StageManagerCommunity/hostsfile/Issues",
  // The dependencies section can contain a list of required or conflicting Acts.
  // For example:
  // "Dependencies": {
  //   "requires": {
  //     "basePkgs": {
  //       "version": "1.0",
  //       "relationship": "equalOrGreater"
  //     }
  //   },
  //   "conflicts": {
  //     "basePkgs": {
  //       "version": "2.0",
  //       "relationship": "equalOrGreater"
  //     }
  //   }
  // }
  "Dependences: null,
  "SupportedPlatforms": [
    "Linux"
  ],
  "SupportedArchitectures": [
    "ALL"
  ]
}
```

The keys of the `metadata.json5` are discussed [here](http://github.com/greeneg/stagemanager/wiki/Metadata-Definition).