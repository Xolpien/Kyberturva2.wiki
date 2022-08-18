# Hallinta ja Suojautuminen

## Virtuaaliympäristö
Käynnistystiedosto luodaan komennolla `COPY CON AUTOEXEC.BAT`

Käyttäjien lisääminen Csv-tiedostoon tehdään seuraavasti:

```powershell
$credentials = Get-credentials
$File = C:\Users\xolpien\documents\käyttäjät.csv
New-Aduser
```

| Asetus | Arvo |
|---|---|
Asennushakemisto | C:\ProgramFiles
