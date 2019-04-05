- Pipline get Port from Server is not working because relation data "addresses" is custom object and has no id
    Example: Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde | Get-OSPort
    Workaround: Get-OSPort -Server (Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde)

- inteligent Pipline support (in progress)
	Example: Get-OSServer -ID 7606ec9a-78d6-40ca-aee0-abf05c11edde | Get-OSSecurityGroup