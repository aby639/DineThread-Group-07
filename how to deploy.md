# Deploying DineThread on Vercel

DineThread includes a Next.js application for menus and orders and a Python function for removing backgrounds from dish photos. Deploy both from the repository root, where the [build script](package.json), [Python dependencies](requirements.txt) and [Vercel configuration](vercel.json) are stored.

## Project settings

1. Select the repository root as the Vercel project directory and use the Next.js preset. The application builds with `npm run build`.
2. Set `MONGODB_URI` to the restaurant database connection string and `AUTH_SECRET` to a private, randomly generated value. Connect a public Vercel Blob store to the project so the dashboard can upload dish photos.
3. Set `NEXT_PUBLIC_CONTACT_EMAIL` to the monitored support address before building. If the menu uses a custom domain, set `SITE_URL` to its public origin. The [site configuration](lib/site-origin.js) otherwise uses the Vercel hostname.
4. Deploy the project. Open the dashboard QR link in a signed-out browser and check that it opens the restaurant's menu.

## Check photo background removal

In the dish editor, upload a photo and select **AI Remove BG**. The [image uploader](components/dashboard/ImageUpload.jsx) sends the photo to `POST /api/remove-background` in the multipart field `file`. Check that the editor displays the processed photo.

The [Python handler](api/remove-background.py) downloads the U2NetP model when its local cache is empty, runs it with ONNX Runtime and returns a PNG. If the editor reports a processing error, check the function log for that request. The first request may take longer while the model downloads.
