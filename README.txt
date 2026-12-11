PAGETURN ONLINE BOOK STORE
=========================

PROJECT FILES
- index.html: Home page
- about.html: About page
- books.html: Book catalogue with search and category filter
- gallery.html: Image gallery
- contact.html: Contact form (front-end demo only)
- cart.html: Shopping cart
- css/style.css: Custom blue-and-white responsive styling
- js/script.js: Book data, search, cart and form interactions

RUN LOCALLY
1. Extract the ZIP file.
2. Open the online-book-store folder in Visual Studio Code.
3. Install the "Live Server" extension in VS Code (optional but recommended).
4. Right-click index.html and select "Open with Live Server".
5. Browse the pages using the navigation bar.

FEATURE NOTES
- Cart contents are stored in the browser using localStorage.
- Search and category filtering work on the Books page.
- The contact form validates fields and displays a demo confirmation only.
- No real checkout, payment, order processing, or server-side message delivery is included.
- Bootstrap and Bootstrap Icons load from public CDNs, so an internet connection is needed.
- Book and gallery photos load from Unsplash URLs, so an internet connection is needed.
- Replace sample books, prices, email and location with details approved for your project.

DEPLOY TO VERCEL (FREE STATIC WEBSITE)
1. Create accounts at https://github.com and https://vercel.com.
2. In GitHub, create a new repository named online-book-store.
3. Open the extracted project folder in VS Code.
4. Open Terminal > New Terminal and run these commands:

   git init
   git add .
   git commit -m "First commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/online-book-store.git
   git push -u origin main

   Replace YOUR-USERNAME with your GitHub username.
   If Git asks you to configure your identity, set your name and email
   using the instructions shown in the terminal.

5. Open https://vercel.com and sign in with GitHub.
6. Choose Add New -> Project.
7. Import the online-book-store GitHub repository.
8. For this plain HTML/CSS/JS project:
   - Framework Preset: Other
   - Root Directory: ./
   - Build Command: leave blank
   - Output Directory: leave blank (or use ./ if Vercel requires a value)
9. Click Deploy and wait for the deployment to finish.
10. Open the generated .vercel.app URL and test all five pages and the cart.

UPDATES AFTER DEPLOYMENT
Edit files in VS Code, then run:
   git add .
   git commit -m "Update website"
   git push

Vercel will automatically redeploy when the connected GitHub main branch updates.

IMPORTANT
The example domain shown in assignment instructions is not your actual live URL.
Your real URL is created by Vercel after successful deployment. Do not submit an
example URL as proof of deployment.
