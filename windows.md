
# PowerShell
## Allow run script

set-executionpolicy remotesigned
## Change font
   
    chcp 850

(defaut 936 for chinese)

## Get command

get-command git | select definintion


## Get PowerShell Version

    PS C:\Users\Nick> Get-Host                                             
                                                                       
                                                                       
    Name             : ConsoleHost                                         
    Version          : 2.0                                                 
    InstanceId       : 9e8d79ae-8887-4fd6-a943-e653258c3a9f                
    UI               : System.Management.Automation.Internal.Host.Internal 
                       HostUserInterface                                   
    CurrentCulture   : zh-CN                                               
    CurrentUICulture : zh-CN                                               
    PrivateData      : Microsoft.PowerShell.ConsoleHost+ConsoleColorProxy  
    IsRunspacePushed : False                                               
    Runspace         : System.Management.Automation.Runspaces.LocalRunspac 
                       e                                                   

Precisisely                                                                 
                                                                       
    PS C:\Users\Nick> $PSVersionTable.PSVersion                            
                                                                       
    Major  Minor  Build  Revision                                          
    -----  -----  -----  --------                                          
    2      0      -1     -1                                                



## find 10 largest files in a folder

    gci . -r | sort Length -desc | select fullname -f 10

with size information

    Get-ChildItem -recurse | Sort-Object length -descending 
        | select-object -first 10 
        | ft name, @{Label='SizeMB'; Expression={"{0:N0}" -f ($_.Length/1MB)}} -wrap -auto


## background jobs


    PS d:\> Start-job {godoc -http=:8080}

    Id     Name            PSJobTypeName   State         HasMoreData     Location             Command
    --     ----            -------------   -----         -----------     --------             -------
    3      Job3            BackgroundJob   Running       True            localhost            godoc -http=:8080


    PS d:\> job

    Id     Name            PSJobTypeName   State         HasMoreData     Location             Command
    --     ----            -------------   -----         -----------     --------             -------
    1      Job1            BackgroundJob   Running       True            localhost            godoc -http=:8080


PS d:\>


    PS d:\> Stop-Job -id 1
    PS d:\> job

    Id     Name            PSJobTypeName   State         HasMoreData     Location             Command
    --     ----            -------------   -----         -----------     --------             -------
    1      Job1            BackgroundJob   Stopped       False           localhost            godoc -http=:8080

## Get MD5/SHA1
    Get-FileHash <filepath> -Algorithm MD5





# Tree command:
    tree -v  # Sort files alphanumerically by version.

# Add application to autostart:

How do I put my hotkeys and hotstrings into effect automatically every time I start my PC?

There is a folder in the Start Menu called Startup.  If you put a shortcut to your script in that folder, the script will launch automatically every time you start your PC. To create a shortcut:

Find the script file, select it, and press Control-C. Right-click the
Start button (typically at the lower left corner of the screen) and
choose "Explore All Users". Navigate to the Startup folder inside the
Programs folder. From the menu bar, choose Edit -> Paste Shortcut. The
shortcut to the script should now be in the Startup folder.

## SSH

Fix "Could not open a connection to your authentication agent." when using ssh-add

 44201 views

identity 
ssh-add 
ssh-agent 
ssh 
shell 
 on May 6, 2013

If you're trying to add identities to the authentication agent using ssh-add you might get the following error:

Could not open a connection to your authentication agent.
The reason as the error message suggests is, ssh-add doesn't know how to talk with the authentication agent.

The problem can be solved by setting SSH_AUTH_SOCK environment variable.

If you run ssh-agent you should get some output like this:

SSH_AUTH_SOCK=/tmp/ssh-agVZL13989/agent.13989; export SSH_AUTH_SOCK;
SSH_AGENT_PID=13990; export SSH_AGENT_PID;
echo Agent pid 13990;
now if you evaluate the command output in your shell, the variable will be set:

    eval $(ssh-agent)

Hope it helps.

https://coderwall.com/p/rdi_wq/fix-could-not-open-a-connection-to-your-authentication-agent-when-using-ssh-add

# Remap key

KeyTweak

# Terminal Emulator

    ConEmu

# The Best Windows Software

 - 7-zip
 - top100files
 - TreeSizeFree
 - dupeGuru

# Top useful site
 - lifehacker
 - howtogeek
 - makeuseof

# VLC
Start VLC with proxy:
    
    VLC.exe --http-proxy=myusername:mypassword@SERVERNAME:8080

# Chocolatey package management
    cup all #upgrade all installed packages.

# Sublime Text
sublimetext2 插件 PlainTasks 任务图标（Unicode字符）显示不正常的解决办法

安装后图标不正常： 打开
    
    “Preferences/PackageSettings/PlainTasks/Settings-User”
    
加入设置： 

    { "font_options":["subpixel_antialias","no_round","directwrite"]}