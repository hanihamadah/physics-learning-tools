# physics-learning-tools

Purpose: public portfolio of Grade 12 physics simulations and adaptive mastery trainers (AMK, Dubai). Live: https://physics-learning-tools.hani-hamadeh.workers.dev/
Stack: static HTML + JS, one folder per tool, root `index.html` is the portfolio page. No build step, no package.json.
Run: `python3 -m http.server 8000` in the repo root, then open http://localhost:8000. Test: open every tool at phone width before pushing.

Locked standards
- Physics: g = 10 m/s². Vi, Vf, Δx, Fg; never W for weight, never u/v for velocities. Carry the notation into variable names, axis labels and legends.
- SOD/IEP accommodations are built into anything student-facing by default.
- Before building a sim: search PhET → oPhysics → The Physics Classroom. Link a match; build only when nothing covers the concept.
- HTML: Tailwind, mobile-first, no localStorage.
- Word: Segoe UI, #BB0000 titles, 11pt body, 1.15 spacing. PDF: ReportLab, cold palette.
