TeamHub archive image parts
Upload/download all 9 files, photo-01.png through photo-09.png, without image optimization. Each is a valid PNG with one binary ZIP segment appended after the PNG IEND chunk. The preview is artwork; the appended bytes contain the archive.

Restore on Windows: put all files in one folder and run in PowerShell:
  powershell -ExecutionPolicy Bypass -File .\restore-teamhub.ps1
This creates teamhub.zip. Password: 55555555.

Download original files from GitHub (Raw/Download). Image hosting or optimization may strip appended bytes.