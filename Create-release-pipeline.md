Go to the Azure portal and Click create a resource:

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

Now,  click on create release up top it will allow us to run the full pipeline - build and release (ie CI/CD):


<img width="1070" alt="Screenshot 2025-07-08 at 10 44 20 PM" src="https://github.com/user-attachments/assets/964fade6-6773-4397-a627-6bed96cc1381" />

This is what pops up:


<img width="1135" alt="Screenshot 2025-07-08 at 10 45 59 PM" src="https://github.com/user-attachments/assets/1d5d38fb-4608-4ba2-b0b3-5e764453c3c3" />

Leave the defaults alone and just hit create!

<img width="604" alt="Screenshot 2025-07-08 at 10 50 47 PM" src="https://github.com/user-attachments/assets/b4ca89f6-e786-45a5-a813-239152adc123" />


