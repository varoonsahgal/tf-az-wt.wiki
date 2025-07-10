❓ Why doesn’t Azure DevOps update the YAML when I add an approver to an environment?


✅ Because Azure DevOps separates pipeline logic (YAML) from deployment policies (UI configuration) — on purpose.


✅ What Azure DevOps does when you add an environment approver:
It monitors the environment: keyword in your YAML

When a pipeline reaches a stage with environment: terraform-prod

It pauses execution, checks for any approval policies in the environment config (UI), and waits for a user to approve

All of this happens without you needing to touch the YAML again — as long as the environment name matches.


<img width="889" alt="Screenshot 2025-07-10 at 1 54 19 AM" src="https://github.com/user-attachments/assets/4a882c04-46aa-492b-84a8-eec66f75385b" />


Conclusion: Azure DevOps reads the environment: prod from YAML, then checks the UI for approval rules. That’s why adding an approver in the UI doesn’t (and shouldn’t) change the YAML file.

