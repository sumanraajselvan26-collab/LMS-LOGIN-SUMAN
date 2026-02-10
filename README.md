<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LiteLMS | Managed UI</title>
    <style>
        :root {
            /* Mild Colorful Palette */
            --bg: #f0f4f8; --card: #ffffff; --txt: #1e293b; --acc: #6366f1;
            --sb: 240px; --tr: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --dash-1: #e0e7ff; --dash-2: #fef3c7; --dash-3: #d1fae5; --dash-4: #ffedd5;
        }
        .dark {
            --bg: #0f172a; --card: #1e293b; --txt: #f1f5f9; --acc: #818cf8;
            --dash-1: #312e81; --dash-2: #78350f; --dash-3: #064e3b; --dash-4: #7c2d12;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', 'Segoe UI', sans-serif; }
        body { background: var(--bg); color: var(--txt); transition: var(--tr); overflow-x: hidden; }
        
        .app-wrapper { display: flex; min-height: 100vh; }
        
        .sidebar {
            width: var(--sb); background: var(--card); border-right: 1px solid rgba(0,0,0,0.05);
            padding: 2rem; position: fixed; height: 100vh; transition: var(--tr); z-index: 1000;
        }
        .sidebar.collapsed { transform: translateX(-100%); }
        
        .main-content { margin-left: var(--sb); flex: 1; padding: 2rem; transition: var(--tr); }
        .main-content.expanded { margin-left: 0; }
        
        .card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; }
        .card { 
            background: var(--card); padding: 1.5rem; border-radius: 16px; 
            box-shadow: 0 10px 15px -3px rgba(0,0,0,0.05); border: 1px solid rgba(0,0,0,0.03);
            transition: transform 0.2s ease;
        }
        .card:hover { transform: translateY(-4px); }
        
        .btn { 
            padding: 0.6rem 1.2rem; border-radius: 10px; border: none; cursor: pointer; 
            font-weight: 600; transition: 0.2s; background: var(--acc); color: white;
            box-shadow: 0 4px 6px -1px rgba(99, 102, 241, 0.3);
        }
        .btn:hover { opacity: 0.9; transform: scale(1.02); }
        .btn:disabled { background: #94a3b8; box-shadow: none; cursor: not-allowed; }
        
        .badge { padding: 0.4rem 0.9rem; border-radius: 8px; font-size: 0.7rem; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; }
        .active { background: #dcfce7; color: #15803d; } 
        .pending { background: #fef9c3; color: #a16207; } 
        .late { background: #fee2e2; color: #b91c1c; }
        
        .alert { 
            position: fixed; top: 20px; right: 20px; background: #1e293b; 
            color: white; padding: 1rem 1.5rem; border-radius: 12px; z-index: 9999; 
            box-shadow: 0 20px 25px -5px rgba(0,0,0,0.2); animation: slideIn 0.4s ease;
            border-left: 4px solid var(--acc);
        }
        @keyframes slideIn { from { transform: translateX(120%); } }
        
        .nav-link { 
            display: flex; align-items: center; padding: 0.8rem 1rem; color: #64748b; 
            text-decoration: none; border-radius: 12px; margin-bottom: 0.5rem; font-weight: 500;
        }
        .nav-link:hover { background: #f1f5f9; color: var(--acc); }
        .nav-link.active-link { background: var(--acc); color: white; }
        
        input { 
            width: 100%; padding: 0.8rem 1rem; margin: 0.5rem 0; border-radius: 12px; 
            border: 2px solid #e2e8f0; background: var(--card); color: var(--txt); outline: none;
        }
        input:focus { border-color: var(--acc); }
        .hidden { display: none !important; }

        /* Colorful States for Dashboard */
        .stat-1 { background: var(--dash-1); }
        .stat-2 { background: var(--dash-2); }
        .stat-3 { background: var(--dash-3); }
        .stat-4 { background: var(--dash-4); }
    </style>
</head>
<body>

    <div id="notifs"></div>

    <section id="login-pg" class="app-wrapper" style="justify-content:center; align-items:center; background: linear-gradient(135deg, #6366f1 0%, #3f7dcf 100%);">
        <div class="card" style="width: 360px; padding: 2.5rem;">
            <h2 style="margin-bottom: 0.5rem; text-align: center;">Welcome</h2>
            <p style="color: #64748b; font-size: 0.9rem; margin-bottom: 1.5rem; text-align: center;">Log in to access your courses</p>
            <input id="un" placeholder="Username">
            <input id="pw" type="password" placeholder="Password">
            <button class="btn" onclick="login()" style="width: 100%; margin-top: 1rem;">Sign In</button>
        </div>
    </section>

    <div id="app" class="app-wrapper hidden">
        <aside class="sidebar" id="sb">
            <h2 style="color: var(--acc); margin-bottom: 2rem; display: flex; align-items: center; gap: 10px;">
                <span style="background: var(--acc); color: white; padding: 5px 10px; border-radius: 8px;">U</span> UniLMS
            </h2>
            <nav>
                <a href="#" class="nav-link active-link" onclick="render('dash', this)">📊 Dashboard</a>
                <a href="#" class="nav-link" onclick="render('courses', this)">📚 Courses</a>
                <a href="#" class="nav-link" onclick="render('ass', this)">📝 Assignments</a>
                <a href="#" class="nav-link" onclick="render('prof', this)">👤 Profile</a>
            </nav>
            <button onclick="toggleTheme()" class="btn" style="position: absolute; bottom: 20px; width: calc(100% - 4rem); background: transparent; border: 2px solid #e2e8f0; color: var(--txt); box-shadow: none;">🌓 Toggle Theme</button>
        </aside>

        <main class="main-content" id="mc">
            <header style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 2rem;">
                <button onclick="toggleSB()" class="btn" style="background: var(--card); color: var(--txt); box-shadow: none; border: 1px solid #e2e8f0;">☰</button>
                <h2 id="v-title" style="font-weight: 700;">Overview</h2>
                <div style="width: 40px; height: 40px; border-radius: 50%; background: var(--acc); border: 3px solid white;"></div>
            </header>
            <div id="v-cnt"></div>
        </main>
    </div>

    <script>
        const DATA = {
            stats: [
                { label: 'Courses', val: 6, color: 'stat-1' },
                { label: 'Pending', val: 3, color: 'stat-2' },
                { label: 'Attendance', val: '94%', color: 'stat-3' },
                { label: 'GPA', val: '3.92', color: 'stat-4' }
            ],
            courses: [
                { id: 1, name: 'Advanced JavaScript', status: 'Active', inst: 'Dr. Smith' },
                { id: 2, name: 'UI/UX Design', status: 'Completed', inst: 'Prof. Miller' },
                { id: 3, name: 'Data Structures', status: 'Active', inst: 'Dr. Lee' }
            ],
            ass: [
                { id: 101, title: 'DOM Manipulation', due: 'Feb 15, 2026', status: 'Pending' },
                { id: 102, title: 'CSS Layouts', due: 'Jan 20, 2026', status: 'Late' }
            ],
            profile: { name: 'Alex Student', email: 'alex@university.edu' }
        };

        const notify = (m) => {
            const h = document.getElementById('notifs');
            const a = document.createElement('div');
            a.className = 'alert'; a.textContent = m;
            h.appendChild(a);
            setTimeout(() => a.remove(), 3000);
        };

        const login = () => {
            if(un.value && pw.value) {
                document.getElementById('login-pg').style.display = 'none';
                document.getElementById('app').classList.remove('hidden');
                notify(`Welcome back, ${un.value}!`);
                render('dash');
            } else notify("Please fill all fields");
        };

        const toggleSB = () => {
            sb.classList.toggle('collapsed');
            mc.classList.toggle('expanded');
        };

        const toggleTheme = () => {
            const d = document.body.classList.toggle('dark');
            localStorage.setItem('theme', d ? 'dark' : 'light');
        };

        if(localStorage.getItem('theme') === 'dark') document.body.classList.add('dark');

        const render = (v, el) => {
            if(el) {
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active-link'));
                el.classList.add('active-link');
            }
            const cnt = document.getElementById('v-cnt');
            const tit = document.getElementById('v-title');
            cnt.innerHTML = "";

            if (v === 'dash') {
                tit.textContent = "Student Dashboard";
                cnt.innerHTML = `<div class="card-grid">
                    ${DATA.stats.map(s => `
                        <div class="card ${s.color}">
                            <small style="opacity: 0.7; font-weight: bold;">${s.label}</small>
                            <h2 style="margin-top: 5px;">${s.val}</h2>
                        </div>`).join('')}
                </div>`;
            } else if (v === 'courses') {
                tit.textContent = "Enrolled Courses";
                cnt.innerHTML = `
                    <input type="text" oninput="filterC(this.value)" placeholder="🔍 Search your courses...">
                    <div class="card-grid" id="c-grid" style="margin-top: 1rem;">
                        ${DATA.courses.map(c => `
                            <div class="card">
                                <h4 style="margin-bottom: 5px;">${c.name}</h4>
                                <p style="font-size: 0.85rem; color: #64748b; margin-bottom: 1.5rem;">Instructor: ${c.inst}</p>
                                <span class="badge ${c.status.toLowerCase()}">${c.status}</span>
                            </div>`).join('')}
                    </div>`;
            } else if (v === 'ass') {
                tit.textContent = "Assignments";
                cnt.innerHTML = DATA.ass.map(a => `
                    <div class="card" style="margin-bottom:1rem; display:flex; justify-content:space-between; align-items:center">
                        <div>
                            <strong style="display:block; margin-bottom: 4px;">${a.title}</strong>
                            <small style="color: #64748b;">📅 Deadline: ${a.due}</small>
                        </div>
                        <div style="display:flex; align-items:center; gap: 1rem;">
                            <span class="badge ${a.status.toLowerCase()}">${a.status}</span>
                            <button class="btn" onclick="submitA(${a.id}, this)" ${a.status !== 'Pending' ? 'disabled' : ''}>
                                ${a.status === 'Submitted' ? 'Done' : 'Submit'}
                            </button>
                        </div>
                    </div>`).join('');
            } else if (v === 'prof') {
                tit.textContent = "User Profile";
                cnt.innerHTML = `
                    <div class="card" style="max-width:400px; text-align: center;">
                        <div style="width: 80px; height: 80px; background: var(--dash-1); border-radius: 50%; margin: 0 auto 1rem; display: flex; align-items: center; justify-content: center; font-size: 2rem;">🎓</div>
                        <h3>${DATA.profile.name}</h3>
                        <p style="color: #64748b; margin-bottom: 1.5rem;">${DATA.profile.email}</p>
                        <button class="btn" style="width: 100%;" onclick="notify('Settings disabled in demo.')">Account Settings</button>
                    </div>`;
            }
        };

        window.filterC = (q) => {
            const grid = document.getElementById('c-grid');
            grid.innerHTML = DATA.courses
                .filter(c => c.name.toLowerCase().includes(q.toLowerCase()))
                .map(c => `
                    <div class="card">
                        <h4>${c.name}</h4>
                        <p style="font-size: 0.85rem; color: #64748b; margin-bottom: 1.5rem;">${c.inst}</p>
                        <span class="badge ${c.status.toLowerCase()}">${c.status}</span>
                    </div>`).join('');
        };

        window.submitA = (id, b) => {
            DATA.ass.find(a => a.id === id).status = "Submitted";
            notify("Great job! Assignment Submitted.");
            render('ass');
        };
    </script>
</body>
</html>
