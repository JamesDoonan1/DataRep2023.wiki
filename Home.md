Welcome to the DataRep2023 wiki!


This is a breakdown of my app.  

1. Home Page (Home.js):
This page is the landing page of my app.
It welcomes users to Jimmy's Piano Shop and displays two buttons: "Sell Piano" and "Piano Details."
Each button is a link that navigates the user to the corresponding pages.


2. Sell Piano Page (Sell.js):
This page allows users to enter details about a piano they want to sell.
Users can select the piano's status (new or used), enter the brand, upload an image, and set a price.
Upon submission, the piano details are sent to the server (POST request to /api/piano) for storage in the database.
After successful submission, users are redirected to the home page.

3. Piano Details Page (PianoDetails.js):
This page displays a list of pianos available for sale.
Pianos are fetched from the server (GET request to /api/piano) and displayed using the Piano component.
The Piano component renders individual PianoItem components for each piano.
Each piano item includes details like status, brand, price, and an option to edit or delete the piano.
Users can click on the "Edit" button to navigate to the Edit Piano page or click "Delete" to remove the piano from the list.

4. Edit Piano Page (Edit.js):
This page allows users to edit the details of a specific piano.
The piano details are fetched from the server (GET request to /api/piano/:id) based on the piano's ID.
Users can modify the piano's status, brand, image, and price.
Upon submission, the updated piano details are sent to the server (PUT request to /api/piano/:id) for database update.
After successful editing, users are redirected to the Piano Details page.

5. Components (Piano.js, PianoItem.js):
The Piano component is responsible for rendering a list of pianos using the PianoItem component.
The PianoItem component displays the details of an individual piano, including its status, brand, price, and options to edit or delete.

6. App Component (App.js):
This component sets up the overall structure of the application.
It includes a navigation bar with links to the Home, Sell Piano, and Piano Details pages.