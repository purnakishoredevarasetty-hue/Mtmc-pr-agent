# Mtmc-pr-agent
PR agent for mtmc 


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PR AGENT — MTMC Mayor Daily Reel Desk</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Telugu:wght@400;600;700&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', 'Noto Sans Telugu', sans-serif; background: #f1f5f9; }
    .telugu { font-family: 'Noto Sans Telugu', 'Inter', sans-serif; }
    .reel-frame {
      width: 270px;
      height: 480px;
      border-radius: 28px;
      overflow: hidden;
      position: relative;
      background: linear-gradient(160deg, #0f172a 0%, #1e3a8a 60%, #0f172a 100%);
      box-shadow: 0 20px 40px -15px rgba(15, 23, 42, 0.45);
      border: 6px solid #0f172a;
    }
  </style>
</head>
<body class="text-slate-800">

  <header class="bg-[#0f2b66] text-white sticky top-0 z-30 shadow-md">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-amber-400 text-[#0f2b66] flex items-center justify-center font-extrabold text-lg shadow">
          PR
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-extrabold tracking-tight leading-tight">
            PR AGENT — MTMC Mayor Desk
          </h1>
          <p class="text-[11px] text-blue-200">
            Daily Social Media Reel Workflow • Mangalagiri-Tadepalli Municipal Corporation
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2 text-xs">
        <span id="todayDate" class="bg-blue-900/70 border border-blue-400/30 px-3 py-1.5 rounded-full font-medium"></span>
        <button onclick="resetAllDemo()" class="bg-white/10 hover:bg-white/20 px-3 py-1.5 rounded-lg transition">
          Reset Data
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 py-6 space-y-6">

    <section class="grid grid-cols-2 lg:grid-cols-4 gap-3">
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
        <p class="text-xs font-semibold text-slate-500 uppercase">Today's Posts Done</p>
        <p class="text-2xl font-extrabold text-[#0f2b66] mt-1"><span id="statPosted">0</span> / <span id="statGoal">3</span></p>
        <div class="w-full bg-slate-100 h-2 rounded-full mt-2 overflow-hidden">
          <div id="goalBar" class="bg-emerald-500 h-2 rounded-full transition-all" style="width: 0%"></div>
        </div>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
        <p class="text-xs font-semibold text-slate-500 uppercase">Drafts Ready</p>
        <p id="statReady" class="text-2xl font-extrabold text-amber-600 mt-1">0</p>
        <p class="text-[11px] text-slate-500 mt-1">Approved & ready to upload</p>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
        <p class="text-xs font-semibold text-slate-500 uppercase">Posting Streak</p>
        <p class="text-2xl font-extrabold text-indigo-600 mt-1"><span id="statStreak">1</span> Day</p>
        <p class="text-[11px] text-slate-500 mt-1">Daily consistency tracker</p>
      </div>
      <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
        <p class="text-xs font-semibold text-slate-500 uppercase">Best Posting Slots</p>
        <p class="text-sm font-bold text-slate-800 mt-1">8:30 AM • 1:30 PM • 7:00 PM</p>
        <p class="text-[11px] text-slate-500 mt-1">Peak local reach (IST)</p>
      </div>
    </section>

    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <div class="lg:col-span-7 bg-white rounded-2xl p-5 shadow-sm border border-slate-200 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
          <div>
            <h2 class="text-lg font-bold text-slate-900">1. Create Daily Reel Post</h2>
            <p class="text-xs text-slate-500">Pick a daily template or type your own topic to generate a ready-to-post caption & script.</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button onclick="applyTemplate('morning')" class="text-[11px] font-semibold bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 px-2.5 py-1 rounded-lg">Morning Update</button>
            <button onclick="applyTemplate('work')" class="text-[11px] font-semibold bg-blue-50 text-blue-700 border border-blue-200 hover:bg-blue-100 px-2.5 py-1 rounded-lg">Dev Work</button>
            <button onclick="applyTemplate('evening')" class="text-[11px] font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200 hover:bg-indigo-100 px-2.5 py-1 rounded-lg">Public Connect</button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Reel Title / Headline</label>
            <input id="reelTitle" type="text" placeholder="e.g., Drinking Water Inspection at Ward 12"
              class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none"
              oninput="updatePreview()" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Category</label>
            <select id="reelCategory" onchange="updatePreview()"
              class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none bg-white">
              <option value="Development Works">Development Works</option>
              <option value="Cleanliness & Sanitation">Cleanliness & Sanitation</option>
              <option value="Public Grievance">Public Grievance</option>
              <option value="Civic Announcement">Civic Announcement</option>
              <option value="Cultural / Festival">Cultural / Festival</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Posting Time Slot</label>
            <select id="reelSlot" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl bg-white">
              <option value="08:30 AM">08:30 AM (Morning)</option>
              <option value="01:30 PM">01:30 PM (Afternoon)</option>
              <option value="07:00 PM">07:00 PM (Evening)</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Language</label>
            <select id="reelLang" onchange="generateCaption()" class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl bg-white">
              <option value="bilingual">Telugu + English</option>
              <option value="te">Telugu Only</option>
              <option value="en">English Only</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Upload Cover / Video</label>
            <input id="mediaUpload" type="file" accept="image/*,video/*" onchange="handleMediaUpload(event)"
              class="w-full text-xs text-slate-500 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">Location / Ward Details</label>
          <input id="reelLocation" type="text" placeholder="e.g., Mangalagiri Main Road, Ward 14"
            class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none"
            oninput="updatePreview()" />
        </div>

        <div>
          <div class="flex items-center justify-between mb-1">
            <label class="block text-xs font-semibold text-slate-600">Key Points / Speech Script (30-45 sec Reel)</label>
            <button onclick="generateCaption()" class="text-xs font-bold text-[#0f2b66] hover:underline">
              Auto-Generate Caption & Hashtags
            </button>
          </div>
          <textarea id="reelScript" rows="3" placeholder="Write the short voiceover or key highlights shown in the reel..."
            class="w-full px-3 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none"
            oninput="updatePreview()"></textarea>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1">
            <label class="block text-xs font-semibold text-slate-600">Ready-to-Post Social Caption & Hashtags</label>
            <button onclick="copyText('reelCaption', 'Caption copied! Paste directly into Instagram/Facebook/YouTube.')"
              class="text-xs font-semibold text-emerald-700 hover:underline">
              Copy Caption
            </button>
          </div>
          <textarea id="reelCaption" rows="4" class="w-full px-3 py-2 text-sm telugu border border-slate-300 rounded-xl bg-slate-50 focus:ring-2 focus:ring-blue-500 focus:outline-none"
            oninput="updatePreview()"></textarea>
        </div>

        <div class="flex flex-wrap gap-2 pt-2">
          <button onclick="saveToQueue('Ready')" class="flex-1 bg-[#0f2b66] hover:bg-blue-900 text-white font-bold text-sm py-2.5 px-4 rounded-xl transition shadow">
            + Add to Today's Posting Queue
          </button>
          <button onclick="saveToQueue('Posted')" class="bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm py-2.5 px-4 rounded-xl transition shadow">
            Mark Posted Now
          </button>
        </div>
      </div>

      <div class="lg:col-span-5 flex flex-col items-center bg-white rounded-2xl p-5 shadow-sm border border-slate-200">
        <div class="w-full flex items-center justify-between mb-3">
          <h2 class="text-base font-bold text-slate-900">2. Live 9:16 Reel Preview</h2>
          <span class="text-[11px] font-semibold bg-slate-100 text-slate-600 px-2.5 py-1 rounded-full">Instagram / YT Shorts</span>
        </div>

        <div class="reel-frame flex flex-col justify-between p-4 text-white">
          <img id="previewImg" class="hidden absolute inset-0 w-full h-full object-cover opacity-80" alt="Reel Cover" />
          <video id="previewVideo" class="hidden absolute inset-0 w-full h-full object-cover opacity-85" autoplay muted loop playsinline></video>
          <div class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/20 to-black/40"></div>

          <div class="relative z-10 flex items-center justify-between">
            <span id="prevCategory" class="text-[10px] font-bold uppercase tracking-wider bg-amber-400 text-[#0f2b66] px-2.5 py-1 rounded-full">
              Development Works
            </span>
            <span class="text-[10px] bg-black/50 px-2 py-0.5 rounded-full">MTMC Official</span>
          </div>

          <div class="relative z-10 text-center my-auto px-1">
            <h3 id="prevTitle" class="text-lg font-extrabold leading-snug drop-shadow-md">
              Your Daily Reel Headline Appears Here
            </h3>
            <p id="prevLocation" class="text-[11px] text-amber-300 font-medium mt-1 drop-shadow"></p>
          </div>

          <div class="relative z-10 space-y-2">
            <div class="flex items-center gap-2">
              <div class="w-7 h-7 rounded-full bg-amber-400 text-[#0f2b66] font-extrabold text-[10px] flex items-center justify-center">
                M
              </div>
              <div class="text-left">
                <p class="text-[11px] font-bold leading-none">Mayor MTMC Official</p>
                <p class="text-[9px] text-slate-300">Mangalagiri-Tadepalli</p>
              </div>
            </div>
            <p id="prevCaption" class="text-[11px] text-slate-100 line-clamp-3 telugu leading-relaxed">
              Generate or type your caption to see how it looks on mobile before posting.
            </p>
          </div>
        </div>

        <p class="text-[11px] text-slate-500 mt-3 text-center">
          Tip: Upload a vertical (9:16) photo or video clip above to preview it inside the frame.
        </p>
      </div>
    </section>

    <section class="bg-white rounded-2xl p-5 shadow-sm border border-slate-200 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-lg font-bold text-slate-900">3. Today's Daily Posting Queue</h2>
          <p class="text-xs text-slate-500">All items are saved automatically in your browser. Click Copy, then upload to Instagram, Facebook & YouTube Shorts.</p>
        </div>
        <div class="flex gap-2">
          <button onclick="filterQueue('All')" class="filter-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-[#0f2b66] text-white" data-filter="All">All</button>
          <button onclick="filterQueue('Ready')" class="filter-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700" data-filter="Ready">Ready</button>
          <button onclick="filterQueue('Posted')" class="filter-btn text-xs font-semibold px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700" data-filter="Posted">Posted</button>
        </div>
      </div>

      <div id="queueList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

  </main>

  <div id="toast" class="fixed bottom-5 right-5 bg-slate-900 text-white text-xs font-semibold px-4 py-2.5 rounded-xl shadow-lg opacity-0 pointer-events-none transition-opacity z-50"></div>

  <script>
    const STORAGE_KEY = 'mtmc_pr_agent_daily_v1';
    let currentFilter = 'All';
    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      return {
        streak: 1,
        posts: [
          {
            id: Date.now() - 2000,
            title: 'Morning Sanitation Drive — Ward 10',
            category: 'Cleanliness & Sanitation',
            slot: '08:30 AM',
            location: 'Mangalagiri Town Center',
            caption: 'మంగళగిరి-తాడేపల్లి నగరపాలక సంస్థలో ఈరోజు ఉదయం పారిశుధ్య కార్యక్రమం నిర్వహించాము. మన నగరాన్ని శుభ్రంగా ఉంచుకుందాం!\n\nMorning sanitation drive across Ward 10. Together let us keep Mangalagiri-Tadepalli clean and green. #Mangalagiri #MTMC #CleanCity',
            status: 'Ready'
          },
          {
            id: Date.now() - 1000,
            title: 'Road Repair & Drainage Inspection',
            category: 'Development Works',
            slot: '01:30 PM',
            location: 'Tadepalli Main Road',
            caption: 'తాడేపల్లి ప్రధాన రహదారి మరియు డ్రైనేజీ పనులను పరిశీలించాము. ప్రజలకు ఇబ్బంది లేకుండా వేగంగా పూర్తి చేస్తాము.\n\nInspected ongoing road & drainage works at Tadepalli Main Road for faster completion. #MangalagiriTadepalli #Development #MTMCMayor',
            status: 'Posted'
          }
        ]
      };
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      renderQueue();
      updateStats();
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('opacity-0');
      setTimeout(() => el.classList.add('opacity-0'), 2400);
    }

    function updateStats() {
      const posted = state.posts.filter(p => p.status === 'Posted').length;
      const ready = state.posts.filter(p => p.status === 'Ready').length;
      const goal = 3;
      document.getElementById('statPosted').textContent = posted;
      document.getElementById('statReady').textContent = ready;
      document.getElementById('statStreak').textContent = state.streak || 1;
      const pct = Math.min(100, Math.round((posted / goal) * 100));
      document.getElementById('goalBar').style.width = pct + '%';
    }

    function applyTemplate(type) {
      if (type === 'morning') {
        document.getElementById('reelTitle').value = 'Morning Civic & Cleanliness Update';
        document.getElementById('reelCategory').value = 'Cleanliness & Sanitation';
        document.getElementById('reelSlot').value = '08:30 AM';
        document.getElementById('reelLocation').value = 'Mangalagiri Main Market';
        document.getElementById('reelScript').value = 'Inspected morning garbage collection and drinking water supply with ward staff.';
      } else if (type === 'work') {
        document.getElementById('reelTitle').value = 'CC Road & Drainage Progress Check';
        document.getElementById('reelCategory').value = 'Development Works';
        document.getElementById('reelSlot').value = '01:30 PM';
        document.getElementById('reelLocation').value = 'Tadepalli Ward 18';
        document.getElementById('reelScript').value = 'Reviewed quality and timeline of new road and streetlight works.';
      } else {
        document.getElementById('reelTitle').value = 'Evening Public Grievance Interaction';
        document.getElementById('reelCategory').value = 'Public Grievance';
        document.getElementById('reelSlot').value = '07:00 PM';
        document.getElementById('reelLocation').value = 'MTMC Mayor Office';
        document.getElementById('reelScript').value = 'Met local residents, heard their civic issues, and instructed immediate action.';
      }
      generateCaption();
      updatePreview();
    }

    function generateCaption() {
      const title = document.getElementById('reelTitle').value.trim() || 'Daily Civic Update';
      const loc = document.getElementById('reelLocation').value.trim() || 'Mangalagiri-Tadepalli';
      const script = document.getElementById('reelScript').value.trim() || 'Serving our citizens every single day.';
      const lang = document.getElementById('reelLang').value;

      const tags = '#Mangalagiri #Tadepalli #MTMC #MTMCMayor #CivicUpdate #AndhraPradesh';
      const te = `మంగళగిరి-తాడేపల్లి ప్రజల కోసం నేటి అప్‌డేట్: ${title} (${loc}).\nప్రతి రోజు మీ సేవలో MTMC నగరపాలక సంస్థ.`;
      const en = `${title} at ${loc}.\n${script}\n\nServing the people of Mangalagiri-Tadepalli every day.`;

      let out = '';
      if (lang === 'te') out = `${te}\n\n${tags}`;
      else if (lang === 'en') out = `${en}\n\n${tags}`;
      else out = `${te}\n\n${en}\n\n${tags}`;

      document.getElementById('reelCaption').value = out;
      updatePreview();
    }

    function updatePreview() {
      document.getElementById('prevTitle').textContent =
        document.getElementById('reelTitle').value.trim() || 'Your Daily Reel Headline Appears Here';
      document.getElementById('prevCategory').textContent =
        document.getElementById('reelCategory').value;
      const loc = document.getElementById('reelLocation').value.trim();
      document.getElementById('prevLocation').textContent = loc ? loc : '';
      document.getElementById('prevCaption').textContent =
        document.getElementById('reelCaption').value.trim() || 'Generate or type your caption to see how it looks on mobile before posting.';
    }

    function handleMediaUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const url = URL.createObjectURL(file);
      const img = document.getElementById('previewImg');
      const vid = document.getElementById('previewVideo');
      if (file.type.startsWith('video/')) {
        img.classList.add('hidden');
        vid.src = url;
        vid.classList.remove('hidden');
      } else {
        vid.classList.add('hidden');
        img.src = url;
        img.classList.remove('hidden');
      }
      showToast('Media loaded into 9:16 preview');
    }

    function copyText(id, msg) {
      const text = document.getElementById(id).value;
      if (!text) return showToast('Nothing to copy yet.');
      navigator.clipboard.writeText(text).then(() => showToast(msg || 'Copied!'));
    }

    function copyRaw(text) {
      navigator.clipboard.writeText(text).then(() => showToast('Caption copied! Ready to paste.'));
    }

    function saveToQueue(status) {
      const title = document.getElementById('reelTitle').value.trim();
      const caption = document.getElementById('reelCaption').value.trim();
      if (!title) {
        showToast('Please enter a Reel Title first.');
        return;
      }
      if (!caption) generateCaption();

      state.posts.unshift({
        id: Date.now(),
        title,
        category: document.getElementById('reelCategory').value,
        slot: document.getElementById('reelSlot').value,
        location: document.getElementById('reelLocation').value.trim() || 'MTMC',
        caption: document.getElementById('reelCaption').value.trim(),
        status
      });
      saveState();
      showToast(status === 'Posted' ? 'Marked as Posted!' : 'Added to today\'s queue!');
    }

    function toggleStatus(id) {
      const post = state.posts.find(p => p.id === id);
      if (!post) return;
      post.status = post.status === 'Posted' ? 'Ready' : 'Posted';
      saveState();
    }

    function deletePost(id) {
      state.posts = state.posts.filter(p => p.id !== id);
      saveState();
      showToast('Post removed.');
    }

    function filterQueue(status) {
      currentFilter = status;
      document.querySelectorAll('.filter-btn').forEach(btn => {
        const active = btn.dataset.filter === status;
        btn.className = 'filter-btn text-xs font-semibold px-3 py-1.5 rounded-lg ' +
          (active ? 'bg-[#0f2b66] text-white' : 'bg-slate-100 text-slate-700');
      });
      renderQueue();
    }

    function renderQueue() {
      const container = document.getElementById('queueList');
      const items = currentFilter === 'All'
        ? state.posts
        : state.posts.filter(p => p.status === currentFilter);

      if (!items.length) {
        container.innerHTML = `<div class="col-span-full text-center py-8 text-sm text-slate-400">No posts in this view yet. Add a daily reel above!</div>`;
        return;
      }

      container.innerHTML = items.map(p => {
        const isPosted = p.status === 'Posted';
        const badgeClass = isPosted
          ? 'bg-emerald-100 text-emerald-700'
          : 'bg-amber-100 text-amber-700';
        return `
          <div class="border border-slate-200 rounded-2xl p-4 flex flex-col justify-between gap-3 bg-slate-50/60">
            <div class="space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-full ${badgeClass}">${p.status}</span>
                <span class="text-[11px] font-semibold text-slate-500">${p.slot}</span>
              </div>
              <h3 class="text-sm font-bold text-slate-900 leading-snug">${p.title}</h3>
              <p class="text-[11px] text-slate-500">${p.location} • ${p.category}</p>
              <p class="text-xs text-slate-600 telugu line-clamp-3 bg-white p-2.5 rounded-xl border border-slate-100">${p.caption}</p>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button onclick='copyRaw(${JSON.stringify(p.caption)})' class="flex-1 text-xs font-semibold bg-white border border-slate-300 hover:bg-slate-100 py-1.5 rounded-lg">
                Copy
              </button>
              <button onclick="toggleStatus(${p.id})" class="flex-1 text-xs font-semibold ${isPosted ? 'bg-amber-500 hover:bg-amber-600' : 'bg-emerald-600 hover:bg-emerald-700'} text-white py-1.5 rounded-lg">
                ${isPosted ? 'Move to Ready' : 'Mark Posted'}
              </button>
              <button onclick="deletePost(${p.id})" class="text-xs font-semibold text-rose-600 hover:bg-rose-50 px-2.5 py-1.5 rounded-lg">
                Remove
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function resetAllDemo() {
      localStorage.removeItem(STORAGE_KEY);
      state = loadState();
      saveState();
      showToast('Data reset to default templates.');
    }

    document.getElementById('todayDate').textContent = new Date().toLocaleDateString('en-IN', {
      weekday: 'short', day: 'numeric', month: 'short', year: 'numeric'
    });
    renderQueue();
    updateStats();
  </script>
</body>
</html>
