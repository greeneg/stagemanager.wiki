The Theatre client is configured using a JSON file. This JSON file on unix-like systems is normally located at /etc/stagemgr/config.json. On Windows, this file is located at C:\StageMgr\cfg\config.json. This JSON controls all components of the StageManager configuration management system. The configuration of is in the 'theatre' section.

Several entries are used by the Theatre client to modify it's behaviour. These items are listed below:

| Key | Optional | Section | Description of Setting and Possible Options | Type | UNIX Default | Win32 Default |
| --- | --- | --- | ------------------------------------------------------------------------------------------ | --- | --- | --- |
| cfgDirectory | Yes | main | This sets where the configuration for StageManager and its components are stored | path | `/etc/stagemgr` | `C:\StageMgr\cfg\` |
| logDirectory | Yes | main | Where the components of StageManager should save their log files | path | `/var/log/stagemgr` | `C:\StageMgr\logs\` |
| runDirectory | Yes | main | The working directory for StageManager components | path | `/var/lib/stagemgr` | `C:\StageMgr\run\` |
| colorOutput | Yes | main | The option to turn color output on or off | boolean | `true` | `true` |
| epicFile | Yes | theatre | Which file under the configuration directory that holds the list of PlayBooks assigned to a system | string | `epic.json` | `epic.json` |
| playbookRoot | Yes | theatre | The directory where playbooks that are assigned to a machine are stored after retrieval from the wardrobe under the working directory for StageManager and its components | string | `playbooks` | `playbooks` |
| stageDirectory | Yes | theatre | The directory where playbooks are initially downloaded from the Wardrobe are stored parented under the working directory of StageManager | string | `staging` | `staging` |
| fileCheckAlgorithm | Yes | theatre | The algorithm to use to determine if a file is up to date compared to the listing from Wardrobe. The list of options are<br>- md5<br>- sha1<br>- sha256<br>- sha612 | enum | `sha256` | `sha256` |
| mode | No | theatre | The mode that the client runs under. This can be either standalone or managed.<br>**Standalone**: does not query an external Director or Wardrobe. Can still be configured to point to an external Critic<br>**Managed**: Queries an external Director and wardrop. Requires setting the hosts that run the Director, Wardrobe, and Critic services | enum | NO DEFAULT | NO DEFAULT |
| directorUrl | depends | theatre | If the theatre client is configured for standalone mode, this defaults to using the local host for storage of the `director.json`, which assigns what PlayBooks should be associated with a host.<br><br>If the theatre client is configured for managed mode, a URL pointing to the host that runs the Director *must* be set | URL | | |
| wardrobeUrl | depends | theatre | If the theatre client is configured for standalone mode, this defaults to using the local host for storage of the PlayBooks.<br><br>If the theatre client is configured for managed mode, a URL pointing to the host that runs the Wardrobe *must* be set | URL | | |
| criticUrl | Yes | Theatre | This setting determines which Critic server the Theatre client will send Performance status information to. If the option is not set, Performance information will not be sent | URL | | | 