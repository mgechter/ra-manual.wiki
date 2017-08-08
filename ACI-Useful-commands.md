# Useful commands
* Connecting to ACI-b
```
ssh psuid@aci-b.aci.ics.psu.edu
```
* Transfering files between local computer and ACI
```
scp -r <pathto/localfile> <YOUR-PSU-ID>@aci-b.aci.ics.psu.edu:</destination/path/>
```
or

```
scp -r <YOUR-PSU-ID>@aci-b.aci.ics.psu.edu:<pathto/acifile> </localdestination/path/>
```
* List available modules
```
module spider
```