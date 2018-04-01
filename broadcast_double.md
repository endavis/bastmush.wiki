<details><summary>Table Of Contents</summary>
<p>
<ul>
<li>[[Introduction|broadcast_double#introduction]]</li>
<li>[[Installation|broadcast_double#installation]]</li>
<li>[[Troubleshooting|broadcast_double#troubleshooting]]</li>
<li>[[Help|broadcast_double#help]]</li>
</ul>
</p></details>

# Introduction
- Author: Bast
- this is a plugin that broadcasts when double is active, it broadcasts a timer every 30 seconds
- it is used for the [[miniwin_double]] plugin

# Installation
- see the [[Installation]] page
- The default command for this plugin is `bdbl`

# Troubleshooting
- run the command `bdbl debug` to enable debugging

# Help
```
[FOR PLUGIN AUTHORS ONLY]

Detects when there is double

Example:

  function OnPluginBroadcast (msg, id, name, text)
    if id == "aaafc15678afa22343c5a327" then
      if msg == 1 then
        --get the timer info
        loadstring( text )()
        -- do something with timer
      end
    end -- playing status changed
  end

xBroadcast_Double : Broadcast 1
timer = {}
  timer.text = "2 m"
  timer.secs = 90
```