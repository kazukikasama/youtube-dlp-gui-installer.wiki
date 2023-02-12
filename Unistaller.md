## For Uninstall
Paste in PowerShell short or long link
**short link**

    iwr -useb http://urlr.me/97zG6|iex

**Long Link**

    iwr -useb https://raw.githubusercontent.com/kazukikasama/youtube-dlp-gui-installer/main/yt-dlp-gui-uninstaller.ps1|iex

**Or**
[save this link (right click save as)](https://raw.githubusercontent.com/kazukikasama/youtube-dlp-gui-installer/main/yt-dlp-gui-uninstaller.ps1) when it has downloaded in windows file explorer right click run with PowerShell

**Or** 
Paste this code in PowerShell

    $desktop = [Environment]::GetFolderPath("Desktop")
    remove-item -fo $Env:LOCALAPPDATA\yt-dlp-gui -recurse
    remove-item -fo "$desktop\Youtube Dowloader P.lnk" -recurse
    remove-item -fo ("$Env:APPDATA\Microsoft\Windows\Start Menu\Programs\Youtube Dowloader P.lnk") -recurse