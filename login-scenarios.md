# Login Scenarios

## Scenario 1: Successful Login
- **Given** a registered user has a valid email and password
- **When** the user enters their valid email and password on the login page and clicks **Login**
- **Then** the system authenticates the user and redirects them to their dashboard

## Scenario 2: Failed Login (Invalid Password)
- **Given** a registered user is on the login page
- **When** the user enters a valid email with an incorrect password and clicks **Login**
- **Then** the system denies access and displays an error message indicating invalid credentials
