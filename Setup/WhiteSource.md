Documentation used:
- https://unit4.sharepoint.com/sites/unit4rd/Process/globalquality/globalproductstandards/SitePages/WhiteSource-onboarding.aspx#a.-policies


Once we had our pipeline created, "Build Validation" must be enabled as a prerequisite. To do this:
1. In Azure DevOps, navigate to Repos/Branches.
2. Click on the three dots for the dev branch.
3. Select Branch policies.
4. Search "Build Validation" and click the add button.
5. Fill the fields as the link above recommend.

![adding_BuildValidation_policy.png](/.attachments/adding_BuildValidation_policy-d383ce28-4dcf-4eff-bb7f-6a3ae09d6e04.png)


The next prerequisite is to create a Variable group for WhiteSource in case it doesn't exist yet, and grant Admin privileges to RDTeamQualityTools@unit4.com. To do this:
1. In Azure DevOps, navigate to Pipelines/Library.
2. If the WhiteSource Variable group doesn't exist, click on add Variable group (variables were added later by Francisco José Sastre Carmona, one of the experts working in with those Quality tools).

![adding_variable_group_for_WhiteSource.png](/.attachments/adding_variable_group_for_WhiteSource-72386728-0ef1-4e22-b4d2-76accea2a7d8.png)

3. In the Security section, click on add user to grant Admin privileges to RDTeamQualityTools@unit4.com.

![admin_privileges_to_TeamQualityTools.png](/.attachments/admin_privileges_to_TeamQualityTools-c162700e-5029-4b74-a900-f1edf6e9df32.png)


4. The last step is to use the template whitesourceScanSteps.yml from U4ERP.TestAutomation repo. For that, we add a reference to the repo and a task calling that template.

![adding_repository_TestAutomation.png](/.attachments/adding_repository_TestAutomation-0aab85a9-129c-4560-9284-b3962986dddd.png)

![adding_variables.png](/.attachments/adding_variables-46ed951f-99f5-4758-adfa-8fe5c5bea202.png)

![call_to_the_template.png](/.attachments/call_to_the_template-0fa5543f-6146-4ec7-a9a9-8b7f1ccba016.png)