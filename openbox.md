 

apt install openbox obmenu

~/.config/openbox/autostart.sh

yakuake & conky

Check: alsamixer, nmtui-connect

**~/.config/openbox/menu.xml**

>   <?xml version="1.0" encoding="utf-8"?>
>   <openbox_menu xmlns="http://openbox.org/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://openbox.org/                 file:///usr/share/openbox/menu.xsd">
>           <menu id="root-menu" label="Openbox 3">
>                 <item label="Terminal emulator">
>                          <action name="Execute">
>                                  <execute>x-terminal-emulator</execute>
>                          </action>
>                  </item>
>                  <item label="Web browser">
>                         <action name="Execute">
>                                  <execute>x-www-browser</execute>
>                          </action>
>                  </item>
>                 
>                <menu id="/Debian"/>
>                <separator/>
>                <menu id="client-list-menu"/>
>                <separator/>
>                <item label="alsamixer">
>                        <action name="Execute">
>                                <execute>xterm alsamixer</execute>
>                        </action>
>                </item>
>                <item label="nmtui-connect">
>                        <action name="Execute">
>                                <execute>xterm nmtui-connect</execute>
>                        </action>
>                </item>
>                <item label="Steam">
>                        <action name="Execute">
>                                <execute>steam</execute>
>                        </action>
>                </item>
>                <item label="Dolphin">
>                        <action name="Execute">
>                                <execute>dolphin</execute>
>                        </action>
>                </item>
>                <item label="Obmenu">
>                        <action name="Execute">
>                                <execute>obmenu</execute>
>                        </action>
>                </item>
>                <item label="ObConf">
>                        <action name="Execute">
>                                <execute>obconf</execute>
>                        </action>
>                </item>
>                <item label="Reconfigure">
>                        <action name="Reconfigure"/>
>                </item>
>                <item label="Restart">
>                        <action name="Restart"/>
>                </item>
>                <separator/>
>                <item label="Exit">
>                        <action name="Exit"/>
>                </item>
>                <item label="reboot">
>                        <action name="Execute">
>                                <execute>reboot</execute>
>                        </action>
>                </item>
>                <item label="poweroff">
>                        <action name="Execute">
>                                <execute>poweroff</execute>
>                        </action>
>                </item>
>        </menu>
> </openbox_menu>


/.config/conky/conky.conf
## Цвет фона

sudo nano /usr/lib/x86_64-linux-gnu/openbox-autostart

test -z $BG || $BG -solid "#CFE8CC"``