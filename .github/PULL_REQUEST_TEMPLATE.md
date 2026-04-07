Add user authentication and role-based access

## Summary
This PR implements user authentication and role-based access control for the extracurricular activities management system.

## Changes Made

### Backend (app.py)
- Added in-memory user database with teacher and student roles
- Implemented `/login` endpoint that returns JWT-like tokens
- Added authentication dependency using FastAPI's HTTPBearer
- Protected signup and unregister endpoints with role-based permissions:
  - Students can only signup themselves
  - Teachers can signup/unregister any student
- Added session management for tokens

### Frontend (index.html, app.js)
- Added login form with username/password fields
- Implemented role-based UI that shows different features for teachers vs students
- Added logout functionality with session clearing
- Teachers see unregister buttons (❌) next to all participants
- Students only see signup functionality for themselves
- Added user info display in header showing current role

### Security Features
- Token-based authentication stored in localStorage
- Role-based access control for API endpoints
- Protected routes that require authentication

## Test Credentials
- **Teacher**: username `teacher1`, password `pass123`
- **Student**: username `student1`, password `student`

## How to Test
1. Start the FastAPI server
2. Open the app - you'll see the login form
3. Login as a teacher to see full management capabilities
4. Login as a student to see limited functionality
5. Try signing up/unregistering with different roles

## Related Issues
Closes #9 (Add user authentication and role-based access)
Addresses parts of #5 (Admin Mode)