There are three functions capable of adding records to ADIDNS:  

1. New-ADIDNSNode - This function grabs the current SOA serial number, generates a valid dnsRecord value, and adds a dnsNode through LDAP. This function can only be used if a node with a matching name does not already exist.  

* Add a wildcard record to a ADIDNS zone and tombstones the node.  
`New-ADIDNSNode -Node * -Tombstone`  

2. Enable-ADIDNSNode - This function turns a tombstoned node back into a valid DNS record. The node will be updated with a valid dnsRecord value containing the proper SOA serial number.

* Enable a wildcard record.  
`Enable-ADIDNSNode -Node *` 

3. Set-ADIDNSNodeAttribute - This function, in combination with New-DNSRecordArray, can create a valid DNS record from an existing node. The dnsRecord attribute value can either be overwritten or, in the case of multi-record nodes, appended.

* Append a dnsRecord attribute value for an A record.  
`Set-ADIDNSNodeAttribute -Node test -DNSRecord (New-DNSRecordArray -DNSData 182.168.0.10) -Append` 