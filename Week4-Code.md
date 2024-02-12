#Powershell script to resolve a subnets dns

#Parameters 
`param ($network, $server)`

#Range of IPs to resolve
`$range = 1..254`

#Loops through network resolving each IP using the specified DNS server
`$(foreach ($i in $range)`
`{`
`$ip = ("{0}.{1}" -F $network,$i)`

`Resolve-DnsName -DnsOnly $ip -Server $server -ErrorAction Ignore | Select Name, Namehost`

`})`