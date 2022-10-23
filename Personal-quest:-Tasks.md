# Shared setup

- Db context (inherit Identity context)
- User model (for identity)
- Add generic repository and base model
- Db service winth next methods:
  - Init DB (should apply migrations)
  - Save changes
- Add and register save changes filter
- Add DI extesnions
- Setup project startup (Program.cs)

# User base functions

Should be added:
- User service with next functions:
  - Login
  - Register
  - Logout
- User controller with same methods
- Register authorize filter globaly
- Login and register pages

# Quest base functions

Should be added:
- Base model
- Generic repository
- Quest model and its config
- Quest item model and its config
- Quest service with next methods:
  - Create
  - Get 
  - Get all
- Quest controller with same methods
- Quest create, view and view list pages

# Quest change functions

Add next methods to quest service and controller
- Edit 
- Set progress
- Delete

Add edit page.

Add delete and set progress actions to view page.

# Add access validation

Add check is quest created by current user to view, edit, set progress and delete actions.

# Quest approve complition

When total progress reach 100%, show "Approve complition" button at quest view page.

Update quest model with new field "ApproveDate".

Update quest service and controller with new method.

Add checks if quest is approved. When approved edit and set progress shouldn't work and show that quest is completed. 

# Personal quest - Unit tests

Add tests for quest service and quest controller.