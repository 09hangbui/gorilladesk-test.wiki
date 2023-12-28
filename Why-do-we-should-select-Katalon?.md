I.	Why do we should select Katalon?
-	First of all it is a Freeware. Freely available to the testing community
-	Easy installation, Configuration is not at all a challenge
-	Built-in project templates
-	Record & Playback feature
-	Limited coding skill required
-	Built-in object repository,object identification
-	Fully supports Web, Android, iOS and API testing
-	Database Testing can be done (Coding skill required)
-	Supports Java/Groovy languages
-	Supports Data-driven Testing
-	Experienced programmers can create and execute sophisticated test scripts.
-	Can be executed in Chrome, Firefox, IE, Headless Browsers..
-	Can be integrated with GIT, JIRA, Jenkins, qTest, Teamcity, Kobiton, Slack
-	Detailed Reporting Structure
-	Katalon Community Support for questions and updates
-	Detailed documentation & user manual

II.	Download Katalon studio
1.	Signup account to download Katalon Studio: https://www.katalon.com/
2.	After download Katalon file, please attach file to new folder 
3.	Very easy to launch Katalon Studio. On folder attached, double click on katalon.exe to start
4.	After launching Katalon Studio, provide your registered username and password to activate your Katalon Studio. The username and password are the same as the ones you created when registering and downloading Katalon Studio from https://www.katalon.com/
5.	On GUI of Katalon Studio. Ready create a new project for auto test

III.	Integration with GIT
1.	Need has an account on GIT. Then login to GIT to create a project for auto test
2.	Open Katalon Studio and click to Window\Katalon Studio preference\Git. Checked on Enable Git Integration and click Apply Ok
3.	After Enable Git on Katalon. We can clone project from Git and enter link Git get from “Clone or download” on Github site of project auto test that we created on step 2. Then countine enter user, password that login to Gitbub to connected to Github and clone project on Git to Katalon
4.	After Enable Git on Katalon. We also can commit project that we created on Katalon to Git. Click on GIT icon on Katalon and select commit. Then move files want push to GIT then click Commit and push to account GIT and project on GIT that we connected on step 3
IV.	Integration with JIRA
A.	Configuration
1.	You need to enable JIRA Integration in order to submit issues to JIRA. This setting is available at Project > Settings > Integration > JIRA.
2.	Select Enable integration option. The settings will be available for configuration.
3.	Specify information regarding your JIRA Server and login credential then click Connectbutton.
4.	After successfully authenticating with JIRA, all relevant JIRA Projects and Issue Types will be retrieved and displayed under Submit Options. You can specify the default project and issue type for submission here.
5.	Click OK button to complete the JIRA Integration setup.
B.	Submit issue to JIRA.
1.	Open a test execution in Reports that you want to review for issues. In Test Cases Table, a dedicated column for JIRA Integration will be enabled.
2.	Click on the bug icon to display the list of related JIRA issues for the selected Test Case.
3.	Select submit option under the Add command.
4.	In case of creating new JIRA Issue (or Sub-task), a JIRA native submission form will be displayed. Following is an example of creating new JIRA Issue:
5.	Based on your preferences in [JIRA Integration settings](https://docs.katalon.com/display/KD/JIRA+Integration#JIRAIntegration-Configuration), the Summary, Screenshots and Logswill be populated and attached accordingly. Once done, click on the Create button at bottom of the form.
6.	Created JIRA Issue will have its ID recorded in the Linked JIRA issues list so that you can quickly navigate there from Katalon Studio.
