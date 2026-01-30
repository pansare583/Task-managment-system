# 📝 React Task Manager Application

A modern, feature-rich task management application built with React.

## ✨ Features

- ✅ Add, Edit, and Delete tasks
- 🔍 Search and filter tasks (All, Active, Completed)
- 🎯 Priority levels (Low, Medium, High)
- 📂 Task categories (Personal, Work, Shopping, Health, Other)
- 💾 Local Storage persistence
- 📱 Responsive design
- 🎨 Beautiful UI with animations
- 🔄 Sort by date, title, or priority

## 🚀 Installation Steps / इंस्टॉलेशन स्टेप्स

### Prerequisites / आवश्यक गोष्टी
- Node.js (version 14 or higher)
- npm (comes with Node.js)

### Step 1: Install Node.js / Node.js इन्स्टॉल करा

1. Visit [nodejs.org](https://nodejs.org/)
2. Download the LTS version
3. Install it on your computer
4. Verify installation:
```bash
node --version
npm --version
```

### Step 2: Setup Project / प्रोजेक्ट सेटअप करा

1. Navigate to the project folder:
```bash
cd task-manager
```

2. Install dependencies:
```bash
npm install
```

### Step 3: Run the Application / अॅप्लिकेशन रन करा

```bash
npm start
```

The app will open in your browser at `http://localhost:3000`

## 📦 Project Structure

```
task-manager/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── TaskForm.js
│   │   ├── TaskForm.css
│   │   ├── TaskList.js
│   │   ├── TaskList.css
│   │   ├── TaskItem.js
│   │   ├── TaskItem.css
│   │   ├── FilterBar.js
│   │   └── FilterBar.css
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
└── package.json
```

## 🎯 How to Use / कसे वापरायचे

### Adding a Task / टास्क अॅड करणे
1. Click "Add New Task" button
2. Enter task title (required)
3. Add description (optional)
4. Select priority and category
5. Click "Add Task"

### Editing a Task / टास्क एडिट करणे
1. Click the edit icon (✏️) on any task
2. Modify the details
3. Click "Save"

### Deleting a Task / टास्क डिलीट करणे
1. Click the delete icon (🗑️) on any task
2. Confirm deletion

### Filtering Tasks / टास्क फिल्टर करणे
- Use the filter buttons: All, Active, Completed
- Use the search box to find tasks by title or description
- Sort by: Date Created, Title, or Priority

### Completing a Task / टास्क कंप्लीट करणे
- Click the checkbox next to any task

## 🚀 Deployment / डिप्लॉयमेंट

### Build for Production
```bash
npm run build
```

### Deploy to Netlify
1. Create account on [Netlify](https://www.netlify.com/)
2. Drag and drop the `build` folder
3. Your app is live!

### Deploy to Vercel
1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

## 🛠️ Technologies Used

- React 18
- React Hooks (useState, useEffect)
- Local Storage API
- CSS3 with Animations
- ES6+ JavaScript

## 📱 Responsive Design

The application is fully responsive and works on:
- 📱 Mobile phones
- 📱 Tablets
- 💻 Desktops

## 🎨 Features in Detail

### Local Storage
- All tasks are automatically saved to browser's local storage
- Data persists even after closing the browser
- No backend needed

### Task Categories
- Personal (👤)
- Work (💼)
- Shopping (🛒)
- Health (🏥)
- Other (📌)

### Priority Levels
- High (Red) - Urgent tasks
- Medium (Orange) - Normal priority
- Low (Green) - Can wait

## 💡 Tips / टिप्स

1. टास्क लिहताना clear आणि specific रहा
2. Priority नीट सेट करा important tasks साठी
3. Regular tasks complete करत रहा motivation साठी
4. Categories वापरा tasks organize करायला
5. Search feature वापरा specific tasks लवकर शोधण्यासाठी

## 🐛 Troubleshooting

### If app doesn't start:
```bash
# Delete node_modules and reinstall
rm -rf node_modules
npm install
npm start
```

### If tasks don't save:
- Check if browser allows local storage
- Clear browser cache and try again

## 📝 Learning Resources

- [React Documentation](https://react.dev/)
- [React Hooks](https://react.dev/reference/react)
- [JavaScript ES6](https://www.w3schools.com/js/js_es6.asp)

## 🎓 What You'll Learn

1. **React Basics**: Components, JSX, Props
2. **React Hooks**: useState, useEffect
3. **State Management**: Managing complex state
4. **Local Storage**: Browser data persistence
5. **Event Handling**: User interactions
6. **CSS**: Modern styling and animations
7. **Deployment**: Publishing your app online

## 🤝 Contributing

Feel free to fork this project and add your own features!

## 📄 License

This project is open source and available for learning purposes.

---

Made with ❤️ using React

Happy Task Managing! 🎉