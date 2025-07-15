## 💻 **Lab: Create a Build Pipeline and Publish Artifacts**

### 🎯 **Objective**

Create a simple build pipeline in Azure DevOps Classic UI that:

* Clones a GitHub repo
* Builds a basic Java application
* Publishes build artifacts

---

## 🧰 **Prerequisites**

### 0. **Read here for diff between Azure DevOps and Azure Portal:**
https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-DevOps-vs-Azure-Portal

Read here on how to setup billing for your pipeline:
https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-DevOps-Pipelines-Billing-Setup


### 1. **Azure DevOps Account Setup**

If you don’t already have an Azure DevOps account:

1. Go to: [https://dev.azure.com/](https://dev.azure.com)
2. Sign in with your Microsoft account (or create one)
3. When prompted, create a new **Azure DevOps Organization**

   * Use a unique name like: `yourname-devops-org`:


<img width="581" alt="Screenshot 2025-07-07 at 7 04 46 PM" src="https://github.com/user-attachments/assets/ca6705eb-8443-4f49-bbb2-419c4cc0b8fb" />


### 2. **Create a New Azure DevOps Project**

1. Inside your DevOps Organization, click **New Project**
2. Name the project: `PipelineDemo`
3. Set **Visibility** to *Private*
4. Click **Create**

### 3. **Enable Classic Editor **

- The Classic Editor is not visible by default. To enable it:

- In the bottom-left corner, click ⚙️ Organization settings

- In the left-hand menu, under Pipelines, click Settings

- Look for the options:

✅ “Disable creation of classic build pipelines”
✅ “Disable creation of classic release pipelines”


- Make sure these options are unchecked
- This will enable the “Use the classic editor” link when creating new build and release pipelines.

<img width="1124" alt="Screenshot 2025-07-07 at 7 20 30 PM" src="https://github.com/user-attachments/assets/187a1307-e3a5-4db2-9c86-6c3f2ee72e83" />

# Lab instructions here:

Select Github here:
<img width="890" alt="Screenshot 2025-07-08 at 1 57 27 AM" src="https://github.com/user-attachments/assets/c986e06a-7e78-47d0-815a-6869ed75157a" />

Be sure to import my sample Github repo first.  Importing is a quick way to create YOUR own copy of a repository. You can go here to import a repository: 

To import a repo go to: https://github.com/new/import

Then where it says `The URL for your source repository` you can put in my starter repository here: https://github.com/varoonsahgal/azure-devops-starter.git


No need for username/password fields - but do give the repository a name and leave it public as well.

Select your repo:
<img width="980" alt="Screenshot 2025-07-08 at 1 58 24 AM" src="https://github.com/user-attachments/assets/7470625c-65e2-4703-9184-873d6575e3b6" />

Select show more:


<img width="821" alt="Screenshot 2025-07-08 at 2 00 47 AM" src="https://github.com/user-attachments/assets/5a1e2bc8-1834-4492-bc93-7b4b1cf35881" />

Then scroll down and select Maven since that's the framework we are using.

Then you will see this page with some yaml:


<img width="997" alt="Screenshot 2025-07-08 at 6 43 01 AM" src="https://github.com/user-attachments/assets/e4dddc62-82f5-422e-b63e-2aa95be6ed5b" />


Above, Pool represents the Operating System that will be used on a machine that Azure sets up for you.  Why does Azure set up a machine for you?  To run the build in the cloud - this way you do not have to run the build locally

Why does it say `goals: 'package'`? basically this is a Maven "thing" that creates the build artifact for you - the WAR file in this case.  This basically creates the same artifact as `mvn clean install`.

Go ahead and click on Save on the top right, by clicking on the down arrow:


<img width="952" alt="Screenshot 2025-07-08 at 6 55 41 AM" src="https://github.com/user-attachments/assets/0f04a9e6-187b-4660-8443-9aa9e853ebe2" />


<img width="541" alt="Screenshot 2025-07-08 at 6 56 06 AM" src="https://github.com/user-attachments/assets/13e1cd15-011f-45db-9eb2-6819bfd07932" />

The yaml file that you see above will get added to your Git repository onto your main branch, which you can check by going to the repository and refreshing.

Remember: the yaml file is KEY! it is what Azure looks at to figure out how to build your code and bundle/package it into a BUILD ARTIFACT.

Next, select Run pipeline:

<img width="993" alt="Screenshot 2025-07-08 at 6 59 05 AM" src="https://github.com/user-attachments/assets/59c3a033-c99b-4d54-8050-c97aa0cbb5dc" />

And just go with the defaults:
<img width="507" alt="Screenshot 2025-07-08 at 7 00 10 AM" src="https://github.com/user-attachments/assets/5b77c3eb-a0a1-43cd-a5de-d10e3209a112" />

Click on Job at the bottom:

<img width="936" alt="Screenshot 2025-07-08 at 7 01 26 AM" src="https://github.com/user-attachments/assets/bbca7894-fd5c-4249-9731-1a5e2c7d07ec" />

This will show you the details of the build that Azure ran on your behalf:

<img width="955" alt="Screenshot 2025-07-08 at 7 02 00 AM" src="https://github.com/user-attachments/assets/8bc6cc43-57f1-4486-a011-a2d03f618348" />

You should see after 1 minute or so (maybe earlier) that the job finishes.  The checkout step is where it clones your git repo to a build machine.  mvn step is where it runs the actual build for Maven on that same build machine:

<img width="898" alt="Screenshot 2025-07-08 at 7 04 37 AM" src="https://github.com/user-attachments/assets/5ffb8af4-78c1-462f-8cc7-daa56cdc08f9" />


This is where it stores the war file locally on the agent build machine.  This is called an "agent" machine because like an agent in the real world it acts on your behalf - running the build FOR YOU instead of you running it yourself.

The war file is created in this directory by Azure, where "s" stands for source code /home/vsts/work/1/s/webapp/target/webapp.war :


<img width="981" alt="Screenshot 2025-07-08 at 7 10 28 AM" src="https://github.com/user-attachments/assets/31704034-2ef2-45e9-ac66-4ecd8d21417a" />


Now that we have a WAR file we just want to put into a Tomcat WEB Server so that we can show off our beautiful hello world application.  But to do that we must take the WAR file which is currently just built on an Azure build machine, and move it into the portal so that we can then deploy it 


Right now we only have 0 artifacts showing up in our pipeline: 
<img width="938" alt="Screenshot 2025-07-08 at 7 15 11 AM" src="https://github.com/user-attachments/assets/3755aadb-ad52-408a-afd2-0f36bae44882" />

We have to edit our pipeline to do this, so go to Pipelines on the left hand menu, select your pipeline, then you should see an edit button on the top right, go ahead and click on it:


<img width="1235" alt="Screenshot 2025-07-08 at 7 19 23 AM" src="https://github.com/user-attachments/assets/e7cff4dc-7aeb-4e35-809a-2156aa0db9af" />

then you should see your yaml file.  Then, in the right where it says tasks search for copy and select "Copy files" - the 2nd option:


<img width="1251" alt="Screenshot 2025-07-08 at 7 23 10 AM" src="https://github.com/user-attachments/assets/d6b0e2c7-64dd-4ec8-a89c-fa69cab388a9" />

For target folder select put in $(build.artifactstagingdirectory) and for contents put it **/*.war, you can leave source folder blank because it will just find the WAR file in any child folder and then copy it:

Note the screenshot has **/.war, but it should be **/*.war:

<img width="983" alt="Screenshot 2025-07-08 at 7 28 53 AM" src="https://github.com/user-attachments/assets/38e654c4-7757-4734-9b0b-1c807e7eea9d" />

Then, put your cursor at the last line in the YAML file and click add:

<img width="954" alt="Screenshot 2025-07-08 at 7 33 57 AM" src="https://github.com/user-attachments/assets/5eef721b-94ad-4c4a-9e55-9f155ed07101" />

Result should look like this:

<img width="612" alt="Screenshot 2025-07-08 at 7 34 15 AM" src="https://github.com/user-attachments/assets/e60a60f3-4ccc-4434-9f32-4eaf2628781f" />


Next we have to publish - search for publish build artifacts:

<img width="1228" alt="Screenshot 2025-07-08 at 7 38 37 AM" src="https://github.com/user-attachments/assets/6b193f14-22a4-4f5b-af48-6fd5b6871ce1" />

Put in warfile, and select Add:
<img width="1220" alt="Screenshot 2025-07-08 at 7 39 19 AM" src="https://github.com/user-attachments/assets/5c65f734-a062-4d1c-9486-f4eee528d1a3" />

Click Validate and Save, and then Save.


Go to your pipeline and then run it, if it does not start running automatically for you...

Click on the job:

<img width="981" alt="Screenshot 2025-07-08 at 7 43 33 AM" src="https://github.com/user-attachments/assets/ed28c6f8-f622-450a-87ff-173d9f173759" />

After it runs you should see 1 published under related, which means that the build artifact was created with success!  So we have extracted the artifact from the Ubuntu build machine and brought it into our Azure pipelines:

<img width="1031" alt="Screenshot 2025-07-08 at 7 50 41 AM" src="https://github.com/user-attachments/assets/09330a2c-ed5c-4d90-85ca-af5b51a9b3bf" />

Click on 1 published and you will see this:

<img width="1251" alt="Screenshot 2025-07-08 at 7 52 54 AM" src="https://github.com/user-attachments/assets/c66a0368-06bf-4318-ad25-be251641931b" />

Also you can see a couple of tests ran as well:

<img width="1044" alt="Screenshot 2025-07-08 at 7 54 35 AM" src="https://github.com/user-attachments/assets/314b6af1-3a8e-43d3-a5a0-8a8b6b1626e5" />

Note that Continuous Integration is actually built into this project - wherein it will automatically run the pipeline whenever any code is changed!  This is because of the trigger section in the yaml file.



