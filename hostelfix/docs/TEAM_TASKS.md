# Team Tasks — Even Work Split (4 Members, No File Overlap)

Golden rules:
1. **Oru file = oru owner.** Owner illadha file-a yaarum edit panna koodadhu.
2. Ella member-kum almost same work load (25% each).
3. Vera member file-la change venumna owner kitta sollunga, avanga dhaan edit pannuvanga.

---

## Member 1 — Frontend UI + Demo (25%)
Branch: `feature/frontend-ui`
Own files:
- `frontend/src/components/ComplaintForm.jsx`
- `frontend/src/components/ComplaintList.jsx`
- `frontend/src/styles.css`
- `docs/DEMO_AND_VIVA.md`
Work:
- Complaint form design + empty-field validation message
- Complaint cards, priority/status badges, empty-list message
- Mobile responsive design check
- Demo script + viva points prepare panradhu
Done when: form/list neat-a theriyum, mobile-layum odaiyaadhu, demo flow ready.

## Member 2 — Frontend Integration + Testing (25%)
Branch: `feature/frontend-integration`
Own files:
- `frontend/src/App.jsx`
- `frontend/src/components/Dashboard.jsx`
- `frontend/src/services/api.js`
- `frontend/src/main.jsx`
Work:
- Dashboard counts, search + status/priority/category filter
- Role switcher (Student/Warden/Technician) + button visibility
- API connection, loading/error message display
- Frontend full test: add/search/filter/assign/resolve flow
Done when: ella filter-um work aagum, dashboard counts correct-a maarum.

## Member 3 — Backend Complaint CRUD (25%)
Branch: `feature/complaint-crud`
Own files:
- `backend/src/main/java/com/hostelfix/entity/Complaint.java`
- `backend/src/main/java/com/hostelfix/entity/Enums.java`
- `backend/src/main/java/com/hostelfix/repository/ComplaintRepository.java`
- `backend/src/main/java/com/hostelfix/service/ComplaintService.java`
- `backend/src/main/java/com/hostelfix/controller/ComplaintController.java`
- `backend/src/main/java/com/hostelfix/dto/Dtos.java`
Work:
- Add/list/search/update/delete complaint APIs
- Duplicate complaint check, resolved-edit block, status rules
- API test (browser/Postman): ella endpoint-um response check
Done when: CRUD ellaame work aagum, duplicate error correct-a varum.

## Member 4 — Backend Status, DB, Integration (25%)
Branch: `feature/status-dashboard-db`
Own files:
- `backend/src/main/java/com/hostelfix/entity/Technician.java`
- `backend/src/main/java/com/hostelfix/repository/TechnicianRepository.java`
- `backend/src/main/java/com/hostelfix/controller/TechnicianController.java`
- `backend/src/main/java/com/hostelfix/controller/DashboardController.java`
- `backend/src/main/java/com/hostelfix/config/DataSeeder.java`
- `database/schema.sql`, `database/seed.sql`
- `docs/API.md`, `docs/WORKFLOW_PIPELINE.md`, `README.md`
Work:
- Technician list/add API, dashboard count API, seed data
- Database schema + seed SQL, API contract doc update
- Final integration: ella branch merge check, full app run test
Done when: assign → start → resolve + dashboard counts correct, README ready.

---

## Locked shared files — Member 4 mattum edit pannalam
- `backend/pom.xml`
- `backend/src/main/resources/application.properties`
- `backend/src/main/resources/application-mysql.properties`
- `frontend/package.json`, `frontend/package-lock.json`
- `frontend/vite.config.js`, `frontend/index.html`
- `.github/`, `.gitignore`, `scripts/`
Dependency/config change venumna Member 4 kitta sollunga.

## Tonight time split (ellaarkum same)
- First 30 min: full team API contract + start check (backend/frontend run)
- Next 3 hours: ovvorutharum avanga own files-la work
- Next 1 hour: integration test — add → assign → start → resolve → dashboard
- Last 1 hour: bug fix (own files mattum), demo practice, viva prepare

## Git flow (ella member-um)
```bash
git checkout main
git pull origin main
git checkout -b feature/<unga-branch>   # first time mattum
git status                              # own files mattum change aayirukka check
git add <unga-file-1> <unga-file-2>     # git add . use pannaadhinga
git commit -m "feat: <enna pannen>"
git push -u origin feature/<unga-branch>
```
Apram GitHub-la Pull Request, innoru member review, apram main-la merge.
Merge order: Member 3 → Member 4 → Member 1 → Member 2.
Ovvoru merge-kku apram ellaarum `git pull origin main`.
