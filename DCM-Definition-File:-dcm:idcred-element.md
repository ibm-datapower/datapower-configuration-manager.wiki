# DCM Definition File: dcm:idcred element

The `<dcm:idcred>` element defines a single Crypto Identity Credential object:
    
    <dcm:idcred name="...">
      <dcm:key .../>
      <dcm:certificate .../>
    </dcm:idcred>

See [DCM Definitions: dcm:key](https://github.com/ibm-datapower/datapower-configuration-manager/wiki/DCM-Definition-File:-dcm:key-element) and
[DCM Definitions: dcm:certificate](https://github.com/ibm-datapower/datapower-configuration-manager/wiki/DCM-Definition-File:-dcm:certificate-element) 
for the details of the`<dcm:key>` and `<dcm:certificate>` elements.
    
Child Elements:
  
    <dcm:key> - exactly one
    <dcm:certficate> - exactly one
  

Required Attributes:

    name - name of the idcred object

