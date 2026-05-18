<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal SOP & Tutorial Internal (Mendukung File Besar)</title>
    <!-- Tailwind CSS & FontAwesome -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-slate-50 font-sans text-slate-800">

    <!-- Navbar -->
    <header class="bg-blue-600 text-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-6 py-4 flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center space-x-3">
                <i class="fa-solid fa-book-bookmark text-2xl"></i>
                <h1 class="text-xl font-bold tracking-wide">Hub SOP & Tutorial</h1>
            </div>
            <nav class="flex items-center space-x-2 bg-blue-700 p-1 rounded-lg text-sm sm:text-base">
                <button onclick="switchTab('sop')" id="btn-sop" class="tab-btn px-4 py-2 rounded-md bg-white text-blue-600 font-medium transition shadow-sm">Kumpulan SOP</button>
                <button onclick="switchTab('tutorial')" id="btn-tutorial" class="tab-btn px-4 py-2 rounded-md hover:bg-blue-600 font-medium transition text-white">Tutorial</button>
                <button onclick="switchTab('admin')" id="btn-admin" class="tab-btn hidden px-4 py-2 rounded-md hover:bg-blue-600 font-medium transition text-white bg-amber-600"><i class="fa-solid fa-lock-open mr-1"></i> Panel Admin</button>
            </nav>
            <div>
                <button id="btn-login-toggle" onclick="handleAuthAction()" class="bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold py-2 px-4 rounded-lg transition flex items-center gap-2">
                    <i class="fa-solid fa-user-gear"></i> <span id="login-text">Login Admin</span>
                </button>
            </div>
        </div>
    </header>

    <main class="container mx-auto px-6 py-8 max-w-6xl">
        
        <!-- SECTION 1: KUMPULAN SOP -->
        <section id="section-sop" class="tab-content block">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4">
                <div>
                    <h2 class="text-2xl font-bold text-slate-900">Standard Operating Procedure (SOP)</h2>
                    <p class="text-slate-500 text-sm">Silakan unduh SOP resmi di bawah ini (Mendukung file s.d 50MB, Diperlukan password).</p>
                </div>
                <div class="flex items-center gap-2 w-full md:w-auto">
                    <label class="text-sm font-medium text-slate-600 whitespace-nowrap">Filter Kategori:</label>
                    <select id="filter-sop" onchange="renderData()" class="w-full md:w-48 p-2 bg-white border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></select>
                </div>
            </div>
            <div id="sop-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- SECTION 2: KUMPULAN TUTORIAL -->
        <section id="section-tutorial" class="tab-content hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4">
                <div>
                    <h2 class="text-2xl font-bold text-slate-900">Pusat Tutorial & Edukasi</h2>
                    <p class="text-slate-500 text-sm">Panduan langkah-demi-langkah pengerjaan teknis.</p>
                </div>
                <div class="flex items-center gap-2 w-full md:w-auto">
                    <label class="text-sm font-medium text-slate-600 whitespace-nowrap">Filter Kategori:</label>
                    <select id="filter-tutorial" onchange="renderData()" class="w-full md:w-48 p-2 bg-white border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></select>
                </div>
            </div>
            <div id="tutorial-list" class="grid grid-cols-1 md:grid-cols-2 gap-6"></div>
        </section>

        <!-- SECTION 3: PANEL ADMINISTRATOR -->
        <section id="section-admin" class="tab-content hidden">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                
                <!-- Form Upload -->
                <div class="lg:col-span-2 bg-white rounded-xl shadow-sm border border-slate-200 p-6">
                    <h2 class="text-xl font-bold text-slate-900 mb-4 flex items-center"><i class="fa-solid fa-cloud-arrow-up mr-2 text-blue-600"></i> Upload Konten Baru</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-1">Jenis Konten</label>
                            <select id="upload-type" onchange="updateUploadCategoryDropdown()" class="w-full p-2.5 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none">
                                <option value="sop">SOP (File PDF)</option>
                                <option value="tutorial">Tutorial (Teks)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-1">Pilih Kategori</label>
                            <select id="upload-category" class="w-full p-2.5 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"></select>
                        </div>
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-medium text-slate-700 mb-1">Judul Dokumen / Tutorial</label>
                        <input type="text" id="upload-title" placeholder="Contoh: SOP Klaim Reimbursement" class="w-full p-2.5 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none">
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-medium text-slate-700 mb-1">Deskripsi Singkat</label>
                        <textarea id="upload-desc" rows="2" placeholder="Berikan penjelasan singkat..." class="w-full p-2.5 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"></textarea>
                    </div>

                    <div id="form-file-sop" class="mb-6 block">
                        <label class="block text-sm font-medium text-slate-700 mb-1">Pilih File PDF (Maks. 50MB)</label>
                        <input type="file" id="upload-file" accept=".pdf" class="w-full text-sm text-slate-500 file:mr-4 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100 cursor-pointer">
                    </div>

                    <div id="form-text-tutorial" class="mb-6 hidden">
                        <label class="block text-sm font-medium text-slate-700 mb-1">Isi Langkah Tutorial</label>
                        <textarea id="upload-content" rows="5" placeholder="1. Buka dashboard...&#10;2. Masukkan data..." class="w-full p-2.5 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none font-mono text-sm"></textarea>
                    </div>

                    <button onclick="handleUpload()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2.5 px-4 rounded-lg transition shadow-sm">Simpan Konten</button>
                </div>

                <!-- Manajemen Kategori -->
                <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-6 flex flex-col justify-between">
                    <div>
                        <h2 class="text-xl font-bold text-slate-900 mb-4 flex items-center"><i class="fa-solid fa-tags mr-2 text-amber-500"></i> Kelola Kategori</h2>
                        
                        <div class="mb-4">
                            <label class="block text-sm font-medium text-slate-700 mb-1">Target Penempatan</label>
                            <select id="category-target" class="w-full p-2.5 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                                <option value="sop">Kategori SOP</option>
                                <option value="tutorial">Kategori Tutorial</option>
                            </select>
                        </div>
                        
                        <div class="flex gap-2 mb-6">
                            <input type="text" id="new-category-name" placeholder="Nama kategori baru..." class="flex-1 p-2 border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <button onclick="addCategory()" class="bg-amber-500 hover:bg-amber-600 text-white px-4 py-2 rounded-lg text-sm font-semibold transition shadow-sm">Tambah</button>
                        </div>
                    </div>

                    <div>
                        <h3 class="text-sm font-bold text-slate-500 uppercase tracking-wider mb-2">Daftar Kategori</h3>
                        <div class="border border-slate-100 rounded-lg max-h-60 overflow-y-auto p-2 bg-slate-50">
                            <div id="category-management-list" class="space-y-1"></div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <script>
        const ADMIN_PASSWORD = "ADMIN123";
        const DOWNLOAD_SOP_PASSWORD = "SOPRAHASIA2026";

        let db;
        let isAdmin = sessionStorage.getItem('isAdminLoggedIn') === 'true';

        // Inisialisasi Database IndexedDB
        const request = indexedDB.open("SOP_Portal_DB", 1);

        request.onupgradeneeded = function(e) {
            db = e.target.result;
            if (!db.objectStoreNames.contains("sops")) db.createObjectStore("sops", { keyPath: "id" });
            if (!db.objectStoreNames.contains("tutorials")) db.createObjectStore("tutorials", { keyPath: "id" });
            if (!db.objectStoreNames.contains("categories")) db.createObjectStore("categories", { keyPath: "type" });
        };

        request.onsuccess = function(e) {
            db = e.target.result;
            initDefaultData(() => {
                updateAuthUI();
                renderDropdowns();
                renderData();
            });
        };

        // Fungsi Helper untuk Transaksi Database
        function getStore(storeName, mode) {
            return db.transaction(storeName, mode).objectStore(storeName);
        }

        // Isi Data Default Saat Pertama Kali Dibuka
        function initDefaultData(callback) {
            const catStore = getStore("categories", "readwrite");
            
            // Cek apakah kategori sudah ada
            const checkCats = catStore.get("sop");
            checkCats.onsuccess = function() {
                if (!checkCats.result) {
                    catStore.put({ type: "sop", list: ['Umum', 'HRD', 'IT & Security'] });
                    catStore.put({ type: "tutorial", list: ['Sistem Internal', 'Tools Global'] });

                    const sopStore = getStore("sops", "readwrite");
                    sopStore.put({ id: 1, title: "SOP Keamanan Data Perusahaan", desc: "Prosedur menjaga kredensial.", category: "IT & Security", fileData: "DEMO" });
                    
                    const tutStore = getStore("tutorials", "readwrite");
                    tutStore.put({ id: 1, title: "Cara Koneksi ke VPN Kantor", desc: "Panduan untuk remote working.", category: "Sistem Internal", content: "1. Unduh OpenVPN.\n2. Hubungkan ke vpn.perusahaan.com." });
                }
                callback();
            };
        }

        function updateAuthUI() {
            const btnAdmin = document.getElementById('btn-admin');
            const loginText = document.getElementById('login-text');
            if (isAdmin) {
                btnAdmin.classList.remove('hidden');
                loginText.innerText = "Logout Admin";
            } else {
                btnAdmin.classList.add('hidden');
                loginText.innerText = "Login Admin";
                if(!document.getElementById('section-admin').classList.contains('hidden')) switchTab('sop');
            }
        }

        function handleAuthAction() {
            if (isAdmin) {
                sessionStorage.removeItem('isAdminLoggedIn');
                isAdmin = false;
                alert("Logout Berhasil.");
                updateAuthUI();
                switchTab('sop');
            } else {
                const pass = prompt("Masukkan Password Administrator:");
                if (pass === ADMIN_PASSWORD) {
                    sessionStorage.setItem('isAdminLoggedIn', 'true');
                    isAdmin = true;
                    alert("Login Berhasil!");
                    updateAuthUI();
                    switchTab('admin');
                } else if (pass !== null) alert("Password salah!");
            }
        }

        function switchTab(tabName) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById(`section-${tabName}`).classList.remove('hidden');
            document.querySelectorAll('.tab-btn').forEach(btn => btn.className = "tab-btn px-4 py-2 rounded-md hover:bg-blue-600 font-medium transition text-white");
            
            const activeBtn = document.getElementById(`btn-${tabName}`);
            activeBtn.className = tabName === 'admin' ? "tab-btn px-4 py-2 rounded-md bg-amber-500 text-white font-medium transition shadow-sm" : "tab-btn px-4 py-2 rounded-md bg-white text-blue-600 font-medium transition shadow-sm";
            
            renderDropdowns();
            renderData();
        }

        function renderDropdowns() {
            getStore("categories", "readonly").get("sop").onsuccess = function(e) {
                const catSop = e.target.result ? e.target.result.list : [];
                const filterSop = document.getElementById('filter-sop');
                const curValSop = filterSop.value || 'Semua';
                filterSop.innerHTML = '<option value="Semua">Semua Kategori</option>' + catSop.map(c => `<option value="${c}">${c}</option>`).join('');
                filterSop.value = curValSop;
                
                updateUploadCategoryDropdown();
                renderAdminCategoryManagement();
            };

            getStore("categories", "readonly").get("tutorial").onsuccess = function(e) {
                const catTut = e.target.result ? e.target.result.list : [];
                const filterTut = document.getElementById('filter-tutorial');
                const curValTut = filterTut.value || 'Semua';
                filterTut.innerHTML = '<option value="Semua">Semua Kategori</option>' + catTut.map(c => `<option value="${c}">${c}</option>`).join('');
                filterTut.value = curValTut;
            };
        }

        function updateUploadCategoryDropdown() {
            const type = document.getElementById('upload-type').value;
            getStore("categories", "readonly").get(type).onsuccess = function(e) {
                const catList = e.target.result ? e.target.result.list : [];
                document.getElementById('upload-category').innerHTML = catList.map(c => `<option value="${c}">${c}</option>`).join('');
            };

            if(type === 'sop') {
                document.getElementById('form-file-sop').classList.remove('hidden');
                document.getElementById('form-text-tutorial').classList.add('hidden');
            } else {
                document.getElementById('form-file-sop').classList.add('hidden');
                document.getElementById('form-text-tutorial').classList.remove('hidden');
            }
        }

        function renderAdminCategoryManagement() {
            const target = document.getElementById('category-target').value;
            getStore("categories", "readonly").get(target).onsuccess = function(e) {
                const catList = e.target.result ? e.target.result.list : [];
                document.getElementById('category-management-list').innerHTML = catList.map((cat, idx) => `
                    <div class="flex justify-between items-center bg-white p-2 rounded border border-slate-200 text-sm shadow-xs">
                        <span class="font-medium text-slate-700">${cat}</span>
                        <button onclick="deleteCategory('${target}', ${idx})" class="text-red-500 hover:text-red-700 transition px-1"><i class="fa-solid fa-trash-can"></i></button>
                    </div>
                `).join('');
            };
        }

        document.getElementById('category-target').addEventListener('change', renderAdminCategoryManagement);

        function addCategory() {
            const target = document.getElementById('category-target').value;
            const input = document.getElementById('new-category-name');
            const newCat = input.value.trim();
            if(!newCat) return alert("Nama kategori kosong!");

            const store = getStore("categories", "readwrite");
            store.get(target).onsuccess = function(e) {
                let data = e.target.result;
                if(data.list.includes(newCat)) return alert("Kategori sudah ada!");
                data.list.push(newCat);
                store.put(data);
                input.value = '';
                renderDropdowns();
                alert("Kategori ditambahkan!");
            };
        }

        function deleteCategory(target, index) {
            if(!confirm("Hapus kategori ini?")) return;
            const store = getStore("categories", "readwrite");
            store.get(target).onsuccess = function(e) {
                let data = e.target.result;
                data.list.splice(index, 1);
                store.put(data);
                renderDropdowns();
            };
        }

        function renderData() {
            const activeSopFilter = document.getElementById('filter-sop').value || 'Semua';
            const activeTutFilter = document.getElementById('filter-tutorial').value || 'Semua';

            // Render SOP
            const sopList = document.getElementById('sop-list');
            getStore("sops", "readonly").getAll().onsuccess = function(e) {
                const sops = e.target.result || [];
                const filteredSops = activeSopFilter === 'Semua' ? sops : sops.filter(s => s.category === activeSopFilter);
                
                if(filteredSops.length === 0) {
                    sopList.innerHTML = `<p class="text-slate-400 text-sm col-span-full text-center py-8">Tidak ada dokumen SOP.</p>`;
                } else {
                    sopList.innerHTML = filteredSops.map(sop => `
                        <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-5 flex flex-col justify-between hover:shadow-md transition relative">
                            ${isAdmin ? `<button onclick="deleteContent('sop', ${sop.id})" class="absolute top-3 right-3 text-red-400 hover:text-red-600 text-sm"><i class="fa-solid fa-trash"></i></button>` : ''}
                            <div>
                                <span class="bg-blue-50 text-blue-700 text-xs font-semibold px-2.5 py-0.5 rounded-full border border-blue-100">${sop.category}</span>
                                <h3 class="font-bold text-slate-800 text-base mt-2 mb-1 pr-6">${sop.title}</h3>
                                <p class="text-xs text-slate-500 mb-4">${sop.desc}</p>
                            </div>
                            <button onclick="downloadSOP(${sop.id})" class="w-full text-center bg-slate-100 hover:bg-blue-50 text-blue-600 font-semibold py-2 px-4 rounded-lg transition text-sm flex items-center justify-center gap-2">
                                <i class="fa-solid fa-lock text-xs text-slate-400"></i> Unduh SOP (PDF)
                            </button>
                        </div>
                    `).join('');
                }
            };

            // Render Tutorial
            const tutorialList = document.getElementById('tutorial-list');
            getStore("tutorials", "readonly").getAll().onsuccess = function(e) {
                const tuts = e.target.result || [];
                const filteredTuts = activeTutFilter === 'Semua' ? tuts : tuts.filter(t => t.category === activeTutFilter);
                
                if(filteredTuts.length === 0) {
                    tutorialList.innerHTML = `<p class="text-slate-400 text-sm col-span-full text-center py-8">Tidak ada tutorial.</p>`;
                } else {
                    tutorialList.innerHTML = filteredTuts.map(t => `
                        <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-5 hover:shadow-md transition relative">
                            ${isAdmin ? `<button onclick="deleteContent('tutorial', ${t.id})" class="absolute top-3 right-3 text-red-400 hover:text-red-600 text-sm"><i class="fa-solid fa-trash"></i></button>` : ''}
                            <span class="bg-amber-50 text-amber-700 text-xs font-semibold px-2.5 py-0.5 rounded-full border border-amber-100">${t.category}</span>
                            <h3 class="font-bold text-slate-800 text-base mt-2 mb-1 pr-6">${t.title}</h3>
                            <p class="text-xs text-slate-500 mb-3">${t.desc}</p>
                            <div class="bg-slate-50 p-3 rounded-lg border border-slate-100 text-xs whitespace-pre-line font-mono text-slate-700">${t.content}</div>
                        </div>
                    `).join('');
                }
            };
        }

        function deleteContent(type, id) {
            if(!confirm("Hapus konten ini secara permanen?")) return;
            const storeName = type === 'sop' ? 'sops' : 'tutorials';
            getStore(storeName, "readwrite").delete(id).onsuccess = function() {
                renderData();
            };
        }

        function downloadSOP(id) {
            getStore("sops", "readonly").get(id).onsuccess = function(e) {
                const sop = e.target.result;
                if(!sop) return;

                const inputPassword = prompt("Masukkan password untuk mengunduh SOP:");
                if (inputPassword === null) return;

                if (inputPassword === DOWNLOAD_SOP_PASSWORD) {
                    if (sop.fileData === "DEMO") {
                        alert("Akses diizinkan! (Ini adalah file demo bawaan sistem).");
                    } else {
                        // Proses download file asli dari IndexedDB berbentuk Blob asli
                        const link = document.createElement('a');
                        link.href = URL.createObjectURL(sop.fileData);
                        link.download = `${sop.title}.pdf`;
                        link.click();
                    }
                } else {
                    alert("Password SALAH! Akses ditolak.");
                }
            };
        }

        function handleUpload() {
            const type = document.getElementById('upload-type').value;
            const category = document.getElementById('upload-category').value;
            const title = document.getElementById('upload-title').value.trim();
            const desc = document.getElementById('upload-desc').value.trim();

            if(!title || !desc || !category) return alert("Mohon lengkapi semua kolom!");

            if(type === 'sop') {
                const fileInput = document.getElementById('upload-file');
                if(fileInput.files.length === 0) return alert("Mohon pilih file PDF terlebih dahulu!");
                
                const file = fileInput.files[0];
                
                // Validasi ukuran maks file (misal 50MB)
                if (file.size > 50 * 1024 * 1024) return alert("File terlalu besar! Maksimal 50 MB.");

                // Menyimpan file PDF langsung sebagai objek BLOB ke IndexedDB (Efisien & Cepat)
                const newSop = {
                    id: Date.now(),
                    title: title,
                    desc: desc,
                    category: category,
                    fileData: file // Menyimpan file mentah tanpa convert base64 teks
                };

                getStore("sops", "readwrite").put(newSop).onsuccess = function() {
                    alert("SOP Berhasil Dipublikasikan!");
                    resetForm();
                    switchTab('sop');
                };

            } else {
                const content = document.getElementById('upload-content').value.trim();
                if(!content) return alert("Mohon isi langkah-langkah tutorial!");

                const newTut = {
                    id: Date.now(),
                    title: title,
                    desc: desc,
                    category: category,
                    content: content
                };

                getStore("tutorials", "readwrite").put(newTut).onsuccess = function() {
                    alert("Tutorial Berhasil Dipublikasikan!");
                    resetForm();
                    switchTab('tutorial');
                };
            }
        }

        function resetForm() {
            document.getElementById('upload-title').value = '';
            document.getElementById('upload-desc').value = '';
            document.getElementById('upload-file').value = '';
            document.getElementById('upload-content').value = '';
        }
    </script>
</body>
</html>
