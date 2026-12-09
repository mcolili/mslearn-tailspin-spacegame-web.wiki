There are three good options, from simplest to most flexible.

**1. Built-in export (fastest, exact copy)**
On the old laptop (admin PowerShell):
```powershell
# Export config (sites, app pools, bindings, settings)
& "$env:windir\system32\inetsrv\appcmd.exe" list site /config /xml > C:\iis-sites.xml
& "$env:windir\system32\inetsrv\appcmd.exe" list apppool /config /xml > C:\iis-apppools.xml
```
On the new laptop, after installing IIS:
```powershell
& "$env:windir\system32\inetsrv\appcmd.exe" add apppool /in < C:\iis-apppools.xml
& "$env:windir\system32\inetsrv\appcmd.exe" add site /in < C:\iis-sites.xml
```
Note that `<` redirection doesn't work in PowerShell. Use `cmd /c "appcmd add site /in < C:\iis-sites.xml"`.

**2. Back up the whole config (includes everything)**
```powershell
& "$env:windir\system32\inetsrv\appcmd.exe" add backup "MyBackup"
# Backup is in C:\Windows\System32\inetsrv\backup\MyBackup
```
Alternatively, copy `C:\Windows\System32\inetsrv\config\applicationHost.config` (plus the `administration.config` and `redirection.config` files if needed). Use `Export-IISConfiguration` for a portable export that includes encrypted keys.

**3. Generate a readable PS script (best for reproducibility)**
Run this on the old machine to generate `Restore-IIS.ps1`:
```powershell
Import-Module WebAdministration
$out = @('Import-Module WebAdministration')
Get-ChildItem IIS:\AppPools | % {
  $out += "New-WebAppPool -Name '$($_.Name)'"
  $out += "Set-ItemProperty IIS:\AppPools\'$($_.Name)' managedRuntimeVersion '$($_.managedRuntimeVersion)'"
  $out += "Set-ItemProperty IIS:\AppPools\'$($_.Name)' managedPipelineMode '$($_.managedPipelineMode)'"
}
Get-Website | % {
  $s = $_
  $b = $s.Bindings.Collection | select -First 1
  $info = $b.bindingInformation -split ':'
  $out += "New-Website -Name '$($s.Name)' -PhysicalPath '$($s.PhysicalPath)' -ApplicationPool '$($s.ApplicationPool)' -Port $($info[1]) -Force"
  # additional bindings
  $s.Bindings.Collection | select -Skip 1 | % {
    $i = $_.bindingInformation -split ':'
    $out += "New-WebBinding -Name '$($s.Name)' -Protocol $($_.protocol) -Port $($i[1]) -HostHeader '$($i[2])'"
  }
}
Get-WebApplication | % {
  $out += "New-WebApplication -Site '$($_.GetParentElement().Attributes['name'].Value)' -Name '$($_.Path.TrimStart('/'))' -PhysicalPath '$($_.PhysicalPath)' -ApplicationPool '$($_.applicationPool)'"
}
$out | Set-Content C:\Restore-IIS.ps1
```

**Don't forget:**
- Install IIS features first: `Install-WindowsFeature Web-Server` (Windows Server), or `Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole` on a client OS, plus the same modules (ASP.NET, URL Rewrite, etc.).
- Copy the website folders (`robocopy`).
- Re-import SSL certificates (PFX) and rebind them.
- Reinstall the .NET Hosting Bundle, URL Rewrite, and other extensions.
- Recreate app pool identities and folder permissions (`icacls`).
- Check environment variables, machine keys, and `web.config` files (these live in the site folders and are copied with them).

I'd suggest option 1 or 2 for an exact copy, with option 3 for documentation. Alternatively, Microsoft's Web Deploy (`msdeploy`) can sync a whole site, including its content and settings.

**Restoring from option 2 (appcmd backup)**

**Step 1: Copy the backup to the new laptop**

On the old laptop, the backup is a folder:
```
C:\Windows\System32\inetsrv\backup\MyBackup
```
Copy that folder to the new laptop, into the same `backup` directory. (Run PowerShell as admin.)

**Step 2: Install IIS first**

Install the same IIS features and extensions (ASP.NET, URL Rewrite, .NET Hosting Bundle) as the old machine. If a module is missing, a config that references it will fail to load.

**Step 3: Restore**
```powershell
& "$env:windir\system32\inetsrv\appcmd.exe" list backup
& "$env:windir\system32\inetsrv\appcmd.exe" restore backup "MyBackup"
iisreset
```

**Step 4: Fix what the backup doesn't include**

- **Website folders:** copy them to the same paths as on the old laptop, because the config points to the physical paths (e.g. `robocopy D:\Sites D:\Sites /E`). If the paths differ, update them in IIS Manager.
- **SSL certificates:** import the PFX files (`Import-PfxCertificate`), then re-select them in the HTTPS bindings.
- **App pool identities and permissions:** a custom account must exist on the new machine. Reapply folder permissions with `icacls`.
- **Machine keys and encrypted values:** these may fail to decrypt on a new machine. If they do, use `Export-IISConfiguration` with a password on the old machine. Alternatively, re-enter the secrets.

**Caveats:**
- The restore replaces the whole config (`applicationHost.config`), so run it on a fresh IIS install rather than one that already has sites you want to keep.
- The old and new machines should run the same or similar Windows/IIS versions. A major version difference can cause problems.
- If something breaks, you can go back to the default config with `appcmd restore backup` from a backup you made on the new machine first (`appcmd add backup "Original"`).