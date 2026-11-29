# UNT-course-management-Project

# UNT Course Manager

CSCE 3420 Internet Programming - Final Project

**Team:** Brian Okekeuche, Eden Johnson, Tharindu Marambage
**Repository:** https://github.com/briano2023/UNT-course-management-Project

UNT Course Manager is a web application that helps UNT students plan their degree. A student can browse the courses for their major, build a semester-by-semester degree path, find course sections, build a weekly schedule that detects time conflicts, and track credits transferred from other schools.

## Features

| Page | What it does |
| --- | --- |
| Login | Sign-in screen shown first (demo login, see below) |
| Home | Profile form for name, major, and year |
| Dashboard | Overview of credits planned, courses in plan, and links to every page |
| Catalog | Search and filter major courses, add or remove courses from the plan |
| Degree Path | Assign planned courses to 8 semesters, credit progress bar out of 120, "Load suggested plan" button |
| Section Browser | Search sections by course, day, and open/closed status, add open sections to the schedule |
| Schedule Manager | Weekly calendar, credit and day totals, red highlighting for time conflicts |
| Credit Transfer | Add transfer courses, set status (Pending, Approved, Rejected), approved credits count toward the degree path |

## Technologies

- HTML, CSS, and JavaScript (no frameworks, no build step)
- Browser `localStorage` for saving the student's profile, plan, schedule, and transfer records
- `sessionStorage` for the demo login
- Git and GitHub for version control

## How to Run

No installation is needed.

1. Clone or download the repository:
   ```
   git clone https://github.com/briano2023/UNT-course-management-Project.git
   ```
2. Open the project folder and double-click `index_login.html` (or open it in any modern browser such as Chrome, Edge, or Firefox).
3. On the login page, enter **any valid email** (for example `student@my.unt.edu`) and **any password with at least 6 characters**, then click Sign In.

This is a demo login: it checks the format of the input but does not check real accounts.

## How to Test

1. **Login validation:** try a password shorter than 6 characters and confirm sign-in is refused. Then sign in with a valid email and password.
2. **Profile:** on Home, enter a name, choose a major and year, and click Save and Continue. The Dashboard should greet you by name.
3. **Catalog:** search for `CSCE`, filter by type and level, and click "+ Add to plan" on a few courses.
4. **Degree Path:** use the dropdown on each course to assign it to a semester, or click "Load suggested plan". Check that the credit bar and semester totals update.
5. **Section Browser:** filter by day and status, then add open sections. Closed sections cannot be added. Sections exist only for CSCE 1030, 1040, 2100, 2110, 3110, MATH 1710, ENGL 1310, and PHYS 1710.
6. **Schedule Manager:** confirm the added sections appear in the weekly calendar. To see a conflict, add `CSCE3110-001` and `MATH1710-002`, which overlap on Tuesday and Thursday. Both turn red and the conflict count increases.
7. **Credit Transfer:** add a transfer course with an invalid credit value (for example 0) and confirm it is rejected. Add a valid one, change its status to Approved, and check that the Degree Path and Dashboard credit totals go up.
8. **Saved data:** refresh the page and confirm the plan, schedule, and transfer records are still there.

To reset all saved data, clear the site's data in your browser settings or run `localStorage.clear()` in the browser console.

## Project Structure

```
index_login.html      Main page (login, dashboard, and all feature pages)
css/style.css         Main styles
css/style_login.css   Login, transfer, and schedule styles
js/data.js            Sample course, semester, and section data
js/app_login.js       Application logic for every page
```

## Notes and Limitations

- Course and section data (`js/data.js`) is **sample data** written by the team. It is not connected to the live UNT catalog or registration system.
- Data is stored in the browser only, so it is not shared between browsers or devices. The original proposal planned a Node.js/Express backend with SQLite; this version does not include one.
- There are no passwords, API keys, or other secrets in this repository.
