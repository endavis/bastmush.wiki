<details><summary>Table Of Contents</summary>
<p>
<ul>
<li>[[Introduction|bast_hunt#introduction]]</li>
<li>[[Installation|bast_hunt#installation]]</li>
<li>[[Other things to look for|bast_hunt#other-things-to-look-for]]</li>
<li>[[Troubleshooting|bast_hunt#troubleshooting]]</li>
<li>[[Examples|bast_hunt#examples]]</li>
<li>[[Help|bast_hunt#help]]</li>
<li>[[Variables|bast_hunt#variables]]</li>
</ul>
</p></details>

# Introduction

- Implements autohunt and hunttrick (help hunttrick)

# Installation

- See the [[Installation]] Page
- The command for this plugin is `bh`
- There are 2 aliases included with this plugin:
- `ht` to `bh trick`
- `ha` to `bh auto`

# Other things to look for

- set the automapper variable to true to do an automatic 'mapper area (room)' when using hunttrick
- `bh set automapper true`

# Troubleshooting

- if something goes wrong, reload the plugin, that usually fixes it

# Examples

- `ha guard` - autohunt guard
- `ht princess` - use the hunt trick to find the princess
- `bh stop` - stop doing the autohunt/hunt trick

# Help
```
    ------- Hunting -------
    auto            : autohunt a mob
    trick           : use hunt trick on a mob
    stop            : stop the hunt
    off             : stop the hunt
```
# Variables
```
    Specific settings for this plugin
    automapper                     : true                 - do an automatic 'mapper area (room)' when using hunttrick
```