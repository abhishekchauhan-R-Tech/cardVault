# CardVault – Digital Contact Management Website

**Your contacts, organized in one place.**

CardVault is a web-based contact management website designed to provide a simple digital alternative to traditional contact notebooks and physical business cards.

In the past, people used to write important contact details in notebooks or collect physical business cards. Managing, updating, and finding specific contacts could become inconvenient.

CardVault solves this problem by allowing users to save, view, edit, delete, and organize their business contacts in one place.

The website uses JavaScript and LocalStorage to manage contact information directly in the browser without requiring a backend or database.

## ✨ Features

- **Dashboard:** View and manage all saved contacts.
- **Add Contact:** Save new contacts with personal and professional details.
- **Contact Details:** View complete information about an individual contact.
- **Edit Contact:** Update previously saved contact information.
- **Delete Contact:** Remove unwanted contacts from LocalStorage.
- **Favourite Contacts:** Mark important contacts as favourites.
- **Favourite Management:** View favourite contacts separately.
- **Dynamic Rendering:** Display contact cards dynamically using JavaScript.
- **LocalStorage Integration:** Save and retrieve contact data from the browser.
- **Avatar Initials:** Automatically generate initials from contact names.
- **Responsive Design:** Access the website across different screen sizes.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap
- Remix Icon
- LocalStorage
- SVG Icons

## 📂 Project Structure

```text
CardVault/
│
├── index.html
├── add-card.html
├── card-detail.html
├── cards.html
├── edit-card.html
├── favorite-card.html
│
├── assets/
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── add-contact.js
│   │   ├── card-detail.js
│   │   ├── card.js
│   │   ├── delete.js
│   │   ├── edit-card.js
│   │   └── favorite-card.js
│   │
│   ├── images/
│   │   ├── logo.svg
│   │   └── sample-cards/
│   │
│   └── icons/
│
└── README.md
```

## ⚙️ How It Works

CardVault uses JavaScript LocalStorage to perform contact management operations.

1. **Add:** Users enter contact details through the Add Contact form.
2. **Store:** JavaScript saves contact information in LocalStorage.
3. **Display:** Saved contacts are dynamically displayed on the dashboard and contact listing page.
4. **View:** Users can open individual contact cards to view complete details.
5. **Edit:** Existing contact information can be modified and updated.
6. **Favourite:** Users can mark or unmark contacts as favourites.
7. **Delete:** Unwanted contacts can be deleted from LocalStorage.

## 💾 Data Management

The website uses the browser's built-in LocalStorage API to store contact information.

- Contact data remains available after refreshing the page in the same browser.
- Updated information replaces the previous contact data.
- Deleted contacts are removed from the stored contact collection.
- Favourite status is maintained through LocalStorage.

**Note:** All contact information is stored locally in the user's browser. There is currently no backend database, cloud synchronization, or user authentication.

## 🚀 Getting Started

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd CardVault
```

**3. Run the website**

Open `index.html` in your browser or use the Live Server extension in Visual Studio Code.

## 💡 Why I Built This Project

Traditional contact notebooks and physical business cards can make managing important contact information inconvenient.

I wanted to build a simple digital solution that helps people keep their business contacts organized and accessible.

That's why I created CardVault — a website where users can store important contacts, update their information, mark favourites, and manage everything from one place.

While building this project, I gained practical experience with JavaScript DOM manipulation, LocalStorage, CRUD operations, event handling, and dynamic content rendering.

## 🔮 Future Improvements

- Search contacts by name or company.
- Filter and sort contacts.
- Import and export contact data.
- Backend and database integration.
- User authentication.
- Cloud-based contact synchronization.

## 👨‍💻 Developer

**Raj Abhishek Chauhan**

B.Sc. IT Student | Frontend Development Learner

Built with HTML, CSS, and JavaScript.
->This is the website Explaination vedio link https://drive.google.com/drive/folders/1RtS9ftGBaub_qlF7wnlrsOIABNlC5XSL?usp=sharing

---

**CardVault – Your contacts, organized in one place.**
