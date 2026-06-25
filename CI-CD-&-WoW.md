1. Branch off from ``main``
<img width="357" height="144" alt="main branch-off" src="https://github.com/user-attachments/assets/e580908a-55dc-4bd1-9f15-1f7792509287" />
<br/><br/>

2. Open pull request to ``dev``
<img width="357" height="252" alt="dev pr" src="https://github.com/user-attachments/assets/ff4fd972-d671-4599-824d-3cc97a56823f" />
<br/><br/>

3. Merge with ``dev`` after Github Actions check finishes
<img width="357" height="301.5" alt="dev merge" src="https://github.com/user-attachments/assets/ad6b6cc8-27a3-4af7-a04f-8c1953873487" />
<br/><br/>

4. Push on ``dev`` triggers Github Actions check
<img width="51" height="229.5" alt="dev check" src="https://github.com/user-attachments/assets/9f444eda-485f-442a-984c-9f0c9036f656" />
<br/><br/>

5. Repeat steps 2-4 for ``staging`` and ``main``
    - push on ``staging`` and ``main`` also trigger Cloud Build, deploying on Cloud Run staging/production instance on success
<img width="303" height="282" alt="staging/main merge" src="https://github.com/user-attachments/assets/0fc2c642-e3ec-4f91-9196-525c83360f9e" />