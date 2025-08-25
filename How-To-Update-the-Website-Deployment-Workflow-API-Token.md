The website deployment relies on a Personal Access Token with access to the bfbbdecomp/website repository. Our org settings require that all PATs expire after a maximum of 1 year.

How to update the Personal Access Token:
* Go to your github profile settings.
* Select "Developer Settings"

<img width="478" height="534" alt="image" src="https://github.com/user-attachments/assets/5b0213f3-74aa-4e29-bfbe-d34bc4394433" />

* Under "Personal Access Tokens", select "Fine-grained Tokens"

<img width="629" height="315" alt="image" src="https://github.com/user-attachments/assets/1f437a8d-8c58-49fe-9397-767eaa640f57" />

* Click "Generate New Token"

<img width="1684" height="163" alt="image" src="https://github.com/user-attachments/assets/b86edb7d-33fa-498d-872b-507d897357ff" />

* Select "Resource Owner" as "bfbbdecomp"

<img width="852" height="519" alt="image" src="https://github.com/user-attachments/assets/d02c8996-bd75-42c2-8876-ab833e7c1ef3" />

* Give the token a Name and set an expiration time.
* Under "Repository Access" select "Only select repositories" and choose "bfbbdecomp/website"
<img width="1283" height="743" alt="image" src="https://github.com/user-attachments/assets/b54b7b65-c7c1-4d06-8033-7b33b288449c" />

* Under "Permissions" click "Add Permissions" and choose "Contents"

<img width="1463" height="401" alt="image" src="https://github.com/user-attachments/assets/86f0072c-44ef-4f66-a2ce-98d219b6c2de" />

* Modify "Contents" access scope to be "Read and write"

<img width="1178" height="235" alt="image" src="https://github.com/user-attachments/assets/40143890-a715-49f8-9e1a-d125ef67fcce" />

* Generate the token and be ready to copy the token. You will no longer be able to access this token once you leave the page.
* Now go to the bfbbdecomp/bfbb repository. And open the Settings tab.
* Under "Secrets and Variables" select actions.

<img width="490" height="270" alt="image" src="https://github.com/user-attachments/assets/d9af8368-8fc6-4095-9d8b-fd6e30a9b664" />

* Cilck on the edit button for "WEBSITE_TOKEN" and paste in the newly created Personal Access Token.

<img width="1174" height="85" alt="image" src="https://github.com/user-attachments/assets/d09a4b6d-0a9c-4b79-9451-2b12bf6255d2" />

* Save the secret and the website action should now be fully updated to work with the new token.
