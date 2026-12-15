# Attack simulation

Run inside the Windows lab VM only. Take a snapshot first.

## Quick manual tests (admin prompt)
```powershell
powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA          # runs "whoami"
net user labtest "Tmp-Passw0rd!42" /add
schtasks /create /tn LabTask /tr calc.exe /sc daily /st 12:00
```
Cleanup:
```powershell
net user labtest /delete
schtasks /delete /tn LabTask /f
```

## Atomic Red Team
```powershell
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
Install-AtomicRedTeam -getAtomics
Invoke-AtomicTest T1059.001 -ShowDetailsBrief
```
Defender may block some tests. Record that as a result too.
