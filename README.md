<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Admin Dashboard</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      display: flex;
    }
    .sidebar {
      width: 200px;
      background-color: #333;
      color: white;
      padding: 20px;
      height: 100vh;
    }
    .sidebar a {
      display: block;
      color: white;
      text-decoration: none;
      margin: 10px 0;
    }
    .main {
      flex: 1;
      padding: 20px;
    }
    .card {
      background-color: #f4f4f4;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 5px;
    }
  </style>
</head>
<body>

  <div class="sidebar">
    <h2>Admin</h2>
    <a href="#">Dashboard</a>
    <a href="#">Users</a>
    <a href="#">Reports</a>
    <a href="#">Settings</a>
  </div>

  <div class="main">
    <h1>Dashboard</h1>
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
  </div>

</body>
</html>
