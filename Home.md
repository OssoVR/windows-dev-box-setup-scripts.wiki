Welcome to the windows-dev-box-setup-scripts wiki!

To get up and running on a new machine:

Install C4B (replace `chocoserver` with the Osso choco server URL):

```
$downloader = New-Object -TypeName System.Net.WebClient
Invoke-Expression ($downloader.DownloadString('https://chocoserver:8443/repository/choco-install/ClientSetup.ps1'))
```

Install boxstarter:

```
choco install boxstarter -y
```

Start the boxstarter shell:

```
boxstartershell
```

Run the script ($cred is the admin password for the machine to handle reboots):

```
Install-BoxstarterPackage -PackageName https://raw.githubusercontent.com/OssoVR/windows-dev-box-setup-scripts/master/dev_osso_prog.ps1 -DisableReboots -Credential $cred
```