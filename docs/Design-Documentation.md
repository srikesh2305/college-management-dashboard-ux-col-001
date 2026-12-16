# College Management Dashboard UI — Design Documentation

**Task ID:** UX-COL-001 · **Student Code:** DAS-UX-001 · **Tool:** Figma
**Figma file:** https://www.figma.com/design/gXTVJyaseE8Or4tjp0ER3a

## Objective
Design a clean, data-rich dashboard that lets college administrators manage students, faculty, courses, departments, attendance, examinations, fees, and analytics from one place, without re-learning the layout on every screen.

## Design Process
1. **Research & planning** — Studied common college-admin tasks (admissions, attendance, fee follow-up, results) and prioritised the 6 high-priority screens first.
2. **Design system** — Set the given palette (Purple #AB47BC, White, Light Gray #F5F5F7, Dark #1A1625), Inter for headings and Poppins for body/data, and reusable components: sidebar, header, KPI cards, tables, badges, buttons, inputs.
3. **Screens** — Built 9 desktop screens on one shared grid: 248px sidebar, 40px content padding, 16px card radius, 24px gutters.
4. **Responsive** — Tablet dashboard (icon-only sidebar, 2-column KPIs) and mobile dashboard + student list (bottom navigation, stacked cards).
5. **Prototype** — Every sidebar item is linked to its screen (72 links) with a dissolve transition, starting from the Main Dashboard flow.

## Key Design Decisions (be ready to explain these)
- **Dark sidebar, light content:** navigation stays visually separate from data; the purple active pill shows "where am I" at a glance.
- **KPI cards first:** admins open the dashboard to answer "how are we doing?" — totals and change vs. last period come before detail.
- **Purple = action, status colors = meaning:** green/amber/red are only used for Active/Pending/Overdue-type states, never decoration, so problems stand out.
- **Tables with zebra rows + status badge in the last column:** fast scanning of long student/fee lists; the eye lands on status last, after identity.
- **Profile panel beside the student table:** selecting a student shows attendance, CGPA, fees, and mentor without leaving the list.
- **Charts are simple bars/progress:** enrollment, attendance, grades, and fee collection are comparison tasks, so bars beat pie charts for accuracy.
- **Mobile uses bottom navigation:** thumb-reachable primary sections; tables become cards because multi-column tables don't fit 390px.

## Screens Delivered
Cover · Design System · Main Dashboard · Student Management · Faculty Management · Course Management · Department Overview · Attendance Tracking · Examination & Results · Fee Management · Reports & Analytics · Tablet Dashboard · Mobile Dashboard · Mobile Students

## Learning Outcomes
Dashboard layout patterns, design tokens and component reuse, data-visualisation choices, responsive adaptation (sidebar → icon rail → bottom nav), and interactive prototyping with linked navigation.

## Submission Checklist Status
- [x] Figma project created with cover + design system pages
- [x] All 9 desktop screens designed
- [x] Interactive prototype (sidebar navigation linked)
- [x] Mobile + tablet responsive designs
- [x] Design documentation (this file)
- [ ] Make Figma link public (Share → Anyone with the link can view)
- [ ] Export 7+ screenshots (desktop + mobile)
- [ ] Record 3–5 min demo video, upload to YouTube
- [ ] Blog post at freeinternships.in/blog/ — title: "College Management Dashboard UI - DAS-UX-001"
- [ ] Add task link (https://www.freeinternships.in/blog/) to Figma + YouTube descriptions
