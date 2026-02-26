If running imageQC automation from codeline with tolerance limits set for the resulting values (Limits and Plot template), violated limits can be set to be appended to a text file holding these warnings. The path to the warning file is specified for each automation templates, but can be the same warning file for more than one template.

Example from warnings.txt:<br>
`Template HGSD_VERIF`<br>
`11.11.2025:`<br>
`WARNING: SNI max_Img2 0.104 higher than set maximum 0.1`<br>
`Template INTEVO_VERIF`<br>
`26.11.2025:`<br>
`WARNING: DU_UFOV %_Img1 4.037 higher than set maximum 3.8`<br>

To get an email when this warning file is appended (changes) you may use Power Automate (if the file is on Sharepoint).

* Make sure the warning file is located in a Document library of your team (in Sharepoint)
* Open your Power Automate app from M365 app laucher / waffle menu.
* Go to _My flows_ and create a _New flow_, type _Automated cloud flow_
* Add the Sharepoint trigger "When a file is created or modified (properties only)" and the "Send an email (V2)" action.
* Select the trigger box and in tab Parameters:
    * Site Address - select the Team for the file
    * Library Name - select the Document library (the only selectable option)
    * Press the _Show all_ button in _Advanced parameters_ and select the folder in which the warning file is found.
* Select the tab Settings (of the trigger properties)
    * Add Trigger conditions and fill in `@equals(coalesce(triggerBody()?['{FilenameWithExtension}'], triggerBody()?['FileLeafRef']), 'warnings.txt'`
    * Make sure your actual filename is used at the end of the code above.
* Select the email-action box and in Parameters fill in email address, subject and body. 
    * You may use dynamic parameters in subject and body. E.g. the filename = `triggerbody()?['{ContentType}'/Name']` and link = `triggerbody()?['{Link}']`
* Save the flow and test it by changing the content of the file.

