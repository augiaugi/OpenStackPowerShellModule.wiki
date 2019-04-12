- Pipline get Port from Server is not working because relation data "addresses" is custom object and has no id
   
    Example: Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde | Get-OSPort
    Workaround: Get-OSPort -Server (Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde)

- inteligent Pipline support (in progress)
	
    Example: Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde | Get-OSSecurityGroup

- mount volume is not working (Add-OSServerVolumeAttachment)
    
   see also Mount-OSVolume https://github.com/augiaugi/OpenStackPowerShellModule/commit/9b9890ad981fe6781d8a9fd96561ecc967016cf6