## Get status of service for a number of servers

* Login to any server. In this case, store RS <br/>
`Get-Service -Computername (Get-Content -path “c:\serverlist.txt”) -Name "NCRDataPump Service" | Select-Object MachineName,Name,Displayname,Status | Sort-Object Status`

## Set service status

* Login to ny server. In this case, store RS <br/>
`Get-Content C:\Serverlist.txt | ForEach-Object { Start-Service -InputObject $(Get-Service -Computer $_ -Name "NCRDataPump Service") }`

