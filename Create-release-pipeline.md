GOALS: We want to deploy our build artifact and to do so we will need a server that will run that build artifact (WAR file) and host if for us.

First step: create a new release pipeline and then select "Deploy Azure App Service":
<img width="1001" alt="Screenshot 2025-07-09 at 11 03 40 AM" src="https://github.com/user-attachments/assets/e0708909-6ffe-4a9c-bbad-48f399f2a2ba" />

Go to the Azure portal and click create a resource:

<img width="1101" alt="Screenshot 2025-07-08 at 9 42 50 PM" src="https://github.com/user-attachments/assets/1fb940ae-b285-43ec-9ff4-63e97f73d734" />

Select Web App:

<img width="884" alt="Screenshot 2025-07-08 at 9 43 02 PM" src="https://github.com/user-attachments/assets/e9088a85-5885-4d78-9700-f59664ea6871" />


<img width="794" alt="Screenshot 2025-07-08 at 9 45 56 PM" src="https://github.com/user-attachments/assets/680deac8-3660-4ded-83ed-513b5e18e0f2" />

Select Java 8 -> Tomcat 9 -> East US2... leave Linux as the default
<img width="769" alt="Screenshot 2025-07-08 at 9 48 01 PM" src="https://github.com/user-attachments/assets/e3ca322d-f64b-425a-b147-ed18ff1bf82d" />


Also select the Free Pricing Plan in the dropdown then click Review and create, and then create again on the next page:

<img width="771" alt="Screenshot 2025-07-08 at 9 49 22 PM" src="https://github.com/user-attachments/assets/ab6d9801-1ad0-4b80-a034-ff79e538886b" />

You should then see this indicating that the Web App is being prepared - should only take a minute:

<img width="1234" alt="Screenshot 2025-07-08 at 9 50 35 PM" src="https://github.com/user-attachments/assets/f7553ee8-32fe-4103-a60d-6cf45fe1a236" />

Click on Go to Resource:


<img width="1085" alt="Screenshot 2025-07-08 at 9 58 53 PM" src="https://github.com/user-attachments/assets/16b241b7-7efd-4ea6-9fc5-5e452c42bba2" />

Then click on default domain URL here:

<img width="1342" alt="Screenshot 2025-07-08 at 9 59 19 PM" src="https://github.com/user-attachments/assets/9ceb4ef3-35ec-413c-b920-02ccb7734cdc" />


Then that should take you to this page (might take a minute to load):
<img width="1245" alt="Screenshot 2025-07-08 at 9 59 34 PM" src="https://github.com/user-attachments/assets/82f36e80-c063-4aaa-8e78-4770b0fe2913" />


Once you have done that in your Release pipeline you can do this - connect to the Datacouch subscription, for app type have web app on linux selected and for app service name put in something unique to yourself:


<img width="1112" alt="Screenshot 2025-07-08 at 10 07 11 PM" src="https://github.com/user-attachments/assets/20da9c20-0afd-4115-b9d4-133ec29ba83f" />


Next, select Deploy Azure App Service:

<img width="1259" alt="Screenshot 2025-07-08 at 10 10 38 PM" src="https://github.com/user-attachments/assets/85f7e5f5-ecba-4c1e-9ff6-e0a12c663f92" />


Under Package or Folder, it should say `$(System.DefaultWorkingDirectory)/**/*.war`- this will select the WAR file that we BUILT earlier - OUR BUILD ARTIFACT - in the build pipeline, and then deploy it to the App server that we just created.  Thus giving us a hosted instance of our application that lives in a hosted web server in Azure!!:

Leave Runtime Stack and other fields blank:

<img width="1363" alt="Screenshot 2025-07-08 at 10 19 36 PM" src="https://github.com/user-attachments/assets/5c131963-a7ce-44e6-b8b6-de97d0fc7c5f" />

Then, click save up top!

NOW WE HAVE TO LINK THE ARTIFACT TO THE RELEASE - BASICALLY WE HAVE TO LINK OUR BUILD PIPELINE WHICH PRODUCES AN ARTIFACT TO THE RELEASE PIPELINE...

