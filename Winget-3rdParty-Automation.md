Welcome to the Winget-3rdParty-Automation wiki!

-  First of all. This is my first Wikipage and this solution was just build for my own needs. I already know that this solution can get better, but as for now on, this is the solution v1.0 :-)

-  The idea about this project started with me wanting to get rid of WSUS and all these manual actions to patch 3rd party products in our enviroment. And to KILL WSUS!! ;-)

_________________________________________________________________________________________________________________________________________________________

The solution is build in Microsoft Endpoint Configuration Manager, and we have used Configuration Items and Configuration Baselines to push out these updates.

By using a Discovery Script for each 3rd party product, that you need to support. By that you can check if the endpoint/client is compliant or not with the version you wants to roll out. Remeber to edit $CurrectVersion each time you wants to push a newer version of the product out.

If a older version of the product is installed, then the Remidiation script will kick in!
First the remediation script will install winget from a local Distribution Point, and afterwards it will check if the 3rd party product is installed or not. If NO then it will begin to intall the product from scratch.

If the product is installed, then it will check if the product is on correct version or not. If not, then it will upgrade the product to the desired version.

_________________________________________________________________________________________________________________________________________________________

If you have any questions regards this solution, please feel free to contact me on Twitter @MDaugaard_DK

Have a awesome day! 


