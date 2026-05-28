# Hvis der er problemer med Docker og skrivebeskyttelse, prøv evt. dette script (skal køres som admin):


```
$regPath = "HKLM:\SYSTEM\CurrentControlSet\Policies\Microsoft\FVE"
$valueNameRD = "RDVDenyWriteAccess"
$valueNameFD = "FDVDenyWriteAccess"

# Opret stien hvis den ikke findes
if (-not (Test-Path $regPath)) {
    New-Item -Path $regPath -Force | Out-Null
}

# Sæt RDVDenyWriteAccess værdien til 0 (DWORD)
New-ItemProperty -Path $regPath -Name $valueNameRD -Value 0 -PropertyType DWORD -Force | Out-Null
Write-Host "Registry value '$valueNameRD' is now set to 0."

# Sæt FDVDenyWriteAccess værdien til 0 (DWORD)
New-ItemProperty -Path $regPath -Name $valueNameFD -Value 0 -PropertyType DWORD -Force | Out-Null
Write-Host "Registry value '$valueNameFD' is now set to 0."
```