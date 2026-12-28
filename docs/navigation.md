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

| Screen | Action / Link Text | Destination Path | After-Action Note |
|---|---|---|---|
| Task List | Click task row | `/tasks/:id` | Opens selected task |
| Task List | Click "New Task" | `/tasks/new` | Opens new task form |
| Task List | Click "Profile" | `/profile` | Opens profile |
| Task Detail | Click "Edit" | `/tasks/:id/edit` | Opens edit form |
| Task Detail | Click "Delete" | `/tasks` | Deletes task and returns to task list |
| Task Detail | Click "Back / Close" | `/tasks` | Returns to task list |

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

## Protected Route Behavior

- If a signed-out user tries to access `/tasks`, redirect them to `/login`.
- If a signed-out user tries to access `/tasks/123`, redirect them to `/login`.
- After successfully logging in, redirect the user to `/tasks`.
- Signed-in users can access all protected screens.