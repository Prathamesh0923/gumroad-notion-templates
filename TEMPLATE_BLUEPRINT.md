# Notion Template Blueprint — Ultimate Student Productivity System

Follow this step-by-step to build the template in Notion.

---

## PAGE 1: Home Dashboard

Create a new Notion page called "Ultimate Student Productivity System"

### Layout:
- **Header:** Welcome banner with emoji (use 🎓)
- **Quick Links Section (Callout blocks):**
  - 📚 Assignments → links to Assignments DB
  - 📅 Schedule → links to Weekly Schedule
  - 🎯 Goals → links to Goal Tracker
  - 📝 Notes → links to Notes Hub
  - 💰 Budget → links to Budget Tracker
  - 📊 GPA → links to GPA Calculator

### Widgets to embed:
- Embed a clock widget (use indify.co — free)
- Embed a quote widget (use indify.co)
- Embed a countdown to "Next Exam" (use indify.co)

---

## PAGE 2: Assignment Tracker (Database)

Create as a **Full-page Database (Table view)**

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Assignment Name | Title | — |
| Course | Select | Add course names as options |
| Status | Select | Not Started, In Progress, Completed, Late |
| Priority | Select | High, Medium, Low |
| Due Date | Date | — |
| Date Submitted | Date | — |
| Grade | Number | — |
| Notes | Text | — |
| Attachments | Files | — |

### Views to create:
1. **All Assignments** — default table view
2. **Due This Week** — filtered table: Due Date is within this week + Status is not Completed
3. **By Course** — Board view, grouped by Course
4. **Calendar** — Calendar view by Due Date
5. **Completed** — filtered: Status = Completed

---

## PAGE 3: Weekly Schedule

Create as a **Full-page Database (Table view)**

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Activity | Title | — |
| Day | Select | Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday |
| Time | Text | e.g., "9:00 AM - 10:30 AM" |
| Type | Select | Class, Study, Work, Exercise, Free Time, Sleep |
| Location | Text | — |
| Recurring | Checkbox | — |

### Views:
1. **Full Week** — Table grouped by Day
2. **Today** — Filtered by current day
3. **Classes Only** — Filtered: Type = Class

---

## PAGE 4: Goal Tracker (Database)

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Goal | Title | — |
| Category | Select | Academic, Health, Career, Personal, Financial |
| Timeline | Select | This Week, This Month, This Semester, This Year |
| Status | Select | Not Started, In Progress, Achieved |
| Progress | Number (Percent) | — |
| Target Date | Date | — |
| Steps | Text | — |
| Reward | Text | — |

### Views:
1. **All Goals** — Table
2. **By Category** — Board grouped by Category
3. **This Month** — Filtered

---

## PAGE 5: Notes Hub

Create a simple page with **Toggle headings** for each course.

### Structure:
```
📚 Course 1 Name (Toggle)
   └── Lecture 1 — [linked sub-page]
   └── Lecture 2 — [linked sub-page]
   └── Key Formulas — [linked sub-page]

📚 Course 2 Name (Toggle)
   └── ...
```

### Note Sub-page Template:
Create a template button with:
- **Date:** (date property)
- **Topic:** (heading)
- **Key Concepts:** (bulleted list)
- **Summary:** (paragraph)
- **Questions to Review:** (to-do list)
- **Resources:** (bookmarks/links)

---

## PAGE 6: GPA Calculator (Database)

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Course Name | Title | — |
| Semester | Select | Sem 1, Sem 2, Sem 3, etc. |
| Credits | Number | — |
| Grade | Select | A+, A, A-, B+, B, B-, C+, C, C-, D, F |
| Grade Points | Number | — |
| Weighted Points | Formula | Credits × Grade Points |

### Add at bottom of page:
- A callout block with instructions on how to calculate GPA
- Formula: Sum of (Credits × Grade Points) / Total Credits

### Views:
1. **All Courses** — Table
2. **By Semester** — Board grouped by Semester

---

## PAGE 7: Budget Tracker (Database)

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Item | Title | — |
| Amount | Number (Currency) | — |
| Type | Select | Income, Expense |
| Category | Select | Food, Transport, Books, Entertainment, Rent, Other |
| Date | Date | — |
| Payment Method | Select | Cash, Card, UPI, Other |
| Notes | Text | — |

### Views:
1. **All Transactions** — Table sorted by Date (newest first)
2. **This Month** — Filtered by current month
3. **By Category** — Board grouped by Category
4. **Income vs Expense** — Board grouped by Type

---

## PAGE 8: Exam Planner (Database)

### Properties:
| Property Name | Type | Options |
|---|---|---|
| Exam | Title | — |
| Course | Select | — |
| Date | Date | — |
| Study Status | Select | Not Started, Reviewing, Ready, Done |
| Topics to Cover | Text | — |
| Resources | URL | — |
| Confidence Level | Select | Low, Medium, High |

### Views:
1. **Upcoming Exams** — Sorted by date
2. **Calendar** — Calendar view
3. **By Confidence** — Board view

---

## DESIGN TIPS

1. **Color coding:** Use consistent colors for each course everywhere
2. **Icons:** Add emoji icons to every page and database
3. **Cover images:** Use free images from unsplash.com for page covers
4. **Dividers:** Use "---" between sections for clean look
5. **Callout blocks:** Use for tips and important info

---

## HOW TO SHARE AS TEMPLATE

1. Click "Share" on the main dashboard page
2. Click "Publish" tab
3. Turn on "Share to web"
4. Enable "Allow duplicate as template"
5. Copy the link — this is what you'll sell on Gumroad
