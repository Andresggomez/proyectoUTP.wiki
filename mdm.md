# Ámbito de usuario de MDM

## URL de Términos de uso de MDM
https://portal.manage.microsoft.com/TermsofUse.aspx
## Dirección URL de descubrimiento de MDM
https://enrollment.manage.microsoft.com/enrollmentserver/discovery.svc
## Dirección URL de cumplimiento de MDM
https://portal.manage.microsoft.com/?portalAction=Compliance

# Ámbito de usuario de MAM

## URL de detección de MAM
https://wip.mam.manage.microsoft.com/Enroll

## Conexión del dispositivo basado en Windows 10 para que funcione mediante un vínculo profundo

ms-device-enrollment:?mode=mdm&username=@apostar.com.co&servername=https://apostar.com.co&ownership=3

***

## Opción 3. PowerShell El dispositivo comenzará a inscribirse en MDM/Intune/Endpoint Manager.

```
$registryPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\MDM"
New-Item -Path $registryPath
$Name = "AutoEnrollMDM"
$Name2 = "UseAADCredentialType"
$value = "1"
new-ItemProperty -Path $registryPath -Name $name -Value $value -PropertyType DWORD -Force | Out-Null
new-ItemProperty -Path $registryPath -Name $name2 -Value $value -PropertyType DWORD -Force | Out-Null
gpupdate /force
```
