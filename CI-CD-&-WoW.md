1. Branch off from ``main``
<img width="261" height="144" alt="main branch-off" src="https://github.com/user-attachments/assets/ffe184d8-16ce-4553-827e-ac782d56d0af" />
<br/><br/>

2. Open pull request to ``staging``
<img width="309" height="256.5" alt="staging pr" src="https://github.com/user-attachments/assets/03ec005b-f844-4aba-8376-c0ba62d84681" />
<br/><br/>

3. Merge with ``staging`` after Github Actions check finishes
<img width="261" height="301.5" alt="staging merge" src="https://github.com/user-attachments/assets/5affff31-4d3c-4f18-bb04-92d6d70ade2a" />
<br/><br/>

4. Push on ``staging`` triggers Github Actions check and Cloud Build, deploying on Cloud Run staging instance on success
<img width="258" height="282" alt="staging deploy" src="https://github.com/user-attachments/assets/d094e5f6-4398-48c8-b606-4cb92da23157" />
<br/><br/>

5. Open pull request  to ``main``
<img width="159" height="217.5" alt="main pr" src="https://github.com/user-attachments/assets/b2393321-94cc-4299-87ea-de1c9e0db57f" />
<br/><br/>

6. Merge with ``main`` after Github Actions check finishes
<img width="159" height="267" alt="main merge" src="https://github.com/user-attachments/assets/d86125ec-33a2-4916-b98c-5d29b17d2621" />
<br/><br/>

7. Push on ``main`` triggers Github Actions check and Cloud Build, deploying on Cloud Run production instance on success
<img width="255" height="282" alt="main deploy" src="https://github.com/user-attachments/assets/38795997-c1dd-44e0-bd26-b79c3a0dc0f3" />
