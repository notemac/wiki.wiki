# Deployment script
```powershell
<#
.SYNOPSIS
    .
.DESCRIPTION
    Deploy .NET Web App to remote IIS. 
    Required:
      - PowerShell 7.2 (https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2#msi)
.PARAMETER Server
    Remote server IP address.
.PARAMETER Username
    Remote username.
.PARAMETER Password
    Remote password.
.PARAMETER Project
    Local path to the '.csproj' project file.
    Example: C:\repos\TestSolution\TestProject\TestProject.csproj
.PARAMETER LocalPublishFolder
    Local path to the folder where to publish the project.
    Example: C:\repos\TestSolution\TestProject\bin\Release\publish\
.PARAMETER RemotePublishFolder
    Remote path to the folder where to copy the published project from @LocalPublishFolder.
    Example: C:\inetpub\app\TestProject\
.PARAMETER PublishProfile
    Name of the publish profile file without file extension '.pubxml'.
    The publish profiles are found in the '<project_folder>/Properties/PublishProfiles' folder.
.PARAMETER AppPool
    IIS application pool name.
.PARAMETER BlockedFiles
    Files blocked by IIS while running app.
.PARAMETER Revert
    Specify for reverting files which were renamed by adding '_iisold' postfix.
.PARAMETER Clear
    Specify for deleting old files that match '*_iisold' pattern.
.LINK
    https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote?view=powershell-7.2
.LINK
    https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command?view=powershell-7.2
.LINK
    https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters?view=powershell-7.2
.EXAMPLE
     .\XDeploy-IIS.ps1 -Server "XXX.XXX.XXX.XXX" -Username "XXXXXX" [-Password "XXXXXX"] -Project "C:\repos\TestSolution\TestProject\TestProject.csproj" -LocalPublishFolder "C:\repos\TestSolution\TestProject\bin\Release\publish\" -RemotePublishFolder "C:\inetpub\app\TestProject\" -PublishProfile "ProdProfile" -AppPool "TestProject" -BlockedFiles "*.exe","*.dll"
.EXAMPLE
     .\XDeploy-IIS.ps1 -Server "XXX.XXX.XXX.XXX" -Username "XXXXXX" [-Password "XXXXXX"] -RemotePublishFolder "C:\inetpub\app\TestProject\" -Revert
.EXAMPLE
     .\XDeploy-IIS.ps1 -Server "XXX.XXX.XXX.XXX" -Username "XXXXXX" [-Password "XXXXXX"] -RemotePublishFolder "C:\inetpub\app\TestProject\" -Clear
#>

param (
    [Parameter(Mandatory)][string]$Server = "",
    [Parameter(Mandatory)][string]$Username = "",
    [string]$Password = $(Read-Host "Enter password for remote user [${username}]" -MaskInput),
    [string]$Project = "",
    [string]$LocalPublishFolder = "",
    [Parameter(Mandatory)][string]$RemotePublishFolder = "",
    [string]$PublishProfile = "",
    [string]$AppPool = "",
    [string[]]$BlockedFiles=@("*.exe", "*.dll"),
    [switch]$Revert,
    [switch]$Clear
)

function DeleteOldFiles([string]$RemotePublishFolder, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Invoke-Command -Session $Session.Value -ScriptBlock {
        Write-Host "[${Using:Server}] " -NoNewline
        Write-Host "Deleting old files that match '*_iisold' pattern" -ForegroundColor White -BackgroundColor DarkGray
        $Files = Get-ChildItem $using:RemotePublishFolder -Include "*_iisold" -Recurse -File | Select $_.FullName
        foreach ($File in $Files)
        {
            Write-Host "[${Using:Server}] Deleting ${File}"
            Remove-Item -Path $File -Force -ErrorAction Stop
        }
    } -ErrorVariable Errors
    OnError $Errors $Server $Session
}

function CloseSession([string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    if ($Session.Value -ne $null)
    {
        Write-Host "[localhost >> ${Server}] " -NoNewline
        Write-Host "Closing session to ${Server}" -ForegroundColor Cyan
        Remove-PSSession -Session $Session.Value -ErrorAction Continue
        $Session.Value = $null
    }
    try
    {   #Remove sessions created in the current session just to be sure
        Get-PSSession | Remove-PSSession -ErrorAction SilentlyContinue
    }
    catch { }
}

function ExitScript([string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    CloseSession $Server $Session
    exit
}

function OnError([System.Collections.ArrayList]$Errors, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    if ($Errors.Count -gt 0)
    {
        Write-Host "DEPLOYMENT FAILED" -BackgroundColor DarkRed -ForegroundColor White
        ExitScript $Server $Session
    }
}

function CreateSession([string]$Server, [string]$Username, [string]$Password) 
{
    $SecurePassword = $Password | ConvertTo-SecureString -AsPlainText -Force
    $Credential = New-Object System.Management.Automation.PSCredential -ArgumentList $Username, $SecurePassword
    Write-Host "[localhost >> ${Server}] " -NoNewline
    Write-Host "Creating session to ${Server}" -ForegroundColor Cyan
    $Session = New-PSSession -ComputerName $Server -Credential $Credential -ErrorVariable Errors
    OnError $Errors $Server ([ref]$Session)
    return $Session
}

function PublishProject([string]$Project, [string]$LocalPublishFolder, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Write-Host "[localhost] " -NoNewline
    Write-Host "Publishing ${Project} to ${LocalPublishFolder}" -ForegroundColor White -BackgroundColor DarkGray
    $Result = dotnet publish $Project -c Release -o $LocalPublishFolder -p:PublishProfile=$PublishProfile --nologo
    if ($LastExitCode -ne 0)
    {
        foreach($Error in $Result)
        {
            Write-Host $Error -ForegroundColor Red
        }
        OnError $Result $Server $Session
    }
}

function RenameFiles([string]$RemotePublishFolder, [string[]]$BlockedFiles, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Write-Host "[${Server}] " -NoNewline
    Write-Host "Renaming files by adding postfix '_iisold': ${BlockedFiles}" -ForegroundColor White -BackgroundColor DarkGray
    $Result = Invoke-Command -Session $Session.Value -ScriptBlock {
        $Files = Get-ChildItem $using:RemotePublishFolder -Include $using:BlockedFiles -Recurse -File | ForEach-Object {$_.FullName}
        foreach ($File in $Files)
        {
            Write-Host "[${Using:Server}] Renaming ${File} to ${File}_iisold"
            Rename-Item -Path $File -NewName "${File}_iisold" -ErrorAction Stop
        }
    } -ErrorVariable Errors
    OnError $Errors $Server $Session
}

function RevertFiles([string]$RemotePublishFolder, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Write-Host "[${Server}] " -NoNewline
    Write-Host "Reverting files by removing postfix '_iisold'" -ForegroundColor White -BackgroundColor DarkGray
    $Result = Invoke-Command -Session $Session.Value -ScriptBlock {
        $Files = Get-ChildItem $using:RemotePublishFolder -Include "*_iisold" -Recurse -File | ForEach-Object {$_.FullName}
        foreach ($File in $Files)
        {
            $NewName = $File.Substring(0, $File.Length - 7)
            if (Test-Path -Path $NewName)
            {
                Write-Host "[${Using:Server}] Deleting ${NewName}"
                Remove-Item -Path $NewName -Force
            }
            Write-Host ("[${Using:Server}] Renaming ${File} to " + $NewName)
            Rename-Item -Path $File -NewName $NewName
        }
    }
}

function CopyFiles([string]$LocalPublishFolder, [string]$RemotePublishFolder, [string[]]$BlockedFiles, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Write-Host "[localhost >> ${Server}] " -NoNewline
    Write-Host "Copying files from ${LocalPublishFolder} to ${RemotePublishFolder}" -ForegroundColor White -BackgroundColor DarkGray

    $Dirs = Get-ChildItem $LocalPublishFolder -Recurse -Directory | ForEach-Object {$_.ToString()}
    if ($Dirs.Length -gt 0)
    {
        Invoke-Command -Session $Session.Value -ScriptBlock {
            foreach ($Dir in $using:Dirs)
            {
                $NewPath = ($using:RemotePublishFolder + $Dir.Replace($using:LocalPublishFolder, ""))
                if (-not (Test-Path -Path $NewPath))
                {
                    Write-Host "[${using:Server}] Creating directory ${NewPath}"
                    New-Item -ItemType "directory" -Path $NewPath -Force -ErrorAction Stop | Out-Null
                }
            }
        } -ErrorVariable Errors
        OnError $Errors $Server $Session
    }
    
    $Files = Get-ChildItem $LocalPublishFolder -Recurse -File | ForEach-Object {$_.FullName}
    foreach ($File in $Files)
    {
        $NewPath = ($RemotePublishFolder + $File.Replace($LocalPublishFolder, ""))
        Write-Host "[localhost >> ${Server}] Copying ${File} to ${NewPath}"
        Copy-Item -Path $File -Destination $NewPath  -Force -ToSession $Session.Value -ErrorVariable Errors
        OnError $Errors $Server $Session 
    }
}

function RecycleAppPool([string]$AppPool, [string]$Server, [ref][System.Management.Automation.Runspaces.PSSession]$Session) 
{
    Invoke-Command -Session $Session.Value -ScriptBlock {
         $Pool = Get-IISAppPool $using:AppPool
         if ($Pool.State -eq "Stopped")
         {
            Write-Host "[${Using:Server}] " -NoNewline
            Write-Host "Application pool '${Using:AppPool}' is stopped" -ForegroundColor Yellow
            Write-Host "[${Using:Server}] " -NoNewline
            Write-Host "Starting application pool '${Using:AppPool}'" -ForegroundColor Yellow
            Start-WebAppPool $using:AppPool
         }
         elseif ($Pool.State -eq "Started")
         {
            Write-Host "[${Using:Server}] " -NoNewline
            Write-Host "Application pool '${Using:AppPool}' is running" -ForegroundColor Yellow
            Write-Host "[${Using:Server}] " -NoNewline
            Write-Host "Recycling application pool '${Using:AppPool}'" -ForegroundColor Yellow
            Restart-WebAppPool $using:AppPool
         }
    } -ErrorVariable Errors
    OnError $Errors $Server $Session
}

$Session = $null
try
{
    $Session = CreateSession $Server $Username $Password

    if ($Revert)
    {
        RevertFiles $RemotePublishFolder $Server ([ref]$Session)
        ExitScript $Server ([ref]$Session)
    }

    if ($Clear)
    {
        DeleteOldFiles $RemotePublishFolder $Server ([ref]$Session)
        ExitScript $Server ([ref]$Session) 
    }

    PublishProject $Project $LocalPublishFolder $Server ([ref]$Session)
    DeleteOldFiles $RemotePublishFolder $Server ([ref]$Session)
    RenameFiles $RemotePublishFolder $BlockedFiles $Server ([ref]$Session)
    CopyFiles $LocalPublishFolder $RemotePublishFolder $BlockedFiles $Server ([ref]$Session)
    RecycleAppPool $AppPool $Server ([ref]$Session)
    Write-Host "DEPLOYMENT SUCCEEDED" -ForegroundColor Green
}
finally
{
    CloseSession $Server ([ref]$Session)
}
```
# Important considerations

