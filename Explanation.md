How it works:

* The client-side index.html provides an upload form (multipart/form-data).

* server.js uses Express and Multer to receive the uploaded image in memory.

* The server calls Google Cloud Vision’s Label Detection via the official client library @google-cloud/vision.

* The labels are rendered using EJS in views/result.ejs.

Deployment process:

* Created project saas-478105 on GCP.

* Enabled APIs:
   gcloud services enable appengine.googleapis.com vision.googleapis.com cloudbuild.googleapis.com


* Granted Storage Admin roles to App Engine and Cloud Build service accounts.

* Created staging bucket and deployed:
   gcloud app create --region=us-central
   gcloud app deploy


* Verified at: https://saas-478105.uc.r.appspot.com