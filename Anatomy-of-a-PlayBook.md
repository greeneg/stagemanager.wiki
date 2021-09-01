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

Any proprietary **Playbooks** should not ship a license file, and should state their license as **Proprietary** in the metadata.json5.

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

This sub-folder contains all of the **Acts** that drive the changes to a system. All **Acts** use a light-weight DSL that is layered on top of normal Perl code. This means that any valid Perl code can be used in **Acts**, however, various **Methods** that make up the DSL simplify the process of configuring a host and are designed for idempotence to ensure that the **Performance** only changes what needs changed, and nothing more to match the desired state of a system.

See the [DSL](domain-specific-language) reference for more information about how to write **Acts**.

### main.act - The default Act of a PlayBook

All **PlayBooks** have a **main.act** that serves as the primary driver for all changes that are to occur during a **Performance**.

## Attributes - The Variable Settings That can Override Lower Scope Settings During a Performance

In well written **PlayBooks**, **Attributes** drive many of the settings that **Acts** and **Methods** apply to a system during a **Performance**. These are divided into the following classes:

* Default: The settings that are applied if no overrides are supplied
* Local: Settings that are overridden by local values are applied. These values are set in the `$STGMGR_PREFIX/cfg/local_attributes.json5` file.
* Global: Settings that are overridden by the settings stored in the external **Director** server.

When creating the **PlayBook**, **Default** **Attributes** should be stored under the `Attributes/default` directory, and should be stored in the `attributes.json5` file as valid JSON5 syntax.

## Files

This folder contains any files that would normally be dropped into place via the `File` resource. These files are versioned on the **Wardrobe** server for retrieval during a **Performance** to ensure no one has tampered with the files tree between runs. This can be plain text, archives, or even binary executables. There is a maximum file size limit which is defined in the **Wardrobe** server's configuration.

It is recommended that files above 100MB be stored externally in traditional web servers, or block storage systems like S3 or Ceph.

## Templates

This directory contains the template files used by the **Playbook** for files that are mutated to create configuration or text files that are installed by the **Playbook**.

All template files must be in Template Toolkit format. See [here](http://www.template-toolkit.org/) for information on how to write Template Toolkit files.

## Tests

The `Tests` directory contains the various tests for the **Playbook**. They are organized based off the scope level that they are designed to test.

Normally, tests are written for the **default** scope, where no overrides are validated for testing.

Unlike other aspects of **StageManager**, for now, tests are written in Ruby, and use the Inspec tool for validating systems for **Performance** success.

All tests should be organized numerically, so that the test run will organize them in order of desired execution, with `00-default.rb` as the first test that would normally be run.

See [here](https://docs.chef.io/inspec/) for more information about Inspec.
