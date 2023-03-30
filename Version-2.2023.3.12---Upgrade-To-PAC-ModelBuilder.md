This is the largest single change ever made in the history of the Early Bound Generator (EBG).  This page will call out the key differences, as well as things to consider when making this upgrade.  For simplicity, on this page, EBG-v1 will refer to any Early Bound Generator version pervious to 2.2023.3.12, which was dependent on the [CrmSvcUtil.exe](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/org-service/generate-early-bound-classes), and EBG-v2 will refer to any Early Bound Generator version 2.2023.3.12 or older, which is dependent on the PAC Model Builder.  Also the XrmToolBox will be abbreviated XTB.

# Differences
1. Single Generation
   1. EBG-v1 required shelling out to the command line for each type of class to be generated (so 3 times if generating Actions, Entities, OptionSets).  EBG-v2 only allows a single call, and therefore the individual buttons have gone away.
2. ProcessModelInvoker 
   1. EBG-v2 makes use of the Microsoft.PowerPlatform.Dataverse.ModelBuilderLib.ProcessModelInvoker to invoke the generation of files.  This accepts an IOrganizationService which means that if the XTB can connect to the organization, the code generation will work.  EBG-v2 had to attempt to recreate the command line parameters and was not very good with some of the more unusual authentication strings ( like MFA), and would pop open a box for credentials if it failed to generate a valid connection string.
2. Action --> Message
   1. Microsoft switched to using "Message" rather than "Action", so it would be applicable to both custom actions, and APIs.  EBG-v2 has adopted this as well and updated references from "Action" to "Message" as well
  

# Items To Consider
1. Running via Command Line
   1. The EBG was always designed to allow users to run via the XrmToolBox, of via a command line.  This was accomplished by using the  and output
Although the XrmToolBox works with both on-prem and on-line Dataverse, the PAC CLI only works with on-online.  This means if 