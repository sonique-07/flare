# flare

cd $env:USERPROFILE\Desktop
curl.exe -L https://raw.githubusercontent.com/mandiant/flare-vm/main/install.ps1 -o install.ps1
Unblock-File .\install.ps1
Set-ExecutionPolicy Unrestricted -Force
.\install.ps1
