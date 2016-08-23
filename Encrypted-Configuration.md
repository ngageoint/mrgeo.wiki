# Property Encrytpion
Some mrgeo configuration settings (i.e. passwords) should be encrypted to protect the accounts used to access external services.  To facilitate this, MrGeo supports decrypting settings encrypted with a master password.  MrGeo looks for a system property mrgeo.encryption.masterPassword for the master password to decrypt settings.  To get an encrypted value to use for a setting, users should use the encrypt.sh script in the scripts directory.  The script should be called as follows:
```
encrypt.sh input=[property value to encrypt] password=[mrgeo encryption master password]
```
The MrGeo master password should match the one configured through the mrgeo.encryption.masterPassword system property when running MrGeo.  The resulting encrypted strings should be put in the properties file enclosed by "ENC()".  This allows MrGeo to identify encrypted property values. 