So, navigate to the Pipeline Tab, then click on Add in the Artifact Rectangle

<img width="1126" alt="Screenshot 2025-07-08 at 10 25 33 PM" src="https://github.com/user-attachments/assets/7d2ac192-eac7-4159-b1ab-9b7eb1a8a73e" />

Then, select your build project under Source (should only be one project) and then go with all the defaults:

<img width="613" alt="Screenshot 2025-07-08 at 10 36 09 PM" src="https://github.com/user-attachments/assets/0d9c9699-cd06-4b19-8bef-79977530e08e" />

It should end up looking like this.  On the left is the build pipeline and on the right is your release pipeline!  Save the project as well:


<img width="754" alt="Screenshot 2025-07-08 at 10 38 12 PM" src="https://github.com/user-attachments/assets/0d4bf542-23c0-41f3-9fe4-bbac18ec6661" />

Now,  click on create release up top it will allow us to run the release pipeline - the CD in CI/CD:


<img width="1070" alt="Screenshot 2025-07-08 at 10 44 20 PM" src="https://github.com/user-attachments/assets/964fade6-6773-4397-a627-6bed96cc1381" />

This is what pops up:


<img width="1135" alt="Screenshot 2025-07-08 at 10 45 59 PM" src="https://github.com/user-attachments/assets/1d5d38fb-4608-4ba2-b0b3-5e764453c3c3" />

Leave the defaults alone and just hit create!

<img width="604" alt="Screenshot 2025-07-08 at 10 50 47 PM" src="https://github.com/user-attachments/assets/b4ca89f6-e786-45a5-a813-239152adc123" />

It will tell you a release has been created up top.  Click it and it takes you to a page like this where it tells you which portion of the pipeline is currently running:

<img width="1075" alt="Screenshot 2025-07-08 at 10 51 56 PM" src="https://github.com/user-attachments/assets/edf6d458-513d-4aee-822b-03ac637fd74a" />

You can click on that and see the logs:

<img width="816" alt="Screenshot 2025-07-08 at 10 54 22 PM" src="https://github.com/user-attachments/assets/ede2bf90-5074-4198-98d0-a3f013f2672b" />

Click on where it says QA environment:

<img width="696" alt="Screenshot 2025-07-08 at 10 59 28 PM" src="https://github.com/user-attachments/assets/f113d027-a68e-485a-8bac-d5c6a7554b99" />

Then, click on where it says Deployment succeeded:

<img width="930" alt="Screenshot 2025-07-08 at 11 00 02 PM" src="https://github.com/user-attachments/assets/1d54a252-72ce-4035-946a-10270f82c044" />

It should take you the agent logs for deploy agent here:


<img width="1044" alt="Screenshot 2025-07-08 at 11 02 13 PM" src="https://github.com/user-attachments/assets/bcca11ad-7721-4d7a-a6f8-9b086b45b32b" />

Then, click on Deploy Azure App Service for those logs and scroll down to the app service application URL at the bottom:

<img width="720" alt="Screenshot 2025-07-08 at 11 04 15 PM" src="https://github.com/user-attachments/assets/75fef825-4385-448d-81d1-2fc7a94bb336" />

Put that URL into your browser and append "/webapp" at the end and you should see a webpage that says something like:

`This is a hello world for the Terraform Devops Training Course!`

This is awesome confirmation that the build artifact was indeed deployed to the Azure Web App that you created earlier!

Now, to see your release pipeline you can go to releases on the left menu under Pipelines:

<img width="1380" alt="Screenshot 2025-07-08 at 11 14 00 PM" src="https://github.com/user-attachments/assets/2e226eb6-5716-4a92-ad40-6b933b64cfef" />

Click on the individual Release:
<img width="1091" alt="Screenshot 2025-07-08 at 11 14 46 PM" src="https://github.com/user-attachments/assets/ce951b9f-e3d2-4e5b-83f5-67c4e8f999ef" />

Then it will take you back to this view where you see the artifact as well

