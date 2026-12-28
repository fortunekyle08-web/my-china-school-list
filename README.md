My China – Website Starter
This is a responsive front-end prototype based on the seven supplied My China reference images. It demonstrates the proposed customer journey:
Log in or register (preview only)
Select a school and grade
Review the stationery list and add matched items to a basket
Proceed towards online checkout and store collection (preview only)
Open the website
Download and extract the project.
Open index.html in a browser, or publish the repository with GitHub Pages.
No build tools or package installation are required.
Edit the website
Change schools and stationery lists
Open assets/data.js. This is the central content file. Add real schools, grades and stationery items supplied by My China. The current school and stationery items are demonstration data only.
Each school uses this structure:
{
  id: "school-short-id",
  name: "Approved School Name",
  grades: [
    {
      id: "grade-1",
      name: "Grade 1",
      note: "Optional note for parents.",
      items: [
        {
          id: "hb-pencils",
          name: "HB pencils",
          category: "Writing",
          product: "Matched My China product name",
          price: 25.99
        }
      ]
    }
  ]
}
Use a unique id for each item within a school's grade. Set a real numeric price only after My China confirms the price. Until then, leave price: null.
Change colours, layout and fonts
Open assets/styles.css. The main brand colours are at the top under :root:
--red: primary My China red
--yellow: accent yellow
--pink: accent pink
--ink: main text colour
Change page text and sections
Open index.html. The homepage is divided into clearly labelled sections: hero, how it works, Find My List, shop categories, collection and footer.
Change website behaviour
Open assets/app.js. This controls school/grade selection, list display, basket actions, navigation and preview messages.
Important: prototype vs production website
This starter is a front-end demonstration. It does not yet include:
Real customer registration, login, password reset or account security
A database or staff admin dashboard for schools, grades, lists and products
Live inventory, product images, SKU matching or stock availability
Payment gateway, tax/invoice handling, order confirmation or refunds
Store selection, collection slot management or fulfilment notifications
Hosting, domain, email or ongoing maintenance
These features require confirmed business rules, access to My China's product and school-list data, and secure server-side development. Do not collect real customer passwords or payments through this prototype.
GitHub workflow
Create a new GitHub repository, for example my-china-school-list.
Upload index.html, README.md and the assets folder (keep the folder structure).
In the repository, open Settings → Pages.
Under Build and deployment, select Deploy from a branch.
Select branch main and folder / (root), then save.
GitHub will provide a public preview URL after deployment.
When making changes, edit the relevant file, commit the changes and push to GitHub. GitHub Pages will publish the updated front-end automatically.
Before presenting a final R10,000 proposal
Confirm the client requirements and whether the R10,000 scope includes a fully working backend, payment integration, admin dashboard, data loading, hosting and support. The prototype is suitable for demonstrating the design direction and customer journey; it is not a production e-commerce platform.
