Create a self-signed certificate
```powershell
$subject='myapp-nonprod'
$pfxFilePath="c:\$subject.pfx"
$cerFilePath="c:\$subject.cer"
$securePassword = ConvertTo-SecureString -String "p@ssw0rd123" -Force -AsPlainText
$cert=New-SelfSignedCertificate -CertStoreLocation Cert:\LocalMachine\My -Type DocumentEncryptionCert -KeyUsage DataEncipherment -Subject $subject -Provider 'Microsoft Enhanced Cryptographic Provider v1.0' -NotAfter (Get-Date).AddYears(30)
$cert | Export-PfxCertificate -FilePath $pfxFilePath -Password $securePassword | Out-Null
$cert | Export-Certificate -FilePath $cerFilePath | Out-Null
```

Define this function
```powershell
Function Encrypt-Asymmetric {
    [CmdletBinding()]
    [OutputType([System.String])]
    param(
        [Parameter(Position=0, Mandatory=$true)][ValidateNotNullOrEmpty()][System.String]
        $ClearText,
        [Parameter(Position=1, Mandatory=$true)][ValidateNotNullOrEmpty()][ValidateScript({Test-Path $_ -PathType Leaf})][System.String]
        $PublicCertFilePath
    )
    # Encrypts a string with a public key
    $PublicCert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2($PublicCertFilePath)
    $ByteArray = [System.Text.Encoding]::UTF8.GetBytes($ClearText)
    $EncryptedByteArray = $PublicCert.PublicKey.Key.Encrypt($ByteArray,$true)
    $Base64String = [Convert]::ToBase64String($EncryptedByteArray)
 
    Return $Base64String
}
```

Encrypt a value
```powershell
Encrypt-Asymmetric -ClearText "CLEAR TEXT DATA" -PublicCertFilePath $cerFilePath
```