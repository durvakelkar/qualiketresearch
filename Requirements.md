# User Storytelling / Application Flow

---

## Story 1: User Login & Role-Based Access

- A user opens the application and lands on the **Login page**.
- The user enters their credentials and clicks **Login**.
- The backend authenticates the user and returns the user’s role.

### Role-Based Behavior
- **Normal User**
  - Sees only the standard menus
- **Admin User**
  - Sees all standard menus
  - Sees additional admin options such as **Manage Users**

- After successful login, the user is redirected to the **main dashboard**.

---

## Story 2: Upload Excel File

- After login, the user sees a common feature available to all roles: **Upload Excel**.
- The user selects an Excel file and uploads it.
- The frontend sends the file to the backend.

### Backend Processing
- Validates the uploaded file
- Reads and processes the Excel content
- Returns structured data to the frontend

- The frontend displays the returned data in a **table format**.

---

## Story 3: Review and Edit Data

- The user reviews the uploaded Excel data on the UI.
- If required, the user:
  - Edits values in the table
  - Adjusts rows or fields
- All changes remain available for further actions.

---

## Story 4: Generate PPT

- Once the user is satisfied with the data, they click **Generate PPT**.
- The frontend sends the final (edited) data to the backend.
- The backend generates a PPT using the provided data.

### After Generation
- The PPT file is returned to the frontend
- The user is prompted to download the PPT file

---

## Story 5: Admin-Specific Actions

- If the logged-in user is an **Admin**, additional admin menus are visible.

### Example Flow
- The admin opens **Manage Users**
- The admin can:
  - Create users
  - Update users
  - Deactivate users
- These actions do **not** affect the Excel upload or PPT generation flow.

---

## Summary (For Quick Understanding)

- Login → Role identified  
- Menus shown based on role  
- Upload Excel → Backend parses → UI displays data  
- User edits data  
- User clicks Generate PPT → Backend generates → User downloads PPT  
