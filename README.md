<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Management</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <!-- Header Section -->
  <header>
    <div class="container">
      <h1 class="logo">Student Management System</h1>
      <nav>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#students">Students</a></li>
          <li><a href="#addStudent">Add Student</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- Homepage Section -->
  <section id="home" class="home">
    <div class="container">
      <h2>Welcome to the Student Management System</h2>
      <p>Manage student records with ease. Add, view, and update student information.</p>
    </div>
  </section>

  <!-- Student List Section -->
  <section id="students" class="students">
    <div class="container">
      <h2>List of Students</h2>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Department</th>
            <th>Year</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>1</td>
            <td>John Doe</td>
            <td>CSE</td>
            <td>3rd Year</td>
          </tr>
          <tr>
            <td>2</td>
            <td>Jane Smith</td>
            <td>CSE</td>
            <td>2nd Year</td>
          </tr>
          <tr>
            <td>3</td>
            <td>Michael Johnson</td>
            <td>CSE</td>
            <td>1st Year</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- Add Student Form Section -->
  <section id="addStudent" class="addStudent">
    <div class="container">
      <h2>Add New Student</h2>
      <form>
        <label for="studentName">Student Name:</label>
        <input type="text" id="studentName" name="studentName" required>
        
        <label for="department">Department:</label>
        <input type="text" id="department" name="department" required>
        
        <label for="year">Year:</label>
        <input type="text" id="year" name="year" required>
        
        <button type="submit">Add Student</button>
      </form>
    </div>
  </section>

  <!-- Footer Section -->
  <footer>
    <div class="container">
      <p>&copy; 2025 Student Management System | All Rights Reserved</p>
    </div>
  </footer>

</body>
</html>