* [IIS Thread Pool](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool) != CLR Thread Pool
* Процесс может иметь только один CLR Thread Pool. В конфигурационном файле можно установить минимальное кол-во потоков [MinThreads](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading) для пула потоков при старте приложения. Во время выполнения программы необязательно, что все MinThreads будут созданы сразу, но если потребуется новый поток, то он будет создан **моментально**. При превышении порога MinThreads далее новые потоки будут создаваться с задержкой (500 ms), а если поток не используется определенное время, то он удаляется.
* [How to correctly reset, restart, and recycle IIS websites:](https://www.leansentry.com/guide/reset-restart-recycle-iis)

| Change  | How it’s applied |
| ------------- | ------------- |
| IIS website and application pool changes (applicationHost.config) | WAS and W3SVC automatically detect changes to website and application pool definitions, and reflect them into the Http.sys listener configuration on the fly.  |
| Web.config (application level)  | IIS triggers a restart of the affected application.  |
|[IIS registry keys](https://docs.microsoft.com/en-us/troubleshoot/developer/webapps/iis/general/use-registry-keys)|Changes are NOT detected automatically, must recycle affected application pool to pick up.|
|...|...|

---

# Sites -> Advanced settings

## General

* ```Preload Enabled [preloadEnabled]```  
If true, preload feature is enabled for the application.  
Если ```True```, то при запуске ```Application Pool``` посылается фейковый "/" запрос для инициализации веб-приложения. Изменить фейковый запрос можно как для всего пула, так и для конкретного приложения в пуле:  
  * Перейти в Site -> Configuration Editor
  * Section: system.webServer/applicationInitialization
  * From: "AppName Web.config" (для конкретного приложения), "ApplicationHost.config \<location path='AppPoolName'/\>" (для всего пула)
  * Раскрыть строку "(Collection)" и добавить "Item" в коллекцию, указав значения для "initializationPage".  
![IIS 2022-04-08 174621](https://user-images.githubusercontent.com/43244677/162482491-2469c9f8-625e-4d31-ba0e-2bb0c9c0963c.png)  
  * В строке "doAppInitAfterRestart" установить "True".

  Дополнительно для IIS необходимо установить модуль ```ApplicationInitializationModule``` и параметр пула ```Start Mode = AlwaysRunning``` в разделе ```General```.  
  **Recommended value**: True.  
  PowerShell:  
  ```powershell
  $Site = 'app1/' # Need a slash at the end
  appcmd set app $Site /preloadEnabled:true
  ```

---

## Limits

* ```Connection Time-out (seconds) [connectionTimeout]```  
Period of time (in seconds) a connection can remain inactive before being disconnected.  
Если в течение этого периода времени TCP-соединение неактивно, то IIS закрывает его.  
**Default value**: 120
* ```Maximum Concurrent Connections [maxConnections]```  
Maximum number of concurrent connections permitted by HTTP.sys. Connections that exceed this limit receive a "Service Unavaliable" response (by default, an HTTP 503 error).  
Определяет максимальное кол-во одновременных TCP-соединений.  
**Default value**: 4294967295.  
**Recommended value**: 1000-5000.  
**PowerShell**:
```powershell
$Site = 'app1'
$MaxConnections = 4096
appcmd set site $Site /limits.maxConnections:$MaxConnections
```

---

# Application Pools -> Advanced settings

## General

* ```Queue Length [queueLength]```  
Maximum number of requests that HTTP.sys will queue for the application. When the queue is full, new requests receive a 503 "Service Unavalaible" response.  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /queueLength:5000
```

* ```Start Mode [startMode]```  
Configures application pool to run in On Demand Mode or Always Running Mode.  
Если ```Start Mode = OnDemand```, то при запуске ```Application Pool```, который был остановлен, новый процес ```w3wp.exe``` будет создан только после первого запроса к веб-приложению.  
Если ```Start Mode = AlwaysRunning```, то при запуске ```Application Pool```, который был остановлен, новый процес ```w3wp.exe``` будет создан сразу же, даже если еще не было запросов от клиента, но веб-приложение будет запущено только после первого запроса.  
**Recommended value**: AlwaysRunning.  
**PowerShell**:
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /startMode:AlwaysRunning
```

**Пример**  
Настройки: ```Maximum Concurrent Connections = 30```, ```Queue Length = 11```.  
Отправляем параллельно 25 запросов, которые должны выполняться в течение часа.  
В итоге: 4 запроса завершаются с кодом 503 (Service Unavalaible), 11 запросов находятся в очереди, и только 10 запросов обрабатываются параллельно. При этом TCP-соединения устанаваливаются для 21 (11 + 10) запроса.  
По непонятной причине только 10 запросов обрабатываются параллельно, что, возможно, связано с [IIS Thread Pool](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool) или с количеством фиизческих ядер (6 штук).  

---

## Process Model

* ```Idle Time-out (minutes) [idleTimeout]```  
Amount of time (in minutes) a worker process will remain idle before it shuts down. A worker process is idle if it is not processing requests and no new requests are received.  
**PowerShell**:  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /processModel.idleTimeout:00:00:00
```
* ```Idle Time-out Action [idleTimeoutAction]```  
What action to perform when the idle Time-out duration has been reached.  
**PowerShell**:  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /processModel.idleTimeoutAction:Suspend
```
* ```Shutdown Time Limit (seconds) [shutdownTimeLimit]```  
  Period of time (in seconds) a worker process is given to finish processing requests and shut down. If the worker process exceeds the shutdown time limit, it is terminated.  
  * Если остановить (**Stop**) ```Application Pool```, но оставить включенным ```Site```, то процесс ```w3wp.exe (связанный с этим пулом)``` продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```. Новые запросы будут отклоняться, а запустить пул заного в течение этого периода времени не получится.  
  * Если перезапустить (**Recycle**) ```Application Pool```, но оставить включенным ```Site```, то процесс ```w3wp.exe (связанный с этим пулом)``` продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```. При этом сразу же параллельно будет создан новый процесс ```w3wp.exe (связанный с этим пулом)``` для обработки новых запросов.  
  * Если остановить (**Stop**) ```Site```, но оставить включенным ```Application Pool```, то сразу же параллельно будет создан новый процесс ```w3wp.exe (связанный с этим пулом)```, а прежний процесс продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент остановки пула, но не дольше чем ```Shutdown Time Limit```.  

  <u>Новый процесс ```w3wp.exe``` создается параллельно прежнему процессу, только если параметр пула ```Disable Overlapped Recycle = FALSE```.</u>  
**Recommended value**: 2 * Average Request Processing Time (seconds).  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /processModel.shutdownTimeLimit:00:00:30
```

---

## Rapid-Fail Protection

* ```"Service Unavailable" Response Type [loadBalanaceCapabilities]```  
If set to HttpLevel and the application pool is stopped, HTTP.sys will return an HTTP 503 error. If set to TcpLevel, HTPP.sys will reset the connection. This is useful if a load balancer recognizes one of the response types and subsequently redirects it.  
Для ```"Service Unavailable" Response Type = HttpLevel``` в случае если ```Application Pool``` остановлен или превышено число одновременных подключений, то IIS вернет ошибку 503. На стороне IIS сокет перейдет в статус ```TIME_WAIT```, на стороне клиента эти же TCP-соединения сразу будут закрыты и ресурсы освобождены.  
Для ```"Service Unavailable" Response Type = TcpLevel``` в случае если ```Application Pool``` остановлен или превышено число одновременных подключений, то IIS разорвет TCP-соединения. На стороне клиента и IIS сокеты закроются и ресурсы будут освобождены. На стороне клиента в случае использования ```async/await-запросов``` возникнет ```HtttpRequestException```, но иногда сервер может вернуть ошибку 500 (Internal Server Error).  
Используйте ```TcpLevel```, чтобы сокет не переходил в статус ```TIME_WAIT``` на стороне IIS и ресурсы освобождались сразу. Клиенту станет сложнее распознавать ошибку 503 (Service Unavailable), но такая ситуация может возникнуть, только если при настройке IIS не будет правильно учтена нагрузка на веб-сервис.  
**PowerShell**:  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /failure.loadBalancerCapabilities:HttpLevel
```
* ```Enabled [rapidFailProtection]```  
If true, the application pool is shut down if there are a specified number of worker process crashes (Maximum Failures) within a specified time period (Failure Interval). By default, an application pool is shut down if there are 5 crashes within a 5 minute interval.  
**Recommended value**: True.

---

## Recycle

* ```Disable Overlapped Recycle [disallowOverlappingRotation]```  
If true, the application pool recycle will happen such that the existing worker process exits before another worker process is created. Set to true if the worker process loads an application that does not support multiple instances.  
Если ```False```, то, например, при перезапуске (**Recycle**) ```Application Pool``` или изменении его конфигурации, или при перезапуске (**Restart/Start/Stop**) ```Site``` или изменении его конфигурации, параллельно текущему процессу ```w3wp.exe``` сразу же будет создан новый. Прежний процесс продолжит выполняться до завершения всех HTTP-запросов, обрабатываемых в момент перезапуска, но не дольше чем ```Shutdown Time Limit```. Новые запросы будут отправляться свежему процессу ```w3wp.exe```.  
Если ```True```, то новый процесс ```w3wp.exe``` будет создан только тогда, когда клиент отправит очередной запрос.  
**Recommended value**: False.  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /recycling.disallowOverlappingRotation:false
```
* ```Disable Recycling for Configuration Changes [disallowRotationOnConfigChange]```  
If true, the application pool will not recycle when its configuration is changed.  
Если ```Disable Recycling for Configuration Changes = TRUE```, то при изменении конфигурации ```Application Pool``` процесс ```w3wp.exe``` не будет перезапущен, но настройки будут применены.  
Данный параметр не влияет на конфигурацию для ```Site```, т.е если изменить конфигурацию ```Site```, то новый процесс ```w3wp.exe``` **будет создан** параллельно текущему процессу.  
<u>Новый процесс ```w3wp.exe``` создается параллельно c прежнему процессу, только если параметр пула ```Disable Overlapped Recycle = FALSE```.</u>  
**Recommended value**: True.  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /recycling.disallowRotationOnConfigChange:true
```
* ```Regular Time Interval (minutes) [time]```  
Period of time (in minutes) after which an application pool will recycle. A value of 0 means the application pool does not recycle on a regular interval.  
**Recommended value**: 00:00:00.  
```powershell
$AppPool = 'app1'
appcmd set apppool $AppPool /recycling.periodicRestart.time:00:00:00
```

---

## [AppCmd.exe](https://docs.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe)

Check installed modules:  

```powershell
$AppPool = 'app1'
appcmd list config /section:globalModules
appcmd set apppool $AppPool /?
```

---

## Example of IIS setup  

Run a powershell script as Administartor:

```powershell
# IIS features can be installed via "Turn Windows features on or off"
dism /online /enable-feature /featurename:IIS-RequestMonitor # Turn Windows features on or off -> Internet Information Services -> World Wide Web Services -> Health and Diagnostics -> Request Monitor
dism /online /enable-feature /featurename:IIS-ApplicationInit # Turn Windows features on or off -> Internet Information Services -> World Wide Web Services -> Application Development Features -> Application Initialization

$Site = 'app1' # Site
$Site_ = 'app1/' # A slash required for some commands at the end of site name
$AppPool = 'app1' # Application pool

# *** STOP APPLICATION POOL AND SITE ***
appcmd stop site $Site
appcmd stop apppool $AppPool
# ######################################

$MaxConnections = 4096
$QueueLength = $MaxConnections + 1000
appcmd set apppool $AppPool /recycling.disallowRotationOnConfigChange:true
appcmd set apppool $AppPool /recycling.disallowOverlappingRotation:false
appcmd set app $Site_ /preloadEnabled:true

# Configure <applicationInitialization> for $Site in "applicationHost.config" file.
# Specify fake request when site/appPool is being initialized.
appcmd clear config $Site -section:system.webServer/applicationInitialization /commit:apphost
appcmd set config $Site -section:system.webServer/applicationInitialization /+"[initializationPage='/fake']" /skipManagedModules:"False" /doAppInitAfterRestart:"True" /commit:apphost
# #######################################

appcmd set apppool $AppPool /startMode:AlwaysRunning
appcmd set apppool $AppPool /recycling.periodicRestart.time:00:00:00
appcmd set apppool $AppPool /processModel.idleTimeout:00:00:00
appcmd set apppool $AppPool /processModel.idleTimeoutAction:Suspend

appcmd set site $Site /limits.maxConnections:$MaxConnections
appcmd set apppool $AppPool /queueLength:$QueueLength
appcmd set apppool $AppPool /failure.rapidFailProtection:true
appcmd set apppool $AppPool /failure.loadBalancerCapabilities:HttpLevel
appcmd set apppool $AppPool /processModel.shutdownTimeLimit:00:01:00
appcmd set apppool $AppPool /processModel.pingInterval:00:01:00
appcmd set apppool $AppPool /processModel.pingResponseTime:00:01:30
appcmd set apppool $AppPool /processModel.pingingEnabled:false

# *** START APPLICATION POOL AND SITE ***
appcmd start site $Site
appcmd start apppool $AppPool
# #######################################
```

---

# IIS and HttpClient

**Remarks**:  
  * Так как в реализации TCP-протокола используются таймеры, то таймауты, упомянутые ниже по тексту, могут быть немного отличаться, чем фактически задаваемые значения в коде.
  * Статусы сокетов можно отследить через утилиты [TCPview](https://docs.microsoft.com/en-us/sysinternals/downloads/tcpview) и [netstat](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/netstat): ```netstat -nob | select-string -pattern "8080"```.  

## IIS and HttpClient

1) Если после выполнения запроса к IIS клиент вызывает ```HttpClient.Dispose()``` (таким образом клиент явно инициирует закрытие TCP-соединения) и клиентское приложение продолжает работать или завершается, то сокет на стороне клиента переходит в статус TIME_WAIT и ресурсы освобождаются только через TcpTimedWaitDelay. На стороне же IIS сокет сразу закрывается и ресурсы освобождаются.
2) Если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение завершает работу, т.е. инициирует закрытие TCP-соединения, то сокеты на стороне клиента и IIS закрываются сразу же и освобождают ресурсы.
3) ```HttpClient``` наследуется от ```HttpMessageInvoker```, который, по умолчанию, инциализируется ```HttpMessageInvoker(new HttpClientHandler(), disposeHandler: true)```. ```HttpClientHandler``` содержит поле ```private SocketsHttpHandler _underlyingHandler```. Свойство ```SocketsHttpHandler.PooledConnectionIdleTimeout``` определяет как долго соединение может быть неактивным и находиться в пуле (по умолчанию, 1 мин).  
В IIS есть настройка ```IIS -> Advanced settings -> Limits -> Connection Time-out (seconds))``` (Period of time (in seconds) a connection can remain inactive before being disconnected).  

* Если ```Connection Time-out``` < ```SocketsHttpHandler.PooledConnectionIdleTimeout```, то если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение продолжает работу, то TCP-соединения остается открытым в течение ```Connection Time-out```. По истечении данного периода времени IIS инициирует закрытие соединения, сокеты на стороне клиента и IIS закрываются и ресурсы освобождаются.  
* Если же ```Connection Time-out``` > ```SocketsHttpHandler.PooledConnectionIdleTimeout```, то если после выполнения запроса к IIS <u>не вызывается</u> ```HttpClient.Dispose()``` и клиентское приложение продолжает работать, то клиент инициирует закрытие TCP-соединения через период времени равный ```SocketsHttpHandler.PooledConnectionIdleTimeout```. Сокет на стороне клиента переходит в статус TIME_WAIT и ресурсы освобождаются только через TcpTimedWaitDelay. На стороне же IIS сокет сразу закрывается и ресурсы освобождаются.

4) Если запрос к IIS не успел выполниться за ```HttpClient.Timeout```, то возникает исключение ```TaskCanceledException``` и клиентом инициируется закрытие TCP-соединения, на клиенте сокет переходит в статус FIN_WAIT_2, на стороне IIS - в CLOSE_WAIT, оба сокета сразу же закрываются. По непонятной причине параметры TcpTimedWaitDelay и TcpFinWait2Delay, задаваемые в реестре, не учитываются.  

