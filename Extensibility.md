# Available Hooks
## Serverside
|              Event Name              |                                                                   Arguments                                                                   |
|:------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------:|
| `CaptainPRICE.FakeOverlay.OnBadNetMsg` | `ply`: The player who sent net message.                                                                                                         |
| `CaptainPRICE.FakeOverlay.OnClose`     | `clickedWhat`: true if victim have pressed 'x' sign; false if 'Close' button was pressed instead.<br>`ply`: The player that closed the fake overlay. |
| `CaptainPRICE.FakeOverlay.OnSend`      | `invoker`: The player who invoked the command.<br>`message`: The message to be shown on the fake overlay.                                       |
| `CaptainPRICE.FakeOverlay.OnShown`     | `message`: The message that is shown on the fake overlay.<br>`ply`: The player that received the fake overlay.                                       |

## Clientside
|            Event Name            |                                            Arguments                                            |
|:--------------------------------:|:-----------------------------------------------------------------------------------------------:|
| `CaptainPRICE.FakeOverlay.OnClose` | `clickedWhat`: true if victim have pressed 'x' sign; false if 'Close' button was pressed instead. |
| `CaptainPRICE.FakeOverlay.OnShown` | `message`: The message that is shown on the fake overlay.                                         |

# Hooks - Example Code
```
-- Hook Examples (for 3rd party addons/code):
if SERVER then
	-- Serverside Hooks
	hook.Add('CaptainPRICE.FakeOverlay.OnClose', 'Teleport victim when they close fake overlay', function(clickedWhat, ply)
		ply:SetPos(vector_origin)
	end)

	hook.Add('CaptainPRICE.FakeOverlay.OnShown', 'Notify everybody when victim receives fake overlay', function(message, ply)
		PrintMessage(HUD_PRINTCENTER, ply:Nick() .. ' has received fake overlay (' .. message .. ').')
	end)

	hook.Add('CaptainPRICE.FakeOverlay.OnBadNetMsg', 'Log bad Net requests of fake overlay', function(ply)
		ErrorNoHalt('FakeOverlay: Detected bad (request) network from ' .. ply:SteamID() .. ' player!\n')
	end)
elseif CLIENT then
	-- Clientside Hooks
	hook.Add('CaptainPRICE.FakeOverlay.OnClose', 'Print info when local player closes fake overlay', function(clickedWhat)
		print('You have closed fake overlay (by clicking ' .. (clickedWhat and 'x sign' or 'close button') .. ').')
	end)

	hook.Add('CaptainPRICE.FakeOverlay.OnShown', 'Print info when local player receives fake overlay', function(message)
		print('You have received fake overlay (' .. message .. ').')
	end)
end
```

# Available Functions
## Serverside
|              Function              |                                                  Arguments                                                 |                                Description                               |                                  Example                                  |
|:----------------------------------:|:----------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------:|:-------------------------------------------------------------------------:|
| `Player.GetLastFakeOverlayMessage` |                                                                                                            | Returns last message that has been shown on player's fake overlay.       | `player.GetAll()[1]:GetLastFakeOverlayMessage()`                          |
| `Player.HasFakeOverlayScreen`      |                                                                                                            | Returns true if player has fake overlay on the screen; otherwise, false. | `player.GetAll()[1]:HasFakeOverlayScreen()`                               |
| `Player.ShowFakeOverlayScreen`     | `invoker`: The player who invoked the command.<br>`message`: The message to be shown on the fake overlay. | Sends the fake overlay with custom message to the victim's screen.       | `player.GetAll()[1]:ShowFakeOverlayScreen(NULL, 'You have been banned.')` |
