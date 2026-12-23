# NoteFold setup
1. Visit https://script.google.com and create a project. Paste backend/Code.gs into Code.gs. Save.
2. Project Settings > Script properties > Add script property: ADMIN_PASSWORD, value your own strong password (12+ characters). Never put it in GitHub.
3. Select setup in the function dropdown and Run. Authorize Drive and Sheets. This creates a private spreadsheet. The supplied folder ID is already configured.
4. Deploy > New deployment > Web app. Execute as Me; access Anyone. Copy the /exec URL.
5. Paste URL into config.js. Upload index.html, style.css, app.js, config.js to GitHub repository root. Enable Settings > Pages > Deploy from branch > main / root.
6. Open website, log in, add a section and subsection, then test PDF upload, voting and deletion.
Limits: PDF only, 5 MB each; anonymous votes are per browser and can be bypassed; small prototype database (49,000 characters); public uploads can be abused and consume Drive quota. Only uploaded files are listed, not existing Drive contents. Google may show a download confirmation. Deployment and live permissions must be tested by owner. Do not give public edit access to the Drive folder or database. Delete moves uploaded file to trash. Use a dedicated folder with no private files. Apps Script quotas apply.
