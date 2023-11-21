# Steps

In order to create dependent variables, we must select and create program rule variables. These program rule variables can then be used to create program rules. 

Maintenance -> Program

#Program Rule Variable
1) Click the plus button under the program rule variable tab to create a new program rule variable
2) Select the program for/from which the variable for the condition of the rule will be selected (Eg. National Substance-Related Acute Toxicity Death)
3) Set a name for the variable (Eg. Race-Other Checkbox)
4) Select a source type - Usually for our database, this will be "Data element in current event" which refers to the current case
5) Select the data element this program variable refers to (eg. Race- Other, specify)
6) Save

# Program Rule
1) Click the plus button under the program rule  tab to create a new program rule
You can see the various steps of program rule creation in a bar at the top. 
**Complete "1 Enter program rule details"**
2) Select the program for which the program rule will be created (Eg. National Substance-Related Acute Toxicity Death)
3) Enter Trigger rule only for program stage : Leave this blank if you want the rule to apply between stages/sections of the program. If it only applies to one stage/section, select the stage name (Eg. Sociodemographic and risk factors)
4) Name: Provide a name for the rule that is self explanatory of the action the program rule performs (eg. Show race spec textbox if other race select)
5) Add a detailed description of the function (Eg. "This function will hid the race specified textbox if the variable "Race-other" is not selected. Once the variable "Race-other" is selected, the race specified text box will appear allowing user to fill in race if it is different from those listed." )
**Click on the next section in the bar at the top: "2 Enter program rule expression**
6)In the open text box, add the condition that must be met for the rule to apply using the DHIS2 program rule operators( Eg. "!#{Race Other checkbox}" is the condition specifying that if "Race other checkbox is not checked")
7) Ensure that the section below the open textbox is green, indicating that the program rule condition is written in the correct format
**Click on the next section in the bar at the top: "3 Define program rule actions**
8)Click on the plus sign to add an action
9) Select the action to perform (Eg. "Hide field")
10) Select the data element to hide form the data elements list (Eg. "Race specified")
11) Select the tracked entitiy attribute to hide (Eg. Leave blank in this case as we do not want to hide any attributes)
12) Click Commit to apply the action
13) Press Save

# Test Program Rule
Tacker Capture -> (In the left Bar) Click Registration and Data Entry ->  (In the left bar) Click SRHD -> SpecialStudies -> Canada -> Select a Province
1) One a PROVINCE is selected, in the dropdown menu at the top, select the correct program (Eg. National Substance-Related Acute Toxicity Death)
2) Click "Register"
3) Fill out the form that appears with the case information (Can leave blank when testing features) and press "Save and continue"
4) Under the tabular data entry tab, find the stage/section to which your rule was applied and try it out (Eg. Under sociodemographic and risk factors -> Race, select "Other". An open text box should Appear for "Race Specified").
5) Add information to this dialog box
6) If "Race other" was accidentally checked off and information entered into the open text box, unchecking the checkbox should give you a warning stating that "the contents of the dialog box will be cleared by your last action". Click "Ok" - This should clear and hide the text box and uncheck the condition option. 

7) Ensure any follow-up rules are still working (Eg. in the same stage, scroll down to Indigenous status and select "First Nations" from the dropdown menu. This should automatically show another dropdown box below the Indigenous Status Variable titled "First Nations Status". If this box does not appear, refresh the page. Make sure you also check the race variable to see that the dialog box is still hidden if Race-other is not checked off after refreshing. 


