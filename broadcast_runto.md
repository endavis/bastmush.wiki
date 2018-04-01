<details><summary>Table Of Contents</summary>
<p>
<ul>
<li>[[Introduction|broadcast_runto#introduction]]</li>
<li>[[Installation|broadcast_runto#installation]]</li>
<li>[[Troubleshooting|broadcast_runto#troubleshooting]]</li>
<li>[[Help|broadcast_runto#help]]</li>
</ul>
</p></details>

# Introduction
- Author: Bast
- this is a plugin that broadcasts when using runto

# Installation
- see the [[Installation]] page
- The default command for this plugin is `brunto`

# Troubleshooting
- run the command `brunto debug` to enable debugging

# Help
```
[FOR PLUGIN AUTHORS ONLY]

Detects when there is a change in state

Example:

  function OnPluginBroadcast (msg, id, name, text)
    if id == "aaa7b6edb20fa44565c5a327" then
      if msg == 1 then
        -- runto started
      elseif msg == 2 then
        -- done with runto
      end
    end -- playing status changed
  end
```