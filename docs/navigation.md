# Navigation Map

| Screen | URL Path |
|---|---|
| Home redirect | `/` |
| Login | `/login` |
| Register | `/register` |
| Task List | `/tasks` |
| New Task | `/tasks/new` |
| Task Detail | `/tasks/:id` |
| Edit Task | `/tasks/:id/edit` |
| Profile | `/profile` |
| Not Found | `*` |

## Navigation Links

- Home (`/`) → Redirects to `/tasks` if signed in, otherwise `/login`.
- Login (`/login`) → Goes to `/tasks` after successful login.
- Register (`/register`) → Goes to `/tasks` after successful registration.
- Task List (`/tasks`) → Can open a task, create a new task, or open the profile.
- New Task (`/tasks/new`) → Returns to `/tasks` after saving or canceling.
- Task Detail (`/tasks/:id`) → Can edit, delete, or return to `/tasks`.
- Edit Task (`/tasks/:id/edit`) → Returns to task details after saving or canceling.
- Profile (`/profile`) → Can return to `/tasks` or log out.
- Not Found (`*`) → Shows a not-found message and a link back to `/tasks`.

## Sign-in Requirements

| Screen | Sign-in Required? |
|---|---|
| Home redirect | No |
| Login | No |
| Register | No |
| Task List | Yes |
| New Task | Yes |
| Task Detail | Yes |
| Edit Task | Yes |
| Profile | Yes |
| Not Found | No |