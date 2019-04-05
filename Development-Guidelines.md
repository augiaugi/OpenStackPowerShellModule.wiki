## Alias

        all Get Commands have alias (ID,Identity,<ObjectName, e.g. Flavor>)

    Parameter pass object

        Get-OSFlavor -Identity (Get-OSFlavor -ID w1-16384)

    Pipeline - describes basic pipline functionality

        Get-OSFlavor -ID "w1-16384", "w1-16384"
        "w1-16384", "w1-16384" | Get-OSFlavor

    Cross Object Pipline
        Get-OSServer -ID ce847820-4d6b-47f0-b0e5-486457fe1044 | Get-OSFlavor
        Get-OSServer | Select -First 1 | Get-OSFlavor

    inteligent Pipline

        allows not only one type of object beeing piped to a command
        
        e.g. not only pipe Get-OSGroup to Get-OSGroupMember
        Get-OSUser -ImputObject 8de3aad02306495d8683d9fc94479b07 | Get-OSGroupMember

