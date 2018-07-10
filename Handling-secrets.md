### Create a self-signed certificate
```powershell
$subject='myapp-nonprod'
$pfxFilePath="c:\$subject.pfx"
$cerFilePath="c:\$subject.cer"
$securePassword = ConvertTo-SecureString -String "p@ssw0rd123" -Force -AsPlainText
$cert=New-SelfSignedCertificate -CertStoreLocation Cert:\CurrentUser\My -Type DocumentEncryptionCert -KeyUsage DataEncipherment -Subject $subject -Provider 'Microsoft Enhanced Cryptographic Provider v1.0' -NotAfter (Get-Date).AddYears(30)
$cert | Export-PfxCertificate -FilePath $pfxFilePath -Password $securePassword | Out-Null
$cert | Export-Certificate -FilePath $cerFilePath | Out-Null
```

### Import Certificate in machine running the application
```powershell
Import-PfxCertificate -Password $securePassword -FilePath $pfxFilePath cert:\CurrentUser\My
```

### Define this function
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
    $Rsa = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPublicKey($PublicCert)
    $ByteArray = [System.Text.Encoding]::UTF8.GetBytes($ClearText)
    $EncryptedByteArray = $Rsa.Encrypt($ByteArray, [System.Security.Cryptography.RSAEncryptionPadding]::Pkcs1)
    $Base64String = [Convert]::ToBase64String($EncryptedByteArray)
 
    Return $Base64String
}
```

### Encrypt a value
```powershell
Encrypt-Asymmetric -ClearText "CLEAR TEXT DATA" -PublicCertFilePath $cerFilePath
```

###  Decrypt a value
```csharp
        static string Decrypt(string cipherText)
        {
            X509Certificate2 certificate = null;
            using (var store = new X509Store(StoreName.My, StoreLocation.CurrentUser))
            {
                store.Open(OpenFlags.ReadOnly);
                foreach (var cert in store.Certificates)
                {
                    if (string.Equals("CN=myapp-nonprod", cert.Subject))
                    {
                        certificate = cert;
                        break;
                    }
                }
            }

            var cipherBytes = Convert.FromBase64String(cipherText);
            var rsa = certificate.GetRSAPrivateKey();
            var clearBytes = rsa.Decrypt(cipherBytes, RSAEncryptionPadding.Pkcs1);
            var clearText = Encoding.UTF8.GetString(clearBytes);
            return clearText;
        }
```
