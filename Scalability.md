# Scalability

_The plug-in is intended to allow scaling the server to larger number of clients. It performs the synchronization of changes to the ECA model between the servers._

## Dependecies

### Plugin Dependencies
* *KIARA* : _KIARA is used to communicate between servers_

## Additional Notes

This plug-in will be deprecated in the next release as it does not scale with the growth of the world well. Instead [[ServerSync]] plug-in will be introduced, which will add support for the domain-of-reponsibility (DoR) and domain-of-interest (DoI) concepts and perform low-level update synchronization. Other plug-ins use ServerSync to change DoR and DoI to balance the load.