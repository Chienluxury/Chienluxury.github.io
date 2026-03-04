# Chienluxury.github.io
Booki-trang sách hồng
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bookie · trang sách hồng</title>
    <!-- Font & icon (Font Awesome) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        body {
            background-color: #fff8fc; /* hồng cực nhạt */
            color: #5e4b5b;
        }

        /* toàn bộ trang đều dịu dàng */
        a {
            text-decoration: none;
            color: inherit;
        }

        /* thanh điều khiển */
        .navbar {
            background: #ffe4ec; /* hồng phấn */
            padding: 1rem 2rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 4px 12px rgba(255, 200, 220, 0.3);
            border-bottom: 1px solid #ffd9e2;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 300;
            letter-spacing: 2px;
            color: #b3708a;
        }
        .logo i {
            color: #d68e9e;
            margin-right: 6px;
        }

        .nav-links {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
        }

        .nav-item {
            position: relative;
            cursor: pointer;
            font-weight: 500;
            padding: 0.5rem 0;
            color: #7a5a6a;
            border-bottom: 2px solid transparent;
            transition: 0.2s;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .nav-item i {
            font-size: 0.9rem;
            color: #c88b9d;
        }
        .nav-item:hover {
            color: #aa6f83;
            border-bottom-color: #f6a7b9;
        }

        /* dropdown menu (dùng cho thể loại, giáo dục) */
        .dropdown-content {
            display: none;
            position: absolute;
            top: 2.2rem;
            left: 0;
            background: #fff1f5;
            min-width: 200px;
            box-shadow: 0 10px 20px rgba(230, 170, 190, 0.25);
            border-radius: 18px;
            padding: 0.75rem 0;
            z-index: 10;
            border: 1px solid #ffdde6;
        }
        .dropdown-content a {
            display: block;
            padding: 0.6rem 1.5rem;
            font-size: 0.95rem;
            color: #7c5b68;
            transition: 0.2s;
        }
        .dropdown-content a:hover {
            background: #ffe2ed;
            color: #a65474;
        }
        .nav-item:hover .dropdown-content {
            display: block;
        }

        /* phần chính */
        .main-container {
            max-width: 1300px;
            margin: 2rem auto;
            padding: 0 2rem;
        }

        /* đăng nhập / tạo tài khoản */
        .login-section {
            background: #ffeef3;
            border-radius: 40px;
            padding: 1.8rem 2.5rem;
            margin-bottom: 3rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            box-shadow: 0 6px 16px #ffd9e4;
            border: 1px solid #ffccda;
        }
        .greeting {
            display: flex;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        .avatar-lg {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: #fdcfdc;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            color: #a75373;
            border: 3px solid white;
        }
        .user-info h3 {
            font-weight: 400;
            color: #9d6179;
        }
        .user-info p {
            color: #c28299;
            font-size: 0.95rem;
        }
        .login-btn {
            background: white;
            border: none;
            padding: 0.8rem 2.2rem;
            border-radius: 40px;
            font-size: 1.1rem;
            color: #b9708a;
            font-weight: 600;
            box-shadow: 0 4px 8px #ffbfd0;
            cursor: pointer;
            transition: 0.2s;
            border: 1px solid #ffb7c8;
        }
        .login-btn i {
            margin-right: 8px;
            color: #dd8ea4;
        }
        .login-btn:hover {
            background: #fff2f7;
            box-shadow: 0 8px 14px #ffb0c2;
        }

        /* modal đăng nhập/ đăng ký */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(245, 210, 220, 0.6);
            backdrop-filter: blur(3px);
            align-items: center;
            justify-content: center;
            z-index: 100;
        }
        .modal-card {
            background: #fff4f9;
            max-width: 380px;
            width: 90%;
            padding: 2rem 2rem 2.5rem;
            border-radius: 48px;
            box-shadow: 0 20px 30px #f3bfd0;
            border: 2px solid #ffe2ec;
            text-align: center;
        }
        .modal-card h2 {
            color: #ba7a91;
            font-weight: 350;
            margin-bottom: 1.5rem;
        }
        .modal-card input, .modal-card select {
            width: 100%;
            padding: 0.9rem 1.2rem;
            margin: 0.5rem 0;
            border: 1px solid #fec7d6;
            border-radius: 60px;
            background: white;
            font-size: 1rem;
            outline: none;
        }
        .modal-card input:focus {
            border-color: #faa5bd;
        }
        .modal-actions {
            display: flex;
            gap: 12px;
            margin-top: 1.5rem;
        }
        .modal-actions button {
            flex: 1;
            padding: 0.8rem;
            border: none;
            border-radius: 50px;
            background: #fdcfdd;
            color: #7d5365;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
        }
        .modal-actions button:last-child {
            background: #ffdfe9;
            color: #a55474;
        }
        .modal-actions button:hover {
            background: #feb8cf;
        }
        .close-btn {
            float: right;
            font-size: 1.6rem;
            cursor: pointer;
            color: #c18b9d;
        }

        /* trang chủ: sách hot */
        .hot-books {
            margin-top: 30px;
        }
        .section-title {
            font-size: 2rem;
            font-weight: 300;
            color: #b77c93;
            margin-bottom: 2rem;
            border-left: 8px solid #fbc1d2;
            padding-left: 1.5rem;
        }
        .book-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 2rem;
        }
        .book-card {
            background: #ffecf1;
            border-radius: 32px;
            padding: 1.6rem 1.2rem 1.2rem;
            transition: 0.25s;
            border: 1px solid #ffd6e2;
            box-shadow: 0 6px 12px #ffd3e0;
        }
        .book-card:hover {
            transform: translateY(-5px);
            background: #ffe9f0;
        }
        .book-cover {
            width: 100%;
            aspect-ratio: 2/3;
            background: #fccfdb;
            border-radius: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.8rem;
            color: #b95e7e;
            margin-bottom: 1rem;
            border: 2px dashed #ffb3c8;
        }
        .book-title {
            font-weight: 600;
            font-size: 1.2rem;
            margin-bottom: 5px;
            color: #7d5069;
        }
        .book-desc {
            color: #a77388;
            font-size: 0.9rem;
            line-height: 1.4;
            margin: 10px 0;
        }
        .hot-tag {
            display: inline-block;
            background: #ffb7cb;
            padding: 0.2rem 1rem;
            border-radius: 40px;
            color: white;
            font-size: 0.75rem;
            letter-spacing: 1px;
        }

        /* trang nội dung động (hiển thị khi chọn menu) */
        .content-panel {
            background: #ffecf2d6;
            border-radius: 50px;
            padding: 2rem 2.5rem;
            margin: 2rem 0;
            border: 1px solid #ffc9d9;
            backdrop-filter: blur(2px);
        }
        .category-books, .grade-books, .shopping-books, .events-list, .account-detail {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        .book-item {
            display: flex;
            align-items: center;
            gap: 2rem;
            background: #fff3f8;
            border-radius: 40px;
            padding: 1rem 2rem;
            border: 1px solid #ffc9da;
        }
        .mini-cover {
            width: 50px; height: 70px;
            background: #fdcedc;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
        }
        .event-item {
            background: #fff1f6;
            border-radius: 30px;
            padding: 1.4rem 2rem;
            border-left: 12px solid #fbb5cb;
        }
        .account-detail {
            align-items: center;
            text-align: center;
        }
        .avatar-edit {
            width: 100px; height: 100px;
            border-radius: 50%;
            background: #fad1df;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            color: #a14468;
            border: 4px solid white;
            margin: 0 auto;
        }
        .hidden {
            display: none;
        }
        .footer-info {
            text-align: center;
            margin-top: 4rem;
            color: #b6879b;
        }
    </style>
</head>
<body>
    <!-- Thanh điều khiển (navbar) -->
    <nav class="navbar">
        <div class="logo"><i class="fa-solid fa-book-open"></i> Bookie</div>
        <div class="nav-links">
            <!-- Trang chủ -->
            <a href="#" class="nav-item" onclick="showPage('home'); return false;"><i class="fa-solid fa-house"></i> Trang chủ</a>
            
            <!-- Thể loại dropdown -->
            <div class="nav-item">
                <i class="fa-solid fa-list"></i> Thể loại <i class="fa-solid fa-chevron-down"></i>
                <div class="dropdown-content">
                    <a href="#" onclick="showCategory('văn học'); return false;">📖 Văn học</a>
                    <a href="#" onclick="showCategory('kinh dị'); return false;">👻 Kinh dị</a>
                    <a href="#" onclick="showCategory('lãng mạn'); return false;">🌸 Lãng mạn</a>
                    <a href="#" onclick="showCategory('khoa học'); return false;">🔬 Khoa học</a>
                </div>
            </div>

            <!-- Giáo dục dropdown (lớp 1-12) -->
            <div class="nav-item">
                <i class="fa-solid fa-graduation-cap"></i> Giáo dục <i class="fa-solid fa-chevron-down"></i>
                <div class="dropdown-content">
                    <a href="#" onclick="showGrade('lop1'); return false;">🧒 Lớp 1</a>
                    <a href="#" onclick="showGrade('lop2'); return false;">👧 Lớp 2</a>
                    <a href="#" onclick="showGrade('lop3'); return false;">🧑 Lớp 3</a>
                    <a href="#" onclick="showGrade('lop4'); return false;">👦 Lớp 4</a>
                    <a href="#" onclick="showGrade('lop5'); return false;">👩 Lớp 5</a>
                    <a href="#" onclick="showGrade('lop6'); return false;">🧑 Lớp 6</a>
                    <a href="#" onclick="showGrade('lop7'); return false;">👧 Lớp 7</a>
                    <a href="#" onclick="showGrade('lop8'); return false;">👦 Lớp 8</a>
                    <a href="#" onclick="showGrade('lop9'); return false;">🧒 Lớp 9</a>
                    <a href="#" onclick="showGrade('lop10'); return false;">👩 Lớp 10</a>
                    <a href="#" onclick="showGrade('lop11'); return false;">🧑 Lớp 11</a>
                    <a href="#" onclick="showGrade('lop12'); return false;">👨 Lớp 12</a>
                </div>
            </div>

            <!-- Mua sắm -->
            <a href="#" class="nav-item" onclick="showShopping(); return false;"><i class="fa-solid fa-cart-shopping"></i> Mua sắm</a>
            <!-- Sự kiện -->
            <a href="#" class="nav-item" onclick="showEvents(); return false;"><i class="fa-regular fa-calendar"></i> Sự kiện</a>
            <!-- Tài khoản -->
            <a href="#" class="nav-item" onclick="showAccount(); return false;"><i class="fa-regular fa-user"></i> Tài khoản</a>
        </div>
    </nav>

    <!-- Phần đăng nhập / tài khoản (luôn hiển thị phía trên) -->
    <div class="main-container">
        <div class="login-section" id="loginSection">
            <div class="greeting">
                <div class="avatar-lg" id="headerAvatar">🌸</div>
                <div class="user-info" id="headerUserInfo">
                    <h3>Chào bạn, <span id="displayName">Book Lover</span>!</h3>
                    <p id="displayBio">hãy đăng nhập để cá nhân hóa</p>
                </div>
            </div>
            <button class="login-btn" id="openLoginBtn"><i class="fa-regular fa-user"></i> Đăng nhập / Đăng ký</button>
        </div>

        <!-- Modal đăng nhập/ tạo tài khoản -->
        <div class="modal" id="loginModal">
            <div class="modal-card">
                <span class="close-btn" id="closeModalBtn">&times;</span>
                <h2><i class="fa-regular fa-id-card"></i> Tài khoản Bookie</h2>
                <input type="text" id="inputName" placeholder="Tên của bạn" value="Ngọc Hồng">
                <input type="text" id="inputNick" placeholder="Biệt danh" value="Rosie">
                <select id="inputGender">
                    <option value="Nữ">👩 Nữ</option>
                    <option value="Nam">👨 Nam</option>
                    <option value="Khác">🌈 Khác</option>
                </select>
                <input type="text" id="inputAvatar" placeholder="Avatar (emoji hoặc ký tự)" value="🌸">
                <div class="modal-actions">
                    <button id="saveAccountBtn"><i class="fa-regular fa-floppy-disk"></i> Lưu</button>
                    <button id="cancelModalBtn">Đóng</button>
                </div>
            </div>
        </div>

        <!-- Khu vực hiển thị nội dung động (trang chủ, thể loại, giáo dục, mua sắm, sự kiện, tài khoản) -->
        <div id="dynamicContent">
            <!-- Trang chủ mặc định sẽ được load bằng JavaScript -->
        </div>
    </div>

    <div class="footer-info">🌷 những trang sách dịu dàng – Bookie 2026</div>

    <script>
        (function() {
            // ----- DỮ LIỆU NGƯỜI DÙNG HIỆN TẠI -----
            let currentUser = {
                name: 'Ngọc Hồng',
                nick: 'Rosie',
                gender: 'Nữ',
                avatar: '🌸'
            };

            // ----- DỮ LIỆU SÁCH MẪU -----
            const books = {
                // hot
                hot: [
                    { title: 'Màu tím hoa sim', desc: 'Tình yêu thời chiến – bestseller 2025', cover: '🪻', price: 145000 },
                    { title: 'Rừng học trò', desc: 'Tuổi thơ trong veo, lọt top hot 2026', cover: '🌲', price: 99000 },
                    { title: 'Nhà giả kim (tái bản)', desc: 'Phiên bản đặc biệt – ốp hồng', cover: '🔮', price: 120000 },
                    { title: 'Đắc nhân tâm (bản giới hạn)', desc: 'Sách kỹ năng bán chạy nhất', cover: '💬', price: 110000 },
                ],
                vanhoc: [
                    { title: 'Số đỏ', desc: 'Vũ Trọng Phụng – châm biếm kinh điển', cover: '🎭', price: 89000 },
                    { title: 'Chí Phèo', desc: 'Nam Cao – truyện ngắn đặc sắc', cover: '🌾', price: 65000 }
                ],
                kinhdi: [
                    { title: 'Shutter Island', desc: 'Đảo kinh hoàng – bí ẩn giật gân', cover: '🏝️', price: 139000 }
                ],
                langman: [
                    { title: 'Cafe ở cuối con đường', desc: 'Câu chuyện ấm áp về tình yêu', cover: '☕', price: 105000 }
                ],
                khoahoc: [
                    { title: 'Vũ trụ trong vỏ hạt dẻ', desc: 'Stephen Hawking – siêu phẩm', cover: '🌌', price: 210000 }
                ],
                // giáo dục các lớp (mỗi lớp 1-2 sách)
                lop1: [ { title: 'Tiếng Việt 1 (Cánh Diều)', desc: 'sách giáo khoa tập 1,2', cover: '📘', price: 42000 } ],
                lop2: [ { title: 'Toán 2 – Kết nối', desc: 'bài tập phát triển năng lực', cover: '📗', price: 38000 } ],
                lop3: [ { title: 'Tiếng Anh 3 (Global)', desc: 'sách học sinh kèm bài tập', cover: '📕', price: 89000 } ],
                lop4: [ { title: 'Khoa học 4 – Chân trời', desc: 'khám phá tự nhiên', cover: '🔬', price: 47000 } ],
                lop5: [ { title: 'Lịch sử 5', desc: 'các triều đại Việt Nam', cover: '🏯', price: 51000 } ],
                lop6: [ { title: 'Ngữ văn 6 (tập 1)', desc: 'kết nối tri thức', cover: '📚', price: 32000 } ],
                lop7: [ { title: 'Toán 7 – hình học', desc: 'nâng cao', cover: '📐', price: 68000 } ],
                lop8: [ { title: 'Hóa học 8', desc: 'cơ bản và nâng cao', cover: '⚗️', price: 59000 } ],
                lop9: [ { title: 'Tiếng Anh 9 (thí điểm)', desc: 'luyện chuyên sâu', cover: '🎧', price: 82000 } ],
                lop10: [ { title: 'Vật lý 10 – chân trời', desc: 'chương trình mới', cover: '⚡', price: 73000 } ],
                lop11: [ { title: 'Sinh học 11', desc: 'cơ chế di truyền', cover: '🧬', price: 76000 } ],
                lop12: [ { title: 'Ôn thi THPT – Ngữ văn', desc: 'tổng hợp đề', cover: '📖', price: 99000 } ]
            };

            // ----- CẬP NHẬT GIAO DIỆN NGƯỜI DÙNG -----
            function updateUserDisplay() {
                document.getElementById('displayName').innerText = currentUser.nick || currentUser.name;
                document.getElementById('displayBio').innerText = `${currentUser.gender} · biệt danh: ${currentUser.nick}`;
                const headerAvatar = document.getElementById('headerAvatar');
                if (currentUser.avatar) {
                    headerAvatar.innerText = currentUser.avatar;
                } else {
                    headerAvatar.innerText = '🌸';
                }
            }

            // ----- HIỂN THỊ TRANG CHỦ -----
            function renderHome() {
                let html = '<div class="hot-books"><div class="section-title"><i class="fa-regular fa-star"></i> Sách đang hot</div><div class="book-grid">';
                books.hot.forEach(b => {
                    html += `<div class="book-card">
                        <div class="book-cover">${b.cover}</div>
                        <div class="book-title">${b.title}</div>
                        <div class="book-desc">${b.desc}</div>
                        <span class="hot-tag">🔥 HOT</span>
                    </div>`;
                });
                html += '</div></div>';
                document.getElementById('dynamicContent').innerHTML = html;
            }

            // thể loại
            window.showCategory = function(cat) {
                let catKey = '';
                if (cat === 'văn học') catKey = 'vanhoc';
                else if (cat === 'kinh dị') catKey = 'kinhdi';
                else if (cat === 'lãng mạn') catKey = 'langman';
                else if (cat === 'khoa học') catKey = 'khoahoc';
                const list = books[catKey] || [];
                let html = `<div class="content-panel"><h2 style="color:#a65579;">📂 Thể loại: ${cat}</h2><div class="category-books">`;
                list.forEach(b => {
                    html += `<div class="book-item"><div class="mini-cover">${b.cover}</div><div><strong>${b.title}</strong><br>${b.desc} · ${(b.price/1000).toFixed(0)}k</div></div>`;
                });
                if(list.length===0) html+= '<p>🌸 chưa có sách mẫu, hãy thêm sau nhé.</p>';
                html += '</div></div>';
                document.getElementById('dynamicContent').innerHTML = html;
            };

            window.showGrade = function(grade) {
                const list = books[grade] || [];
                const gradeName = grade.replace('lop', 'Lớp ');
                let html = `<div class="content-panel"><h2>📚 Giáo dục - ${gradeName}</h2><div class="grade-books">`;
                list.forEach(b => {
                    html += `<div class="book-item"><div class="mini-cover">${b.cover}</div><div><b>${b.title}</b> – ${b.desc} <br>💰 ${(b.price/1000).toFixed(0)}k</div></div>`;
                });
                html += '</div></div>';
                document.getElementById('dynamicContent').innerHTML = html;
            };

            window.showShopping = function() {
                let html = `<div class="content-panel"><h2>🛒 Mua sắm · sách bán chạy</h2><div class="shopping-books">`;
                books.hot.concat(books.vanhoc).forEach(b => {
                    html += `<div class="book-item"><div class="mini-cover">${b.cover}</div><div><b>${b.title}</b> – ${b.desc}<br>💵 ${(b.price/1000).toFixed(0)}.000đ <span style="background:#fcc6d4; padding:2px 10px; border-radius:20px">bán chạy</span></div></div>`;
                });
                html += '</div></div>';
                document.getElementById('dynamicContent').innerHTML = html;
            };

            window.showEvents = function() {
                let html = `<div class="content-panel"><h2>🎉 Sự kiện & giải thưởng</h2><div class="events-list">
                    <div class="event-item"><i class="fa-regular fa-newspaper"></i> <strong>Giải thưởng sách hay 2026</strong> – "Màu tím hoa sim" đoạt giải văn học thiếu nhi.</div>
                    <div class="event-item"><i class="fa-regular fa-clock"></i> <strong>Sắp ra mắt 04/2026:</strong> Bộ "Hoa hồng giấy" – tác giả Nguyễn Nhật Ánh.</div>
                    <div class="event-item"><i class="fa-regular fa-star"></i> <strong>Booker prize 2026:</strong> Tiểu thuyết "Cánh đồng bất tận" tái bản kỉ niệm.</div>
                </div></div>`;
                document.getElementById('dynamicContent').innerHTML = html;
            };

            window.showAccount = function() {
                let html = `<div class="content-panel"><h2>👤 Tài khoản của tôi</h2><div class="account-detail">
                    <div class="avatar-edit">${currentUser.avatar || '🌸'}</div>
                    <p><b>Tên:</b> ${currentUser.name}</p>
                    <p><b>Biệt danh:</b> ${currentUser.nick}</p>
                    <p><b>Giới tính:</b> ${currentUser.gender}</p>
                    <p><i>Bạn có thể chỉnh sửa ở nút đăng nhập bên trên.</i></p>
                </div></div>`;
                document.getElementById('dynamicContent').innerHTML = html;
            };

            window.showPage = function(page) {
                if(page === 'home') renderHome();
            };

            // --- MODAL & LOGIN ---
            const modal = document.getElementById('loginModal');
            const openBtn = document.getElementById('openLoginBtn');
            const closeBtn = document.getElementById('closeModalBtn');
            const cancelBtn = document.getElementById('cancelModalBtn');
            const saveBtn = document.getElementById('saveAccountBtn');

            openBtn.onclick = function() { modal.style.display = 'flex'; };
            closeBtn.onclick = function() { modal.style.display = 'none'; };
            cancelBtn.onclick = function() { modal.style.display = 'none'; };
            window.onclick = function(e) { if(e.target == modal) modal.style.display = 'none'; };

            // load thông tin hiện tại lên modal
            document.getElementById('inputName').value = currentUser.name;
            document.getElementById('inputNick').value = currentUser.nick;
            document.getElementById('inputGender').value = currentUser.gender;
            document.getElementById('inputAvatar').value = currentUser.avatar;

            saveBtn.onclick = function() {
                currentUser.name = document.getElementById('inputName').value || 'Ngọc Hồng';
                currentUser.nick = document.getElementById('inputNick').value || 'Rosie';
                currentUser.gender = document.getElementById('inputGender').value;
                currentUser.avatar = document.getElementById('inputAvatar').value || '🌸';
                updateUserDisplay();
                modal.style.display = 'none';
                // Nếu đang ở trang tài khoản, cập nhật lại
                if(document.querySelector('#dynamicContent h2')?.innerText.includes('Tài khoản')) {
                    showAccount();
                }
            };

            // Khởi tạo trang chủ và hiển thị user
            renderHome();
            updateUserDisplay();
        })();
    </script>
</body>
</html>
