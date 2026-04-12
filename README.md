<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026年4月排班系統 - 特別日標記版</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/lz-string/1.4.4/lz-string.min.js"></script>
    <style>
        :root {
            --primary: #4a90e2;
            --morning: #ffeb3b;
            --afternoon: #ff9800;
            --night: #9c27b0;
            --morning-aft: #8bc34a;
            --aft-night: #00bcd4;
            --full: #f44336;
            --highlight: #fff59d;
            --special-day: #ffebee; /* 特別日背景色：淺粉紅 */
            --special-border: #f06292; /* 特別日邊框色：深粉紅 */
        }
        body { font-family: sans-serif; background: #f4f7f6; margin: 20px; }
        .container { max-width: 1100px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        
        .header-grid { display: grid; grid-template-columns: 1fr auto; align-items: start; margin-bottom: 15px; }
        .admin-bar { text-align: right; font-size: 13px; }
        
        .controls { display: flex; gap: 15px; flex-wrap: wrap; margin-bottom: 20px; padding: 15px; background: #eee; border-radius: 5px; align-items: flex-start; }
        
        .search-area { background: #fffde7; padding: 12px; border-radius: 5px; border: 1px solid #fbc02d; flex: 1; min-width: 300px; }
        .checkbox-group { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; max-height: 120px; overflow-y: auto; background: white; padding: 10px; border: 1px solid #ddd; border-radius: 4px; }
        .checkbox-item { display: flex; align-items: center; font-size: 14px; cursor: pointer; background: #f9f9f9; padding: 2px 8px; border-radius: 4px; border: 1px solid #eee; }
        .checkbox-item input { margin-right: 5px; }

        .admin-only { display: none; background: #e3f2fd; padding: 15px; border-radius: 5px; border: 1px solid #2196f3; width: 100%; margin-top: 10px; }
        .member-manage { background: #fff; padding: 10px; border-radius: 5px; border: 1px solid #ccc; margin-bottom: 10px; max-height: 100px; overflow-y: auto; }
        .member-item { display: inline-flex; align-items: center; background: #f1f1f1; padding: 2px 8px; border-radius: 15px; margin: 2px; font-size: 13px; border: 1px solid #ddd; }
        .member-del { color: red; cursor: pointer; font-weight: bold; margin-left: 5px; }

        input, select, button { padding: 8px; border: 1px solid #ccc; border-radius: 4px; margin-top: 5px; }
        .save-btn { background: #28a745; color: white; border: none; font-weight: bold; cursor: pointer; padding: 10px 20px; }
        .add-btn { background: var(--primary); color: white; border: none; cursor: pointer; }
        .login-btn { background: #333; color: white; border: none; cursor: pointer; padding: 5px 10px; }

        .calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 5px; }
        .day-header { background: #333; color: white; text-align: center; padding: 10px; font-weight: bold; }
        
        /* 日期格子與特別日樣式 */
        .day-cell { min-height: 130px; border: 1px solid #ddd; padding: 5px; background: #fff; position: relative; transition: 0.3s; }
        .day-num { font-weight: bold; margin-bottom: 5px; color: #666; }
        
        .special-day-active { 
            background-color: var(--special-day) !important; 
            border: 2px solid var(--special-border) !important;
            box-shadow: inset 0 0 10px rgba(240, 98, 146, 0.1);
        }
        .special-day-active .day-num { color: var(--special-border); font-size: 1.1em; }

        .shift-tag { 
            font-size: 11px; margin-bottom: 3px; padding: 2px 5px; border-radius: 3px; 
            display: flex; justify-content: space-between; align-items: center;
            border-left: 5px solid #333; background: #f8f9fa;
        }
        .del-btn { cursor: pointer; color: red; font-weight: bold; margin-left: 5px; }
        
        .shift-早班 { border-left-color: var(--morning); }
        .shift-午班 { border-left-color: var(--afternoon); }
        .shift-晚班 { border-left-color: var(--night); }
        .shift-早午班 { border-left-color: var(--morning-aft); }
        .shift-午晚班 { border-left-color: var(--aft-night); background: #e0f7fa; }
        .shift-整天班 { border-left-color: var(--full); }

        .match { background: var(--highlight) !important; border: 1px solid #fbc02d; box-shadow: 0 0 8px orange; transform: scale(1.02); z-index: 1; }
        .dim { opacity: 0.1; }
        .unlocked .admin-only { display: block; }
    </style>
</head>
<body id="mainBody">

<div class="container">
    <div class="header-grid">
        <h2>📅 2026年 4月 排班系統</h2>
        <div class="admin-bar">
            <span id="statusText">🔒 唯讀模式</span>
            <input type="password" id="pwInput" placeholder="密碼" style="width:80px">
            <button class="login-btn" onclick="login()">解鎖</button>
        </div>
    </div>

    <div class="controls">
        <div class="search-area">
            <div style="display:flex; justify-content: space-between; align-items: center;">
                <strong>🔍 篩選成員：</strong>
                <div>
                    <button onclick="toggleAllCheckboxes(true)" style="padding:2px 8px; font-size:12px;">全選</button>
                    <button onclick="toggleAllCheckboxes(false)" style="padding:2px 8px; font-size:12px;">清空</button>
                </div>
            </div>
            <div class="checkbox-group" id="searchCheckboxes"></div>
        </div>

        <div class="admin-only" id="adminPanel">
            <strong>👥 名單管理：</strong>
            <div class="member-manage" id="memberListArea"></div>
            <div style="margin-bottom: 15px;">
                <input type="text" id="newMemberName" placeholder="姓名" style="width:120px">
                <button type="button" onclick="addNewMember()">新增</button>
            </div>
            <hr style="border:0; border-top:1px solid #ccc; margin:10px 0;">
            <div style="display: flex; gap: 15px; flex-wrap: wrap; align-items: flex-end;">
                <div><strong>👤 成員：</strong><br><select id="userNameSelect"></select></div>
                <div>
                    <strong>⏰ 班別：</strong><br>
                    <select id="shiftType">
                        <option value="整天班">整天班</option>
                        <option value="早班">早班</option>
                        <option value="午班">午班</option>
                        <option value="晚班">晚班</option>
                        <option value="早午班">早午班</option>
                        <option value="午晚班">午晚班</option>
                    </select>
                </div>
                <div><strong>📅 日期：</strong><br><input type="number" id="targetDay" min="1" max="30" value="1"></div>
                <button class="add-btn" onclick="addShift()">＋ 新增到班表</button>
                <button class="save-btn" onclick="saveAndCopy()">💾 儲存並複製網址</button>
            </div>
        </div>
    </div>

    <div class="calendar-grid" id="calendar"></div>
</div>

<script>
    const MASTER_PW = "snowcat0510";
    const SHIFT_ORDER = { "整天班": 1, "早班": 2, "午班": 3, "晚班": 4, "早午班": 5, "午晚班": 6 };

    let members = ["路可", "小明"];
    let shifts = [];
    let isUnlocked = false;

    window.onload = () => {
        const urlParams = new URLSearchParams(window.location.search);
        const compressed = urlParams.get('z');
        if (compressed) {
            try {
                const data = JSON.parse(LZString.decompressFromEncodedURIComponent(compressed));
                shifts = data.shifts || [];
                members = data.members || ["路可", "小明"];
            } catch(e) { console.error("資料解析錯誤"); }
        }
        updateMemberUI();
        renderCalendar();
    };

    function login() {
        if (document.getElementById('pwInput').value === MASTER_PW) {
            isUnlocked = true;
            document.getElementById('mainBody').classList.add('unlocked');
            document.getElementById('statusText').innerText = "🔓 管理模式";
            document.querySelector('.admin-bar').style.display = 'none';
            updateMemberUI();
            renderCalendar();
        } else { alert("密碼錯誤"); }
    }

    function updateMemberUI() {
        const listArea = document.getElementById('memberListArea');
        listArea.innerHTML = '';
        members.forEach((m, index) => {
            const span = document.createElement('span');
            span.className = 'member-item';
            span.innerHTML = `${m} <span class="member-del" onclick="removeMember(${index})">×</span>`;
            listArea.appendChild(span);
        });
        const userSelect = document.getElementById('userNameSelect');
        userSelect.innerHTML = '';
        members.forEach(m => userSelect.add(new Option(m, m)));
        const checkGroup = document.getElementById('searchCheckboxes');
        const currentlyChecked = Array.from(document.querySelectorAll('.search-ck:checked')).map(ck => ck.value);
        checkGroup.innerHTML = '';
        members.forEach(m => {
            const label = document.createElement('label');
            label.className = 'checkbox-item';
            const isChecked = currentlyChecked.includes(m) ? 'checked' : '';
            label.innerHTML = `<input type="checkbox" class="search-ck" value="${m}" onchange="searchName()" ${isChecked}>${m}`;
            checkGroup.appendChild(label);
        });
    }

    function toggleAllCheckboxes(status) {
        document.querySelectorAll('.search-ck').forEach(ck => ck.checked = status);
        searchName();
    }

    function addNewMember() {
        const name = document.getElementById('newMemberName').value.trim();
        if (name && !members.includes(name)) {
            members.push(name);
            members.sort();
            document.getElementById('newMemberName').value = '';
            updateMemberUI();
        }
    }

    function removeMember(index) {
        if (confirm(`確定移除「${members[index]}」嗎？`)) {
            members.splice(index, 1);
            updateMemberUI();
            renderCalendar();
        }
    }

    function renderCalendar() {
        const grid = document.getElementById('calendar');
        grid.innerHTML = '<div class="day-header">日</div><div class="day-header">一</div><div class="day-header">二</div><div class="day-header">三</div><div class="day-header">四</div><div class="day-header">五</div><div class="day-header">六</div>';
        const startDay = 3; 
        for(let i=0; i<startDay; i++) grid.appendChild(Object.assign(document.createElement('div'), {className:'day-cell'}));

        for(let d=1; d<=30; d++) {
            const cell = document.createElement('div');
            cell.className = 'day-cell';
            cell.innerHTML = `<div class="day-num">${d}</div>`;
            
            const dayShifts = shifts.filter(s => s.day == d).sort((a, b) => (SHIFT_ORDER[a.type] || 99) - (SHIFT_ORDER[b.type] || 99));

            // *** 特別日偵測邏輯 ***
            const isSpecialDay = dayShifts.some(s => s.name.includes("生誕") || s.name.includes("一日"));
            if (isSpecialDay) {
                cell.classList.add('special-day-active');
            }

            dayShifts.forEach(s => {
                const tag = document.createElement('div');
                tag.className = `shift-tag shift-${s.type}`;
                tag.setAttribute('data-name', s.name);
                const delBtn = isUnlocked ? `<span class="del-btn" onclick="removeShift(${s.id})">×</span>` : '';
                tag.innerHTML = `<span>${s.name}(${s.type.substring(0,2)})</span>${delBtn}`;
                cell.appendChild(tag);
            });
            grid.appendChild(cell);
        }
        searchName();
    }

    function addShift() {
        const name = document.getElementById('userNameSelect').value;
        const type = document.getElementById('shiftType').value;
        const day = document.getElementById('targetDay').value;
        if (!name) return alert("請先新增成員！");
        shifts.push({ id: Date.now(), name, type, day: parseInt(day) });
        renderCalendar();
    }

    function removeShift(id) {
        shifts = shifts.filter(s => s.id !== id);
        renderCalendar();
    }

    function searchName() {
        const checkedNames = Array.from(document.querySelectorAll('.search-ck:checked')).map(ck => ck.value);
        const allTags = document.querySelectorAll('.shift-tag');
        if (checkedNames.length === 0) {
            allTags.forEach(t => t.classList.remove('match', 'dim'));
            return;
        }
        allTags.forEach(tag => {
            const name = tag.getAttribute('data-name');
            if (checkedNames.includes(name)) {
                tag.classList.add('match');
                tag.classList.remove('dim');
            } else {
                tag.classList.add('dim');
                tag.classList.remove('match');
            }
        });
    }

    function saveAndCopy() {
        const dataToSave = { shifts: shifts, members: members };
        const compressed = LZString.compressToEncodedURIComponent(JSON.stringify(dataToSave));
        const newURL = `${window.location.origin}${window.location.pathname}?z=${compressed}`;
        window.history.replaceState({path: newURL}, '', newURL);
        navigator.clipboard.writeText(newURL).then(() => alert("儲存成功！"));
    }
</script>
</body>
</html>
