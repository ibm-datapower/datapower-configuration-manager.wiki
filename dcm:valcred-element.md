# DCM Definition File: dcm:valcred element

The `<dcm:valcred>` element defines a single Crypto Validation Credential object:
  
    <dcm:valcred name="...">
      <dcm:certificate .../>
      ...
    </dcm:valcred>
  
See [DCM Definitions: dcm:certificate](https://github.com/ibm-datapower/datapower-configuration-manager/wiki/DCM-Definition-File:-dcm:certificate-element) 
for the details of the`<dcm:certificate>` element.
  
Child Elements:
  
    <dcm:certificate> - 0-N
  
Required Attributes:
  
    name - name of the valcred object
  
