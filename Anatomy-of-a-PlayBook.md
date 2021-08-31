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
  "Dependences": null,
  "SupportedPlatforms": [
    "Linux"
  ],
  "SupportedArchitectures": [
    "ALL"
  ]
}
```

The keys of the `metadata.json5` are discussed [here](Metadata-Definition).

## Acts

This sub-folder contains all of the **Acts** that drive the changes to a system. All **Acts** use a lite DSL that is layered on top of normal Perl code. This means that any valid Perl code can be used in **Acts**, however, various **Methods** that make up the DSL simply the process of configuring a host and are designed for idempotence to ensure that the **Performance** only changes what needs changed, and nothing more to match the desired state of a system.

### main.act - The default Act of a PlayBook

All **PlayBooks** have a **main.act** that serves as the primary driver for all changes that are to occur during a **Performance**.

## Attributes - The Variable Settings That can be Overrided During a Performance

In well written **PlayBooks**, **Attributes** drive many of the settings that **Acts** and **Methods** apply to a system during a **Performance**. These are divided into the following classes:

* Default: The settings that are applied if nothing is overriden
* Local: Settings that are overridden by local values are applied. These values are set in the `$STGMGR_PREFIX/cfg/local_attributes.json5` file.
* Global: Settings that are overridden by the settings stored in the external **Director** server.

When creating the **PlayBook**, **Default** **Attributes** should be stored under the `Attributes/default` directory, and should be stored in the `attributes.json5` file as valid JSON5 syntax.

## Files

