# Available Cmdlets as of 0.2.1-Alpha

This wiki makes available all list of Cmdlets

## General Utilities

- **Move-Trash** - Moves a file or directory to the Recycle Bin instead of erasing it off the system.
    ```powershell
    Move-Trash [-Path] <string> [[-List]] [<CommonParameters>]
    ```  

- **Compare-Hash** - Compares a file hash with a known signature and displays whether the signature was a match
    ```powershell
    Compare-Hash [-Hash] {SHA256 | SHA512 | MD5} [-Path] <string> [-Signature] <string> [<CommonParameters>]
    ```
## Alias Utilities

- **New-Byname** - Creates a new alias by running `New-Alias` internally, but writes the command to the `$PROFILE` to persist the alias information.
    ```powershell
    New-Byname [-Name] <string> [-Value] <string> [-Description <string>] [-Option {None | ReadOnly | Constant | Private | AllScope | Unspecified}] [-PassThru] [-WhatIf] [-Confirm] [-Scope {Global | Local | Private | Numbered scopes | Script}] [-Force] [<CommonParameters>]
    ```  

- **Set-Byname** - Sets a new alias by running `Set-Alias` internally, but writes the command to the `$PROFILE` to persist the alias information.
    ```powershell
    Set-Byname [-Name] <string> [-Value] <string> [-Description <string>] [-Option {None | ReadOnly | Constant | Private | AllScope | Unspecified}] [-PassThru] [-WhatIf] [-Confirm] [-Scope {Global | Local | Private | Numbered scopes | Script}] [-Force] [<CommonParameters>]
    ```  

- **Remove-Byname** - Removes a "Byname" by running `Remove-Alias` internally, but removes the byname from the `$PROFILE` to remove the persisted information.
    ```powershell
    Remove-Byname [-Name] <string> [-Scope {Global | Local | Private | Numbered scopes | Script}] [-Force] [<CommonParameters>]
    ```  
