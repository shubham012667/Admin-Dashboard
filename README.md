<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Admin Dashboard</title>
  <style>
    :root {
      --bg-color: #ffffff;
      --text-color: #222222;
      --card-color: #f4f4f4;
    }
    body.dark {
      --bg-color: #1e1e1e;
      --text-color: #e0e0e0;
      --card-color: #2c2c2c;
    }
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      min-height: 100vh;
      display: grid;
      grid-template-columns: 250px 1fr;
      grid-template-rows: 60px 1fr;
      grid-template-areas:
        "sidebar header"
        "sidebar main";
    }
    header {
      grid-area: header;
      background-color: var(--card-color);
      padding: 15px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .sidebar {
      grid-area: sidebar;
      background-color: var(--card-color);
      padding: 20px;
      display: flex;
      flex-direction: column;
    }
    .sidebar h2 {
      margin-bottom: 20px;
    }
    .sidebar a {
      text-decoration: none;
      color: var(--text-color);
      margin: 10px 0;
      padding: 10px;
      border-radius: 4px;
    }
    .sidebar a:hover {
      background-color: #ddd;
    }
    main {
      grid-area: main;
      padding: 20px;
      background-color: var(--bg-color);
      display: grid;
      gap: 20px;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    }
    .card {
      background-color: var(--card-color);
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }
    .theme-toggle {
      background-color: #007bff;
      color: white;
      border: none;
      padding: 8px 14px;
      border-radius: 4px;
      cursor: pointer;
    }
    .theme-toggle:hover {
      background-color: #0056b3;
    }
    @media (max-width: 768px) {
      body {
        grid-template-columns: 1fr;
        grid-template-rows: 60px auto auto;
        grid-template-areas:
          "header"
          "sidebar"
          "main";
      }
    }
  </style>
</head>
<body>
  <aside class="sidebar">
    <h2>Admin</h2>
    <a href="#">Dashboard</a>
    <a href="#">Users</a>
    <a href="#">Reports</a>
    <a href="#">Settings</a>
  </aside>

  <header>
    <h1>Dashboard</h1>
    <button class="theme-toggle" onclick="toggleTheme()">Toggle Theme</button>
  </header>

  <main>
    <div class="card">
      <h3>Total Users</h3>
      <p>1,245</p>
    </div>
    <div class="card">
      <h3>Revenue</h3>
      <p>$12,430</p>
    </div>
    <div class="card">
      <h3>New Signups</h3>
      <p>58 Today</p>
    </div>
    <div class="card">
      <h3>Active Sessions</h3>
      <p>312</p>
    </div>
  </main>

  <script>
    function toggleTheme() {
      document.body.classList.toggle('dark');
    }
  </script>
</body>
</html>
