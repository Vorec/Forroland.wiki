WinWaitActive, Darkfall Online
#IfWinActive, Darkfall Online


~w::
send, {f12 DOWN}
return


#MaxThreads 6
#MaxThreadsPerHotkey 6

;; Attack Spamm
L::
Toggle := !Toggle
Loop
{
   If (toggle) {
      TrayTip,,witheal On
      WinActivate, Darkfall Online,
      send, 4
      sleep, 10
      send, 5
      sleep, 10
      send, 6
      sleep, 10
      send, 7
      sleep, 10
      send, 8
      sleep, 10
      send, 9
      sleep, 10
      }
   else {
      TrayTip,,witheal Off
      WinActivate, Darkfall Online
      return
   }
}
return


*::
if toggle := !toggle
Send, {F12 down}
else
Send, {F12 up}
return

IniFile := "C:\loot.txt"
FileGetSize, size, %IniFile%
if (size = "") {
MsgBox Setting up
IniWrite, 1300, %IniFile%, Loot, xdest ; --- destination x pos
IniWrite, 700, %IniFile%, Loot, ydest ; --- destination y pos
} else {
IniRead, xdest, %IniFile%, Loot, xdest ; --- destination x pos
IniRead, ydest, %IniFile%, Loot, ydest ; --- destination y pos
}
CoordMode, Pixel



v:: ;quick loot -------------------------

MouseGetPos, x1, y1
MouseClickDrag, left, x1, y1, xdest, ydest, 0 ;0 is mouse speed, 0 is instant
MouseMove, x1, y1, 0 ;0 is mouse speed, 0 is instant

return

$^Z:: ;loot destination ------------------------->

MouseGetPos, xdest, ydest
IniWrite, %xdest%, %IniFile%, Loot, xdest
IniWrite, %ydest%, %IniFile%, Loot, ydest

return

; Weapon swaps on mousewheel
wheelup::
Send, {Numpad7}
sleep, 200
send, {HOME}
return

wheeldown::
Send, {Numpad4}
sleep, 200
send, {insert}
return

return



xbutton2::
Send, {Numpad1}
Sleep, 600
send, {Numpad0}
return

Up::
WinSet, Style, -0xC00000, A
Return

Down::
WinSet, Style, +0xC00000, A
Return

Left::
Suspend, Toggle

tab::
send, {-}
send, {click}
sleep, 10
send, {=}
send, {click}
sleep, 10
send, {[}
send, {click}
sleep, 10
send, {]}
sleep, 10
send, {click}
send, {\}
sleep, 10
send, {click}
send, {;}
sleep, 10
send, {click}
send, {'}
sleep, 10
send, {click}
return

!wheelup::
send, {Numpad}
return

!wheeldown::
send, {Numpad}
return

+xbutton2::
send, {Numpad}
return

+xbutton1::
send, {DELETE}
return

!q::
send, {5}
return

!e::
send, {6}
return

!A::
send, {7}
return

!D::
send, {8}
return

`::
SEND, {9}
RETURN

!`::
send, {0}
return

~Q::
SEND, {F7}
sleep, 20
send, {click}
RETURN

~E::
SEND, {F8}
RETURN

~R::
SEND, {f9}
RETUrn

~F::
SEND, {}
RETURN

xbutton1::
send, {.}
return