5) В IIS есть настройка ```IIS -> Advanced settings -> Limits -> Maximum Concurrent Connections``` (Maximum number of concurrent connections permitted by HTTP.sys. Connections that exceed this limit receive a "Service Unavaliable" response (by default, an HTTP 503 error)).  
Например, если выставить ```Maximum Concurrent Connections = 1``` и послать к IIS одновременно два запроса, то один из них завершится с кодом ответа 503. Для этого запроса IIS инициирует сразу же закрытие TCP-соединения и сокет переходит в статус TIME_WAIT и ресурсы освобождаются только через определенное время. На стороне клиента сокет закрывается сразу же и ресурсы освобождаются.  
Когда второй запрос завершится, то поведение будет как пункте 3.

---

# Links
[IIS monitoring and optimization](https://www.leansentry.com/guide?preview=true)
[IIS thread pool (Expert guide)](https://www.leansentry.com/guide/iis-aspnet-hangs/iis-thread-pool)  
[Runtime configuration options for threading](https://docs.microsoft.com/en-us/dotnet/core/runtime-config/threading)  
[IIS maximum number of connections and queue lengths](https://topic.alibabacloud.com/a/iis-maximum-number-of-connections-and-queue-lengths_8_8_31091278.html)  
[Modifying the Queue Length for Exchange App Pools in IIS](https://technet440.rssing.com/chan-6827930/article14521.html)  
[Getting Started with AppCmd.exe](https://docs.microsoft.com/en-us/iis/get-started/getting-started-with-iis/getting-started-with-appcmdexe)  
[Introduction to ApplicationHost.config](https://docs.microsoft.com/en-us/iis/get-started/planning-your-iis-architecture/introduction-to-applicationhostconfig)  
[Auto Application Inialization (Preload) on IIS](https://abhimantiwari.github.io/blog/Application-Initialization/)  
[Application Initialization \<applicationInitialization\>](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/applicationinitialization/)  
[IIS 8.0 Application Initialization](https://docs.microsoft.com/en-us/iis/get-started/whats-new-in-iis-8/iis-80-application-initialization)  
[Use IIS Application Initialization for keeping ASP.NET Apps alive](https://weblog.west-wind.com/posts/2013/oct/02/use-iis-application-initialization-for-keeping-aspnet-apps-alive)  
[Recycling Settings for an Application Pool \<recycling\>](https://docs.microsoft.com/en-us/iis/configuration/system.applicationhost/applicationpools/add/recycling/)  
[IHostedService StopAsync and OnStopping/OnStopped events not called with IIS preload enabled](https://github.com/dotnet/aspnetcore/issues/28089)  
[Installing IIS 8.5 on Windows Server 2012 R2](https://docs.microsoft.com/en-us/iis/install/installing-iis-85/installing-iis-85-on-windows-server-2012-r2)  
[Application Pool Identities](https://docs.microsoft.com/en-us/iis/manage/configuring-security/application-pool-identities)  
[New in IIS 7 - App Pool Isolation](http://adopenstatic.com/cs/blogs/ken/archive/2008/01/29/15759.aspx)  
[HTTP response 503 Service Unavailable from IIS: one common generic cause](https://thewindowsupdate.com/2020/09/28/http-response-503-service-unavailable-from-iis-one-common-generic-cause/)  
