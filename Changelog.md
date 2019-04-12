# Version 1.1
## Commands

* [Add] Add-OSPortAllowedAddressPair
* [Change] Add-OSServerVolumeAttachment
* [Add] Disable-OSImage
* [Add] Disconnect-OSAccount
* [Add] Enable-OSImage
* [Add] Get-OSAggregate
* [Add] Get-OSAvailabilityZone
* [Add] Get-OSEndpoint
* [Change] Get-OSFlavor
* [Change] Get-OSGroup
* [Change] Get-OSGroupMember
* [Add] Get-OSHypervisorStatistic
* [Add] Get-OSHypervisorUptime
* [Add] Get-OSLimit
* [Change] Get-OSObjectIdentifierer
* [Add] Get-OSPortAllowedAddressPair
* [Change] Get-OSProject
* [Add] Get-OSRegion
* [Change] Get-OSSecurityGroup
* [Add] Get-OSSecurityGroupRule
* [Add] Get-OSServerAction
* [Add] Get-OSServerDiagnostic
* [Add] Get-OSServerUsageAuditLog
* [Change] Get-OSServerVolumeAttachment
* [Add] Get-OSService
* [Add] Get-OSSubnet
* [Change] Invoke-OSApiRequest
* [Change] New-OSDomain
* [Add] New-OSEndpoint
* [Change] New-OSFlavor
* [Add] New-OSRegion
* [Change] New-OSServer
* [Add] New-OSVolume
* [Add] New-OSVolumeBackup
* [Add] New-OSVolumeSnapshot
* [Change] Remove-OSDomain
* [Add] Remove-OSEndpoint
* [Add] Remove-OSImage
* [Add] Remove-OSNetwork
* [Add] Remove-OSPortAllowedAddressPair
* [Add] Remove-OSRegion
* [Add] Remove-OSSecurityGroup
* [Add] Remove-OSSecurityGroupRule
* [Change] Remove-OSServerVolumeAttachment
* [Add] Remove-OSSubnet
* [Change] Restart-OSServer
* [Change] Set-OSPort
* [Change] Start-OSServer
* [Change] Stop-OSServer

# Version 1.0
## Commands
_initial commands_

* Add-OSGroupMember
* Add-OSServerInterface
* Add-OSServerVolumeAttachment
* Connect-OSAccount
* Get-OSAccount
* Get-OSDomain
* Get-OSFlavor
* Get-OSGroup
* Get-OSGroupMember
* Get-OSHypervisor
* Get-OSImage
* Get-OSNetwork
* Get-OSObjectIdentifierer (internal)
* Get-OSPort
* Get-OSProject
* Get-OSRole
* Get-OSSecurityGroup
* Get-OSServer
* Get-OSServerInterface
* Get-OSServerMetadata
* Get-OSServerVolumeAttachment
* Get-OSUser
* Get-OSVolume
* Get-OSVolumeBackup
* Get-OSVolumeMetadata
* Get-OSVolumeSnapshot
* Invoke-OSApiRequest (internal)
* New-OSDomain
* New-OSFlavor
* New-OSGroup
* New-OSProject
* New-OSRole
* New-OSServer
* New-OSServerMetadata
* New-OSUser
* New-OSVolumeMetadata
* Remove-OSDomain
* Remove-OSFlavor
* Remove-OSGroup
* Remove-OSGroupMember
* Remove-OSPort
* Remove-OSProject
* Remove-OSRole
* Remove-OSServer
* Remove-OSServerInterface
* Remove-OSServerMetadata
* Remove-OSServerVolumeAttachment
* Remove-OSUser
* Remove-OSVolume
* Remove-OSVolumeBackup
* Remove-OSVolumeMetadata
* Remove-OSVolumeSnapshot
* Resize-OSVolume
* Restart-OSServer
* Set-OSPort
* Set-OSServer
* Set-OSServerMetadata
* Set-OSVolumeMetadata
* Start-OSServer
* Stop-OSServer
* Write-OSLogging (internal)

# Get-ChangeLogReport

Function Get-StringHash([String] $String,$HashName = "MD5") 
{ 
$StringBuilder = New-Object System.Text.StringBuilder 
    [System.Security.Cryptography.HashAlgorithm]::Create($HashName).ComputeHash([System.Text.Encoding]::UTF8.GetBytes($String))|%{ 
    [Void]$StringBuilder.Append($_.ToString("x2")) 
    } 
    $StringBuilder.ToString() 
}

$Version1Path = 'C:\Users\PC\Desktop\OpenStackPowerShellModule-1.0'
$Version2Path = 'C:\Users\PC\Desktop\OpenStackPowerShellModule-1.1'

#region Version 1
cd $Version1Path
Remove-Module OpenStack
Import-Module .\OpenStack.psm1 -Force
$CommandsVersion1 = Get-Command -Module OpenStack | Select Name, @{Name='Hash'; Expression={Get-StringHash -String $_.Definition}}
#endregion

#region Version 1
cd $Version2Path
Remove-Module OpenStack
Import-Module .\OpenStack.psm1 -Force
$CommandsVersion2 = Get-Command -Module OpenStack | Select Name, @{Name='Hash'; Expression={Get-StringHash -String $_.Definition}}
#endregion

$CompareItems = Compare-Object -ReferenceObject $CommandsVersion1.Name -DifferenceObject $CommandsVersion2.Name -IncludeEqual

$Report = @()
foreach($CompareItem in $CompareItems)
{
    $Object = [PSCustomObject]@{
        Type = 'Unknown'
        Name = $CompareItem.InputObject
    }

    if($CompareItem.SideIndicator -eq '=>')
    {
        $Object.Type = 'Add'
    }
    elseif($CompareItem.SideIndicator -eq '<=')
    {
        $Object.Type = 'Remove'
    }
    elseif($CompareItem.SideIndicator -eq '==')
    {
        $CommandVersion1 = $CommandsVersion1 | ?{$_.Name -eq $CompareItem.InputObject} 
        $CommandVersion2 = $CommandsVersion2 | ?{$_.Name -eq $CompareItem.InputObject} 

        if($CommandVersion1.Hash -ne $CommandVersion2.Hash)
        {
            $Object.Type = 'Change'
        }
        else
        {
            $Object.Type = 'NoChange'
        }
    }

    $Report += $Object
}

$Report | ?{$_.Type -ne 'NoChange'} | sort Name | ft -AutoSize

$Report | ?{$_.Type -ne 'NoChange'} | sort Name | %{"[$($_.Type)] $($_.Name)"}