<img width="786" alt="Screenshot 2025-07-08 at 11 15 22 PM" src="https://github.com/user-attachments/assets/94cd2c6f-eb13-4174-8b0c-42d00ace0d45" />

To see your build pipeline, you would just have to navigate back to Pipelines->Pipelines:

Here you will see your build pipeline(s)

<img width="1385" alt="Screenshot 2025-07-08 at 11 16 41 PM" src="https://github.com/user-attachments/assets/865023c1-5b18-4801-ac1f-9306e027f9e7" />

You do NOT need to edit these right now, but if you wanted to later, you would go to the ellipsis and click Edit:
<img width="1373" alt="Screenshot 2025-07-08 at 11 17 36 PM" src="https://github.com/user-attachments/assets/55c76cba-61af-4f68-ab3b-db2ac13911b9" />


Take a look at your YAML file from your build pipeline - what seems to be missing logically? Think about it - we will discuss in class... (nothing for you to change here):

<img width="1130" alt="Screenshot 2025-07-08 at 11 19 27 PM" src="https://github.com/user-attachments/assets/674dde80-90ab-4942-ad40-8baa14eef065" />

Currently, we have CI in place via the `trigger: main` entry in our build pipeline yaml - this means that the build artifact automatically gets generated whenever a developer commits code to the main branch in our codes' github repository.

However, we do NOT have CD in place - so if we change something in our code that does NOT currently trigger a NEW deployment to our web server with the updated code/build artifact.  

But we can easily enable that. So, go to Releases in the left hand menu.  Then click on Edit towards the top right:

<img width="1405" alt="Screenshot 2025-07-08 at 11 37 32 PM" src="https://github.com/user-attachments/assets/0a0314e7-cb0e-4d8b-a593-45dd14d1599a" />

Then, you will notice in the Artifacts box there is a small lightning bolt - click on that

<img width="757" alt="Screenshot 2025-07-08 at 11 38 44 PM" src="https://github.com/user-attachments/assets/5c46366c-2d53-4899-893d-bc0a1b42898c" />

THen enable the Continuous Deployment Trigger and you can then close the window.  Be sure to hit save!

<img width="601" alt="Screenshot 2025-07-08 at 11 41 16 PM" src="https://github.com/user-attachments/assets/1aeda3e9-85fb-425e-a596-12d38fd07bd2" />


Be sure to hit save!

Awesome!  So now we have CD (Continuous Deployment) in place.  But what does that actually mean from a practical standpoint - why do we care?

Well, lets see that in action: go to your Github repository that you imported.  Then, find the index.jsp page under webapp->src->main->webapp->index.jsp.  

Then, go click on the pen icon which will allow you to edit the file - make a change like so:

<img width="1373" alt="Screenshot 2025-07-08 at 11 45 53 PM" src="https://github.com/user-attachments/assets/fd500758-1aab-407d-abbb-c1d884386fc0" />

Click on commit changes and then commit changes again:

<img width="1257" alt="Screenshot 2025-07-08 at 11 47 29 PM" src="https://github.com/user-attachments/assets/ec46803f-c5e3-45c8-8587-3c72657f6f0f" />

This should kick off another build and release!

If you go to releases you should shortly see a new release (build will finish first):


<img width="1092" alt="Screenshot 2025-07-08 at 11 55 53 PM" src="https://github.com/user-attachments/assets/1fc180a1-decd-482f-bc3d-2801cbc67202" />

But the coolest thing is that we should see our website get updated.  Take a look:

<img width="1125" alt="Screenshot 2025-07-08 at 11 56 44 PM" src="https://github.com/user-attachments/assets/e7921fae-6015-40a2-a38c-fc52ab322dd2" />

Very nice, no?  So Key takeaways: if we make any change in our code, our build and deploy automagically kick off - no one has to manually build and deploy anymore - the build server and webapp server do all the work for us - we just connect the dots and build a pipeline.

now you should see why its called a pipeline - its a series of steps that allow us ultimately deliver our software updates faster, more consistently!










