# CampusConnect - Smart Student Portal

A responsive, front-end student portal that brings a student's dashboard, subjects, timetable, attendance, assignments, results, notices and profile into one place. Built with HTML5, CSS3, JavaScript, AngularJS and Bootstrap 5.

**Live demo:** [https://pruthvish2708.github.io/Campus-Connect/?utm_source=chatgpt.com](https://pruthvish2708.github.io/Campus-Connect/)

## Features

- **Dashboard:** greeting, attendance and CGPA summary cards, classes, pending assignments, campus notices and a CGPA to percentage converter.
- **Attendance tracker:** subject-wise attendance with an adjustable minimum (75% by default). It shows how many lectures a student can safely miss, or must attend, to stay above the minimum, and includes a what-if simulator and quick present/absent logging.
- **Results and CGPA calculator:** converts each subject's marks into grade points, calculates credit-weighted SGPA and cumulative CGPA from previous semesters, with a printable transcript.
- **Timetable:** interactive weekly timetable with batch (C1 and C2) filtering, live search, automatic highlighting of the current day and class, and a class details popup.
- **Subjects:** faculty, credits, attendance, internal marks and syllabus progress for each subject, with search and filters.
- **Assignments:** add, delete, prioritise, filter and sort assignments, with overdue detection and a completion progress bar.
- **Notices:** searchable, category-filtered notices with read/unread and pin options.
- **Profile:** editable student profile with technical skills.
- **Dark and light theme** on every page, and a layout that adapts to phones, tablets and desktops.

## Tech stack

| Area | Technology |
| --- | --- |
| Structure and styling | HTML5, CSS3, Bootstrap 5, Bootstrap Icons |
| Logic | JavaScript, AngularJS 1.8 |
| Storage | Browser localStorage (assignments, attendance, notices) |
| Hosting | GitHub Pages |

## Project structure

```
index.html            Dashboard
pages/
  subjects.html       Subjects and syllabus progress
  timetable.html      Weekly timetable
  attendance.html     Attendance tracker and calculator
  assignments.html    Assignment manager
  results.html        SGPA and CGPA calculator
  notices.html        Campus notices
  profile.html        Student profile
```

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser. An internet connection is needed because Bootstrap and AngularJS load from a CDN.

## Notes

- This is a front-end project. All data is sample data stored in the page, and there is no backend or login yet.
- Changes you make to assignments, attendance and notices are saved in your browser and stay after a refresh.

## Future improvements

- Backend with Node.js and a database, and student login.
- Faculty view for posting notices and marking attendance.
- Export attendance and results as PDF.

## Author

**Pruthvish Patel** - B.Tech Computer Engineering student, Indus University

- GitHub: [Pruthvish2708](https://github.com/Pruthvish2708)
- LinkedIn: [pruthvish-patel](https://www.linkedin.com/in/pruthvish-patel-88847a25b)
