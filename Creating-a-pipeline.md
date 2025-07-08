
Select Github here:
<img width="890" alt="Screenshot 2025-07-08 at 1 57 27 AM" src="https://github.com/user-attachments/assets/c986e06a-7e78-47d0-815a-6869ed75157a" />

Be sure to import your Github repo first

Select your repo:
<img width="980" alt="Screenshot 2025-07-08 at 1 58 24 AM" src="https://github.com/user-attachments/assets/7470625c-65e2-4703-9184-873d6575e3b6" />

Select show more:


<img width="821" alt="Screenshot 2025-07-08 at 2 00 47 AM" src="https://github.com/user-attachments/assets/5a1e2bc8-1834-4492-bc93-7b4b1cf35881" />

Then scroll down and select Maven since that's the framework we are using.

Then you will see this page with some yaml:


<img width="997" alt="Screenshot 2025-07-08 at 6 43 01 AM" src="https://github.com/user-attachments/assets/e4dddc62-82f5-422e-b63e-2aa95be6ed5b" />


Above, Pool represents the Operating System that will be used on a machine that Azure sets up for you.  Why does Azure set up a machine for you?  To run the build in the cloud - this way you do not have to run the build locally

Why does it say `goals: 'package'`? basically this is a Maven "thing" that creates the build artifact for you - the WAR file in this case.  This basically creates the same artifact as `mvn clean install`.
