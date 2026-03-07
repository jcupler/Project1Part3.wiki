Project 1 part 3 documentation.
Joshua Cupler - vu8062
Eric Chhun - 
Joseph Dominguez - dg6578

Youtube link:

Website Link: http://project1part3group2026.com.s3-website-us-east-1.amazonaws.com/html/index.html
Costs: (From https://aws.amazon.com/s3/pricing/)
$0.023 per GB stored in S3 bucket.
$0.0004 per web request (visitor accessing website).

Deployment Steps.
1. Create new bucket to host the website.
<img width="834" height="508" alt="Screenshot 2026-03-07 104945" src="https://github.com/user-attachments/assets/80a28440-88ea-4dea-b5c1-c5d901935afc" />

2. Enable the S3 bucket to host static content.
<img width="1652" height="514" alt="Screenshot 2026-03-07 105121" src="https://github.com/user-attachments/assets/24bda0ce-9eb6-4c96-8c28-56e189578ad3" />

3. Configure Permissions.
Configure the S3 bucket to allow access outside,and explicitly enable outside GET requests via json configuration.
<img width="1659" height="950" alt="Screenshot 2026-03-07 105811" src="https://github.com/user-attachments/assets/3dae7b1b-037e-4678-8185-83c9bf5ddbcc" />

4. Upload source files.
<img width="1648" height="916" alt="Screenshot 2026-03-07 110041" src="https://github.com/user-attachments/assets/55cd547c-38d9-4eae-ac06-99abef739315" />

5. Configure index.html redirect.
Our index is in /html/index.html. S3 expects the index on the root level. To fix this, we upload a dummy index.html, and on object upload, we edit the metadata to redirect requests to index.html to /html/index.html
<img width="1526" height="202" alt="Screenshot 2026-03-07 111404" src="https://github.com/user-attachments/assets/a7269b0b-d3b4-4a8b-b1d9-3c6fa4d42090" />

6. End result
<img width="1833" height="1115" alt="image" src="https://github.com/user-attachments/assets/4f2f5bbc-18b3-4223-8227-d65766ec24dc" />

