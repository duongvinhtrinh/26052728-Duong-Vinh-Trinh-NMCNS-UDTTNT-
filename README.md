# 26052728-Duong-Vinh-Trinh-DIGITAL-PORFOLIO-UEB-VNU
[index.html](https://github.com/user-attachments/files/36422810/index.html)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dương Vĩnh Trinh — Digital Portfolio | Nhập môn Công nghệ số &amp; Ứng dụng AI</title>
  <meta
    name="description"
    content="Hồ sơ năng lực kỹ thuật số (Digital Portfolio) của sinh viên Dương Vĩnh Trinh (Ngành Kế toán, Trường ĐH Kinh tế - ĐHQGHN) cho học phần Nhập môn Công nghệ số và Ứng dụng Trí tuệ nhân tạo."
  />
  <meta name="author" content="Dương Vĩnh Trinh" />
  <meta property="og:title" content="Dương Vĩnh Trinh — Digital Portfolio" />
  <meta
    property="og:description"
    content="Tổng hợp 6 sản phẩm thực hành về Năng lực số, Nghiên cứu học thuật, Prompt Engineering, Cộng tác trực tuyến, AI Tạo sinh và Sử dụng AI có trách nhiệm."
  />
  <meta property="og:type" content="website" />

  <!-- Editorial Typography: Newsreader (Serif), Be Vietnam Pro (Sans), JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,400;0,500;0,600;0,700;1,400&family=JetBrains+Mono:wght@400;500;600&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;1,6..72,400;1,6..72,500&display=swap"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="css/styles.css" />
</head>
<body>
  <a class="skip-link" href="#main-content">Chuyển đến nội dung chính</a>

  <!-- Reading Progress Bar -->
  <div class="progress-bar-track" aria-hidden="true">
    <div class="progress-bar-fill" id="progress-bar-fill"></div>
  </div>

  <!-- ======================================================================
       HEADER & NAVIGATION
       ====================================================================== -->
  <header class="site-header">
    <div class="header-inner">
      <a href="#home" class="brand-mark" aria-label="Trang chủ Digital Portfolio Dương Vĩnh Trinh">
        <span class="brand-monogram">DVT</span>
        <span class="brand-text">
          <span class="brand-name">Dương Vĩnh Trinh</span>
          <span class="brand-sub">Digital Portfolio · VNU-UEB</span>
        </span>
      </a>

      <nav class="main-nav" aria-label="Điều hướng chính">
        <a href="#home" class="nav-link is-active">Trang chủ</a>
        <a href="#about" class="nav-link">Giới thiệu</a>

        <div class="nav-dropdown" id="projects-dropdown">
          <button
            type="button"
            class="nav-dropdown-btn"
            id="projects-dropdown-btn"
            aria-expanded="false"
            aria-haspopup="true"
          >
            6 Bài tập <span aria-hidden="true">▾</span>
          </button>
          <div class="nav-dropdown-menu" role="menu">
            <a href="#projects" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">IDX</span>
              <span>Tổng quan 6 Bài tập thành phần</span>
            </a>
            <a href="#project-01" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">01</span>
              <span>Quản lý Tệp tin &amp; Thư mục</span>
            </a>
            <a href="#project-02" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">02</span>
              <span>Tìm kiếm &amp; Đánh giá Học thuật</span>
            </a>
            <a href="#project-03" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">03</span>
              <span>Xây dựng Prompt Hiệu quả</span>
            </a>
            <a href="#project-04" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">04</span>
              <span>Công cụ Hợp tác Trực tuyến</span>
            </a>
            <a href="#project-05" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">05</span>
              <span>Sáng tạo Nội dung bằng AI</span>
            </a>
            <a href="#project-06" class="dropdown-item" role="menuitem">
              <span class="dropdown-num">06</span>
              <span>Sử dụng AI Có Trách Nhiệm</span>
            </a>
          </div>
        </div>

        <a href="#reflection" class="nav-link">Phản tư</a>
        <a href="#contact" class="nav-link">Liên hệ</a>
      </nav>

      <div class="header-status" aria-live="polite">
        <span class="status-pill" id="current-section-pill">00 · Trang chủ</span>
      </div>

      <button
        type="button"
        class="mobile-menu-btn"
        id="mobile-menu-btn"
        aria-expanded="false"
        aria-controls="mobile-drawer"
      >
        Menu ☰
      </button>
    </div>
  </header>

  <!-- Mobile Navigation Drawer -->
  <div class="mobile-drawer" id="mobile-drawer" aria-label="Menu di động">
    <nav class="mobile-nav-list">
      <a href="#home" class="mobile-nav-link">A. Trang chủ (Home)</a>
      <a href="#about" class="mobile-nav-link">B. Giới thiệu bản thân (About Me)</a>
      <a href="#projects" class="mobile-nav-link">C. Sáu Bài tập thành phần</a>
      <div class="mobile-nav-sub">
        <a href="#project-01">01 · Quản lý Tệp tin &amp; Thư mục</a>
        <a href="#project-02">02 · Tìm kiếm &amp; Đánh giá Học thuật</a>
        <a href="#project-03">03 · Xây dựng Prompt Hiệu quả</a>
        <a href="#project-04">04 · Công cụ Hợp tác Trực tuyến</a>
        <a href="#project-05">05 · Sáng tạo Nội dung bằng AI</a>
        <a href="#project-06">06 · Sử dụng AI Có Trách Nhiệm</a>
      </div>
      <a href="#reflection" class="mobile-nav-link">D. Tổng kết &amp; Phản tư (Reflection)</a>
      <a href="#contact" class="mobile-nav-link">E. Liên hệ (Contact)</a>
    </nav>
  </div>

  <main id="main-content">
    <!-- ====================================================================
         A. HOME — TRANG CHỦ
         ==================================================================== -->
    <section id="home" class="hero-section">
      <div class="container">
        <div class="hero-grid">
          <div>
            <div class="hero-meta-strip">
              <span>MSV: <strong>26052728</strong></span>
              <span>Lớp: <strong>QH2026E - KTKT 3</strong></span>
              <span>Ngành: <strong>Kế toán</strong></span>
              <span>Nhóm: <strong>31</strong></span>
            </div>

            <div class="eyebrow">Hồ sơ năng lực kỹ thuật số · VNU-UEB</div>
            <h1 class="hero-title">
              Dương Vĩnh Trinh<br />
              <em>Năng lực Số &amp; Ứng dụng AI</em> trong Kế toán Hiện đại
            </h1>

            <p class="hero-subtitle">
              Sinh viên ngành <strong>Kế toán</strong> tại <strong>Trường Đại học Kinh tế — Đại học Quốc gia Hà Nội</strong>.
              Tôi là người năng động, thích vận động ngoài trời, chơi thể thao và trò chuyện kết nối cùng mọi người;
              đồng thời rèn luyện tư duy phản biện, tiếng Anh và kỹ năng làm chủ công nghệ số trong học tập đại học.
            </p>

            <div class="hero-purpose">
              <div class="hero-purpose-label">Mục đích của Digital Portfolio</div>
              <p>
                Hệ thống hóa quá trình học tập và 6 sản phẩm thực hành trong học phần
                <em>Nhập môn Công nghệ số và Ứng dụng Trí tuệ nhân tạo (VNU1001)</em> — từ tổ chức dữ liệu cá nhân,
                thẩm định nguồn tin học thuật, kỹ thuật Prompt Engineering, làm việc nhóm trực tuyến đến sáng tạo nội dung
                và thực hành AI có trách nhiệm.
              </p>
            </div>

            <div class="hero-actions">
              <a href="#projects" class="btn btn-primary">Khám phá 6 Bài tập ↓</a>
              <a href="#about" class="btn btn-outline">Hồ sơ cá nhân</a>
              <a href="#reflection" class="btn btn-outline">Tổng kết &amp; Phản tư</a>
            </div>
          </div>

          <!-- Artistic Monogram & Photo Slot -->
          <aside class="portrait-card" aria-label="Khung ảnh đại diện và Monogram cá nhân">
            <div class="portrait-frame">
              <!--
                HƯỚNG DẪN CHÈN ẢNH CHÂN DUNG:
                Để hiển thị ảnh thật của bạn, chỉ cần đặt file ảnh vào đường dẫn:
                assets/avatar.jpg
                (Nếu chưa có file ảnh, khung sẽ tự động hiển thị Monogram nghệ thuật DVT).
              -->
              <img
                src="assets/avatar.jpg"
                alt="Ảnh đại diện của Dương Vĩnh Trinh"
                class="portrait-photo"
                onerror="this.style.display='none'"
              />
              <div class="portrait-monogram-layer">
                <svg width="46" height="24" viewBox="0 0 46 24" fill="none" aria-hidden="true">
                  <line x1="0" y1="12" x2="16" y2="12" stroke="#D7BE93" stroke-width="1" />
                  <circle cx="23" cy="12" r="3" stroke="#D7BE93" stroke-width="1.2" />
                  <line x1="30" y1="12" x2="46" y2="12" stroke="#D7BE93" stroke-width="1" />
                </svg>
                <div class="monogram-ring">DVT</div>
                <div class="monogram-caption">Accounting · VNU-UEB · 2026</div>
                <div class="monogram-slot-note">
                  Khung ảnh nghệ thuật · Sẵn sàng thay thế bằng ảnh chân dung tại <code>assets/avatar.jpg</code>
                </div>
              </div>
            </div>
            <div class="portrait-meta">
              <strong>Dương Vĩnh Trinh</strong>
              <span>QH2026E · KTKT 3</span>
            </div>
          </aside>
        </div>

        <!-- 6 Core Competencies Overview -->
        <div class="competency-block">
          <div class="block-head">
            <div>
              <div class="eyebrow">Khung năng lực</div>
              <h2>Tổng quan 6 Kỹ năng chính trong Portfolio</h2>
            </div>
            <p>Mỗi năng lực gắn trực tiếp với một bài thực hành và minh chứng cụ thể.</p>
          </div>
          <div class="competency-grid" id="competency-grid"></div>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         B. ABOUT ME — GIỚI THIỆU BẢN THÂN
         ==================================================================== -->
    <section id="about" class="section section-paper">
      <div class="container">
        <div class="eyebrow">Phần B · About Me</div>
        <h2 class="section-title">Chân dung Học thuật &amp; Định hướng Cá nhân</h2>
        <p class="section-lead">
          Sự giao thoa giữa kỷ luật chính xác của ngành Kế toán, năng lượng cởi mở từ thể thao – giao tiếp
          và tư duy làm chủ công cụ số.
        </p>

        <div class="about-grid">
          <div class="dossier-card reveal">
            <h3 class="dossier-title">Thông tin Sinh viên</h3>
            <ul class="dossier-list">
              <li>
                <span class="dossier-key">Họ và tên</span>
                <span><strong>Dương Vĩnh Trinh</strong></span>
              </li>
              <li>
                <span class="dossier-key">Mã sinh viên</span>
                <span><code>26052728</code></span>
              </li>
              <li>
                <span class="dossier-key">Trường</span>
                <span>Trường Đại học Kinh tế — Đại học Quốc gia Hà Nội (VNU-UEB)</span>
              </li>
              <li>
                <span class="dossier-key">Ngành học</span>
                <span>Kế toán</span>
              </li>
              <li>
                <span class="dossier-key">Lớp sinh hoạt</span>
                <span>QH2026E - KTKT 3</span>
              </li>
              <li>
                <span class="dossier-key">Học phần</span>
                <span>Nhập môn Công nghệ số và Ứng dụng Trí tuệ nhân tạo (VNU1001 · QHE07)</span>
              </li>
              <li>
                <span class="dossier-key">Nhóm thực hành</span>
                <span>Nhóm 31</span>
              </li>
              <li>
                <span class="dossier-key">Email</span>
                <span><a href="mailto:duongvinhtrinh140108@gmail.com">duongvinhtrinh140108@gmail.com</a></span>
              </li>
            </ul>
          </div>

          <div class="about-blocks">
            <article class="editorial-box reveal">
              <h3>Cá tính, Sở thích &amp; Đời sống ngoài giảng đường</h3>
              <p>
                Thay vì ngồi hàng giờ trước màn hình để chơi game, tôi ưu tiên các hoạt động ngoài trời:
                chạy nhảy, chơi thể thao và giữ nhịp sống năng động. Tôi cũng rất thích trò chuyện, lắng nghe
                và tâm sự với mọi người — thói quen giúp tôi kết nối tự nhiên khi làm việc nhóm (như vai trò điều phối
                tại Nhóm 31) và không bị khô cứng khi tiếp cận những môn học nhiều số liệu. Bên cạnh đó, tôi dành thời gian
                học tiếng Anh mỗi tuần để mở rộng khả năng đọc tài liệu quốc tế và giao tiếp học thuật.
              </p>
              <div class="tag-row">
                <span class="tag tag-forest">Thể thao &amp; Vận động ngoài trời</span>
                <span class="tag tag-forest">Giao tiếp &amp; Lắng nghe</span>
                <span class="tag tag-forest">Học tiếng Anh</span>
                <span class="tag">Kinh tế học hành vi</span>
                <span class="tag">Kiểm toán ESG</span>
              </div>
            </article>

            <article class="editorial-box reveal">
              <h3>Kỹ năng hiện có &amp; Mục tiêu học tập</h3>
              <p>
                Thông qua học kỳ đầu tiên tại VNU-UEB, tôi đã xây dựng nền tảng sử dụng hệ sinh thái cộng tác số
                (Google Workspace, Messenger điều phối nhóm), tìm kiếm và thẩm định tài liệu chuyên ngành kế toán – kiểm toán,
                thiết kế câu lệnh Prompt đa tầng (Google Gemini, Claude, ChatGPT) và xử lý hình ảnh/truyền thông cơ bản (DALL-E 3, Canva).
                Mục tiêu học tập ngắn hạn của tôi là nắm vững kiến thức nền tảng ngành Kế toán, nâng cao năng lực ngoại ngữ
                và duy trì chuẩn mực liêm chính học thuật trong mọi bài tập nghiên cứu.
              </p>
            </article>

            <article class="editorial-box reveal">
              <h3>Định hướng phát triển Năng lực số &amp; Ứng dụng AI</h3>
              <p>
                Ngành Kế toán – Kiểm toán đang dịch chuyển mạnh sang dữ liệu lớn (Big Data), chuẩn mực báo cáo bền vững (IFRS S1/S2, ESG)
                và tự động hóa kiểm tra chứng từ. Định hướng dài hạn của tôi là trở thành một người làm nghề Kế toán không chỉ vững
                nghiệp vụ và đạo đức nghề nghiệp, mà còn biết khai thác AI như một "cộng sự" phân tích dữ liệu, phát hiện bất thường
                và kiểm chứng thông tin minh bạch — luôn giữ con người ở vị trí kiểm soát cuối cùng.
              </p>
            </article>
          </div>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         C. MY PROJECTS — MỤC LỤC ĐIỀU HƯỚNG NHANH 6 BÀI TẬP
         ==================================================================== -->
    <section id="projects" class="projects-index-strip">
      <div class="container">
        <div class="eyebrow">Phần C · My Projects</div>
        <h2 class="section-title">Sáu Bài tập Thành phần (Bài 1 → Bài 6)</h2>
        <p>
          Chọn trực tiếp từng bài tập để đi sâu vào cấu trúc lý thuyết, quy trình thực hiện, sản phẩm thực tế,
          hình ảnh minh chứng (nhấp để phóng to) và đánh giá cá nhân.
        </p>

        <div class="project-jump-grid">
          <a href="#project-01" class="jump-pill">
            <span class="jump-pill-num">PROJECT 01</span>
            <span class="jump-pill-title">Quản lý Tệp tin &amp; Thư mục</span>
          </a>
          <a href="#project-02" class="jump-pill">
            <span class="jump-pill-num">PROJECT 02</span>
            <span class="jump-pill-title">Tìm kiếm &amp; Đánh giá Học thuật</span>
          </a>
          <a href="#project-03" class="jump-pill">
            <span class="jump-pill-num">PROJECT 03</span>
            <span class="jump-pill-title">Xây dựng Prompt Hiệu quả</span>
          </a>
          <a href="#project-04" class="jump-pill">
            <span class="jump-pill-num">PROJECT 04</span>
            <span class="jump-pill-title">Công cụ Hợp tác Trực tuyến</span>
          </a>
          <a href="#project-05" class="jump-pill">
            <span class="jump-pill-num">PROJECT 05</span>
            <span class="jump-pill-title">Sáng tạo Nội dung bằng AI</span>
          </a>
          <a href="#project-06" class="jump-pill">
            <span class="jump-pill-num">PROJECT 06</span>
            <span class="jump-pill-title">Sử dụng AI Có Trách Nhiệm</span>
          </a>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         PROJECT 01 — QUẢN LÝ TỆP TIN VÀ THƯ MỤC
         ==================================================================== -->
    <article id="project-01" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 01 · Bài 1 — Bài tập 1 (Mục 1.4)</div>
            <h2 class="project-title">Quản lý Tệp tin và Thư mục trên Windows</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">Windows File Explorer</span>
              <span class="meta-chip">12 bước thao tác chuẩn</span>
              <span class="meta-chip">Ngày thực hành: 15/12/2026</span>
              <span class="meta-chip">10 ảnh minh chứng</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">01</div>
        </header>

        <div class="two-col">
          <div class="card card-accent">
            <span class="layer-badge">Sản phẩm · Cây thư mục thực hành</span>
            <h3 class="card-title">Cấu trúc thư mục tối ưu đã thiết lập</h3>
            <p>
              Toàn bộ bài thực hành được đặt tại phân vùng dữ liệu riêng <code>New Volume (D:)</code> nhằm tách biệt dữ liệu
              học tập khỏi ổ đĩa hệ thống <code>OS (C:)</code>, đảm bảo an toàn khi cài lại hệ điều hành:
            </p>
            <pre class="code-tree" aria-label="Cây thư mục thực hành Project 01">New Volume (D:)
└── <span class="tree-highlight">ThucHanh_DuongVinhTrinh/</span>     <span class="tree-comment"># Thư mục gốc cá nhân</span>
    ├── <span class="tree-highlight">TaiLieu/</span>                   <span class="tree-comment"># Thư mục con lưu trữ phân loại</span>
    │   ├── GhiChuQuanTrong.txt    <span class="tree-comment"># Đã đổi tên, sao chép, xóa &amp; khôi phục</span>
    │   └── DiChuyen.txt           <span class="tree-comment"># Thực hành Cut &amp; Paste, Shift+Delete</span>
    └── (GhiChuQuanTrong.txt)      <span class="tree-comment"># Bản gốc giữ lại sau thao tác Copy</span></pre>
          </div>

          <div class="card">
            <span class="layer-badge layer-badge-brass">Kiến thức lý thuyết · Quy chuẩn</span>
            <h3 class="card-title">Nguyên tắc tổ chức &amp; Quy tắc đặt tên tệp</h3>
            <p>
              <strong>Nguyên tắc phân loại:</strong> Phân cấp rõ ràng theo ngữ cảnh (Thư mục gốc mang tên cá nhân → Thư mục con theo chức năng
              <code>TaiLieu</code>), không lưu lẫn tệp nháp vào ổ hệ thống C: hoặc Desktop.
            </p>
            <p><strong>Quy tắc đặt tên tệp trong bài thực hành &amp; mở rộng:</strong></p>
            <div class="naming-anatomy">
              <span class="naming-token">Không dấu tiếng Việt</span>
              <span>+</span>
              <span class="naming-token">CamelCase / Dấu gạch dưới (_)</span>
              <span>+</span>
              <span class="naming-token">Ngữ nghĩa rõ ràng</span>
            </div>
            <ul class="clean-list">
              <li><code>ThucHanh_DuongVinhTrinh</code>: Xác định rõ mục đích thư mục và chủ sở hữu, tránh lỗi mã hóa ký tự.</li>
              <li><code>GhiChu.txt</code> → <code>GhiChuQuanTrong.txt</code>: Đặt tên phản ánh mức độ ưu tiên của nội dung.</li>
              <li>Liên kết với chuẩn đặt tên dự án ở Bài 4: <code>[MãNhóm]_[TênĐầuViệc]_[Ngày]</code> để đồng bộ khi đưa lên đám mây.</li>
            </ul>
          </div>
        </div>

        <h3 class="subhead">Lợi ích của việc tổ chức dữ liệu khoa học</h3>
        <div class="three-col">
          <div class="card">
            <span class="layer-badge">Đánh giá cá nhân</span>
            <h4 class="card-title">Truy xuất nhanh &amp; Tránh thất lạc</h4>
            <p>Cấu trúc phân tầng rõ ràng và tên tệp có ngữ nghĩa giúp tìm chính xác tài liệu chỉ trong vài giây qua thanh Search hoặc cây thư mục.</p>
          </div>
          <div class="card">
            <span class="layer-badge">Đánh giá cá nhân</span>
            <h4 class="card-title">An toàn dữ liệu &amp; Kiểm soát rủi ro</h4>
            <p>Phân biệt rành mạch giữa xóa tạm thời vào <code>Recycle Bin</code> (có thể <code>Restore</code>) và xóa vĩnh viễn <code>Shift + Delete</code> (cần xác nhận kỹ).</p>
          </div>
          <div class="card">
            <span class="layer-badge">Đánh giá cá nhân</span>
            <h4 class="card-title">Nền tảng cho cộng tác đám mây</h4>
            <p>Thói quen tổ chức thư mục trên máy cá nhân giúp chuyển tiếp mượt mà sang Google Drive và quản lý chứng từ ngành Kế toán sau này.</p>
          </div>
        </div>

        <h3 class="subhead">Minh chứng thực hành 12 bước trên Windows File Explorer</h3>
        <p style="color: var(--ink-secondary); margin-top: 0;">
          Nhấp vào từng ảnh chụp màn hình để xem ở kích thước đầy đủ trong trình xem Lightbox.
        </p>
        <div class="gallery-grid" id="p1-gallery"></div>
      </div>
    </article>

    <!-- ====================================================================
         PROJECT 02 — TÌM KIẾM VÀ ĐÁNH GIÁ THÔNG TIN HỌC THUẬT
         ==================================================================== -->
    <article id="project-02" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 02 · Bài 2 — Bài tập 2 (Mục 2.4)</div>
            <h2 class="project-title">Tìm kiếm &amp; Đánh giá Thông tin Học thuật</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">Chủ đề: Greenwashing &amp; Kiểm toán viên</span>
              <span class="meta-chip">10 nguồn học thuật được thẩm định</span>
              <span class="meta-chip">Chuẩn trích dẫn Harvard</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">02</div>
        </header>

        <div class="two-col">
          <div class="card card-accent">
            <span class="layer-badge">Quy trình · Chủ đề nghiên cứu</span>
            <h3 class="card-title">Thách thức "Tẩy xanh" (Greenwashing) đối với Kiểm toán viên</h3>
            <p>
              Trong bối cảnh báo cáo ESG (Môi trường, Xã hội và Quản trị) trở thành ưu tiên toàn cầu, tình trạng doanh nghiệp
              cung cấp thông tin sai lệch hoặc phóng đại nỗ lực bảo vệ môi trường (<em>greenwashing</em>) đã biến thành một dạng
              rủi ro báo cáo tài chính tinh vi. Báo cáo tổng hợp 6 khía cạnh cốt lõi nhằm làm rõ thách thức và giải pháp ứng phó của ngành kiểm toán.
            </p>
          </div>

          <!-- Clearly marked Pending Slot per Academic Integrity requirement -->
          <div class="pending-slot" style="margin: 0;">
            <div class="pending-slot-head">
              <h4>Chiến lược &amp; Toán tử tìm kiếm nâng cao</h4>
              <span class="pending-badge">Vị trí chờ bổ sung</span>
            </div>
            <p>
              <strong>Ghi chú cần bổ sung:</strong> Báo cáo PDF hiện tại đã có kết quả tổng hợp, bảng đánh giá 10 nguồn và danh mục Harvard,
              nhưng chưa đính kèm danh sách chuỗi từ khóa cụ thể (ví dụ tổ hợp <code>AND / OR</code>, cụm từ khóa chính xác <code>"..."</code>,
              lọc <code>site:</code>, <code>filetype:pdf</code>, giới hạn năm) và ảnh chụp màn hình thao tác tìm kiếm thực tế trên Google Scholar / CSDL học thuật.
              <em>Sinh viên sẽ bổ sung ảnh chụp màn hình và câu lệnh truy vấn thực tế tại khung này sau khi chụp lại thao tác.</em>
            </p>
          </div>
        </div>

        <h3 class="subhead">Tổng hợp kết quả nghiên cứu học thuật (6 luận điểm cốt lõi)</h3>
        <div class="three-col">
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.1 · Bản chất rủi ro</span>
            <h4 class="card-title">Gian lận kiểu mới trong ESG</h4>
            <p>Doanh nghiệp lợi dụng sự thiếu rõ ràng về định nghĩa "xanh" để thao túng chỉ số bền vững nhằm thu hút dòng vốn ESG (Smith, 2022).</p>
          </div>
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.2 · Khung chuẩn mực</span>
            <h4 class="card-title">Sự phân mảnh tiêu chuẩn</h4>
            <p>Khác với IFRS/VAS, ESG chịu chi phối bởi nhiều khung (GRI, SASB, TCFD...) tạo kẽ hở "cherry-picking" (Jones &amp; Lee, 2023).</p>
          </div>
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.3 · Dữ liệu phi tài chính</span>
            <h4 class="card-title">Khó xác minh Scope 3</h4>
            <p>Phát thải carbon Phạm vi 3 mang tính ước tính cao, phụ thuộc chuỗi cung ứng phức tạp, gây khó khăn khi thu thập bằng chứng kiểm toán (Nguyễn, 2023).</p>
          </div>
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.4 · Năng lực nghề nghiệp</span>
            <h4 class="card-title">Khoảng trống chuyên môn</h4>
            <p>Kiểm toán viên truyền thống mạnh về tài chính – luật nhưng cần bổ sung kiến thức khoa học môi trường, khí hậu và năng lượng (Brown, 2021).</p>
          </div>
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.5 · Trách nhiệm</span>
            <h4 class="card-title">Rủi ro pháp lý &amp; uy tín</h4>
            <p>Nếu báo cáo ESG được đảm bảo (assurance) bị phát hiện tẩy xanh, hãng kiểm toán đối mặt rủi ro kiện tụng và tổn hại uy tín (Taylor, 2022).</p>
          </div>
          <div class="card">
            <span class="layer-badge layer-badge-brass">2.6 · Xu hướng ứng phó</span>
            <h4 class="card-title">Kế toán pháp y &amp; Công nghệ</h4>
            <p>Hình thành "Kế toán pháp y môi trường" kết hợp AI, Big Data và Blockchain để truy xuất nguồn gốc và tính nhất quán dữ liệu ESG (Phạm, 2024).</p>
          </div>
        </div>

        <h3 class="subhead">Bảng đánh giá độ tin cậy, tính cập nhật &amp; mức độ phù hợp (10 tài liệu)</h3>
        <div class="table-controls">
          <div class="filter-pills" role="group" aria-label="Lọc theo mức độ tin cậy">
            <button type="button" class="filter-btn is-active" data-p2-filter="all">Tất cả (10)</button>
            <button type="button" class="filter-btn" data-p2-filter="very-high">Rất cao</button>
            <button type="button" class="filter-btn" data-p2-filter="high">Cao</button>
            <button type="button" class="filter-btn" data-p2-filter="medium">Trung bình</button>
          </div>
          <div style="display:flex; align-items:center; gap:12px; flex-wrap:wrap;">
            <span id="p2-sources-count" style="font-family:var(--font-mono); font-size:0.78rem; color:var(--ink-muted);"></span>
            <input
              type="search"
              id="p2-search-input"
              class="search-input"
              placeholder="Tìm tên tài liệu, tác giả, tạp chí..."
              aria-label="Tìm kiếm trong bảng đánh giá nguồn tin"
            />
          </div>
        </div>

        <div class="table-wrap">
          <table class="editorial-table">
            <thead>
              <tr>
                <th>STT</th>
                <th>Tên tài liệu</th>
                <th>Tác giả</th>
                <th>Cơ quan xuất bản</th>
                <th>Phương pháp nghiên cứu</th>
                <th>Cập nhật</th>
                <th>Độ tin cậy</th>
              </tr>
            </thead>
            <tbody id="p2-sources-tbody"></tbody>
          </table>
        </div>

        <div class="pending-slot">
          <div class="pending-slot-head">
            <h4>Bằng chứng ảnh chụp màn hình tìm kiếm &amp; kiểm tra nguồn</h4>
            <span class="pending-badge">Vị trí chờ bổ sung ảnh</span>
          </div>
          <p>
            Khu vực dành riêng để đính kèm ảnh chụp màn hình giao diện tìm kiếm học thuật (truy vấn toán tử Boolean,
            bộ lọc năm xuất bản 2021–2024 và kết quả bài báo gốc).
          </p>
        </div>

        <h3 class="subhead">Danh mục Tài liệu tham khảo (Chuẩn Harvard)</h3>
        <div class="card">
          <ol class="clean-list" id="p2-harvard-list" style="margin-top:0;"></ol>
        </div>
      </div>
    </article>

    <!-- ====================================================================
         PROJECT 03 — XÂY DỰNG PROMPT HIỆU QUẢ
         ==================================================================== -->
    <article id="project-03" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 03 · Bài 3 — Bài tập 2 (Mục 3.4)</div>
            <h2 class="project-title">Thử nghiệm &amp; Phân tích Kỹ thuật Prompt Engineering</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">3 Tác vụ học tập</span>
              <span class="meta-chip">3 Cấp độ Prompt (Cơ bản → Nâng cao)</span>
              <span class="meta-chip">Công cụ: Google Gemini</span>
              <span class="meta-chip">9 ảnh minh chứng</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">03</div>
        </header>

        <p style="color: var(--ink-secondary); max-width: 78ch; margin-top: 0;">
          Thử nghiệm có kiểm soát trên 3 tác vụ học tập phổ biến bằng cách nâng cấp câu lệnh qua 3 tầng:
          <strong>Prompt cơ bản</strong> → <strong>Prompt cải tiến</strong> → <strong>Prompt nâng cao</strong>
          (áp dụng <em>Role Prompting</em>, <em>Chain-of-Thought</em>, <em>Analogy</em> và <em>Format Control</em>).
          Chọn từng tác vụ bên dưới để đối chiếu trực tiếp câu lệnh, phân tích hạn chế và ảnh chụp kết quả từ AI.
        </p>

        <div class="tab-bar" id="p3-tab-bar" role="tablist" aria-label="Chọn tác vụ thử nghiệm Prompt"></div>
        <div id="p3-stage"></div>

        <h3 class="subhead">Phân tích nguyên nhân sự khác biệt giữa các phiên bản Prompt</h3>
        <div class="three-col">
          <div class="card card-accent">
            <span class="layer-badge">Đánh giá cá nhân · 01</span>
            <h4 class="card-title">Thiếu ngữ cảnh (Context)</h4>
            <p>Prompt cơ bản thất bại vì buộc AI phải "đoán" ý định người dùng. Khi áp dụng <em>Role-prompting</em>, AI tự động điều chỉnh giọng văn và mức độ chuyên môn phù hợp bối cảnh học thuật.</p>
          </div>
          <div class="card card-accent">
            <span class="layer-badge">Đánh giá cá nhân · 02</span>
            <h4 class="card-title">Thiếu cấu trúc rành mạch</h4>
            <p>Prompt cải tiến tốt hơn nhờ yêu cầu số lượng (3 đoạn, 5 câu), nhưng AI vẫn có thể lạc hướng. Áp dụng <em>Chain-of-Thought</em> buộc AI xử lý tuần tự, không bỏ sót ý.</p>
          </div>
          <div class="card card-accent">
            <span class="layer-badge">Đánh giá cá nhân · 03</span>
            <h4 class="card-title">Kiểm soát đầu ra (Constraints)</h4>
            <p>Prompt nâng cao thành công nhất vì giới hạn không gian sáng tạo bằng ràng buộc cụ thể (chỉ dùng từ vựng ẩm thực, bắt buộc giải thích), giảm tối đa nội dung lan man hay ảo giác.</p>
          </div>
        </div>

        <h3 class="subhead">5 Nguyên tắc vàng tối ưu hóa Prompt trong học tập</h3>
        <div class="two-col" id="p3-principles-grid"></div>
      </div>
    </article>

    <!-- ====================================================================
         PROJECT 04 — CÔNG CỤ HỢP TÁC TRỰC TUYẾN
         ==================================================================== -->
    <article id="project-04" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 04 · Bài 4 — Bài tập 3 (Mục 4.4)</div>
            <h2 class="project-title">Thiết lập &amp; Vận hành Công cụ Hợp tác Trực tuyến</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">Nhóm 31 · 3 thành viên</span>
              <span class="meta-chip">Thời gian: 10/11/2026 – 15/11/2026</span>
              <span class="meta-chip">Messenger · Google Docs · Google Drive</span>
              <span class="meta-chip">9 ảnh minh chứng</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">04</div>
        </header>

        <div class="card card-accent" style="margin-bottom: 24px;">
          <span class="layer-badge">Bối cảnh dự án nhóm</span>
          <h3 class="card-title">Khảo sát và phân tích ứng dụng AI trong tối ưu hóa phương pháp học tập của sinh viên khối ngành Kinh tế</h3>
          <p style="margin:0;">
            Trong tuần triển khai từ 10/11/2026 đến 15/11/2026, Nhóm 31 (03 sinh viên học khác lịch tín chỉ) thống nhất chuyển toàn bộ
            quy trình làm việc lên nền tảng số. Cá nhân tôi đảm nhận vai trò phụ trách nghiên cứu tài liệu, soạn thảo phần nội dung báo cáo được giao
            và quản lý cấu trúc tệp khảo sát trên Google Drive.
          </p>
        </div>

        <h3 class="subhead">Hệ sinh thái 3 công cụ &amp; Phân công vai trò</h3>
        <div class="table-wrap">
          <table class="editorial-table">
            <thead>
              <tr>
                <th>Nhóm chức năng</th>
                <th>Công cụ số</th>
                <th>Mục đích sử dụng chính trong dự án</th>
                <th>Vai trò cá nhân</th>
              </tr>
            </thead>
            <tbody id="p4-tools-tbody"></tbody>
          </table>
        </div>

        <h3 class="subhead">Nhật ký 5 nhiệm vụ cá nhân &amp; Mức độ hoàn thành</h3>
        <div class="table-wrap">
          <table class="editorial-table">
            <thead>
              <tr>
                <th>STT</th>
                <th>Nhiệm vụ cá nhân phụ trách</th>
                <th>Thời hạn hoàn thành</th>
                <th>Tần suất cập nhật</th>
                <th>Trạng thái cuối tuần</th>
              </tr>
            </thead>
            <tbody id="p4-tasks-tbody"></tbody>
          </table>
        </div>

        <h3 class="subhead">Phân tích 3 Thách thức &amp; 3 Giải pháp trong tương tác nhóm</h3>
        <div class="three-col" id="p4-challenges-grid"></div>

        <h3 class="subhead">Đánh giá ưu điểm &amp; hạn chế của từng công cụ</h3>
        <div class="three-col" id="p4-eval-grid"></div>

        <h3 class="subhead">Bằng chứng thực hành cộng tác nhóm (Messenger · Docs · Drive)</h3>
        <p style="color: var(--ink-secondary); margin-top: 0;">
          Các ảnh chụp ghi nhận toàn bộ quy trình phối hợp thực tế giữa các thành viên Nhóm 31 (nhấp để phóng to).
        </p>
        <div class="gallery-grid" id="p4-gallery"></div>
      </div>
    </article>

    <!-- ====================================================================
         PROJECT 05 — SÁNG TẠO NỘI DUNG BẰNG AI
         ==================================================================== -->
    <article id="project-05" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 05 · Bài 5 — Bài tập 2 (Mục 5.4)</div>
            <h2 class="project-title">Ứng dụng AI Tạo sinh trong Sáng tạo Nội dung Số</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">Kinh tế học hành vi &amp; Tài chính sinh viên</span>
              <span class="meta-chip">Gemini · ChatGPT · DALL-E 3 · Canva AI</span>
              <span class="meta-chip">Mô hình Human-in-the-Loop (~40% AI / ~60% Cá nhân)</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">05</div>
        </header>

        <div class="two-col">
          <div class="card card-accent">
            <span class="layer-badge">Ý tưởng &amp; Mục tiêu sản phẩm</span>
            <h3 class="card-title">Nhận diện các thiên kiến nhận thức trong chi tiêu trực tuyến và thiết lập kỷ luật tài chính cá nhân cho sinh viên</h3>
            <p>
              Vận dụng quy trình phối hợp đa công cụ AI tạo sinh để thiết kế bộ ấn phẩm truyền thông giáo dục tài chính dưới góc nhìn
              <em>Kinh tế học hành vi</em>, giúp sinh viên (đặc biệt là sinh viên năm nhất) nhận diện các bẫy tâm lý như FOMO, hiệu ứng mỏ neo giá,
              hiệu ứng chim mồi (Decoy Effect) và rủi ro "Mua trước trả sau" (BNPL) trên các sàn thương mại điện tử.
            </p>
          </div>

          <div class="card">
            <span class="layer-badge layer-badge-brass">Hệ sinh thái đa công cụ (≥ 3 nhóm chức năng)</span>
            <h3 class="card-title">Phân công vai trò cho từng nền tảng AI</h3>
            <ul class="clean-list" style="margin-top:0;">
              <li><strong>AI tạo văn bản — Google Gemini &amp; ChatGPT:</strong> Gemini chủ đạo lập dàn ý, diễn đạt tiếng Việt tự nhiên; ChatGPT đối chiếu cấu trúc lập luận kinh tế theo tầng.</li>
              <li><strong>AI tạo hình ảnh — DALL-E 3:</strong> Chuyển hóa khái niệm trừu tượng ("la bàn tài chính", "cám dỗ tiêu dùng") thành tranh minh họa ẩn dụ.</li>
              <li><strong>AI hỗ trợ thiết kế — Canva AI (Magic Design):</strong> Tự động đề xuất 8 khung lưới bố cục và bảng màu trước khi can thiệp thủ công.</li>
            </ul>
          </div>
        </div>

        <h3 class="subhead">Tỷ lệ đóng góp sáng tạo: Con người giữ vai trò trung tâm (Human-in-the-Loop)</h3>
        <div class="card">
          <div class="ratio-bar" role="img" aria-label="Tỷ lệ đóng góp: 40 phần trăm AI và 60 phần trăm cá nhân">
            <div class="ratio-ai">AI hỗ trợ (~40%)</div>
            <div class="ratio-human">Cá nhân biên tập &amp; kiểm chứng (~60%)</div>
          </div>
          <div class="two-col" style="margin-top: 16px;">
            <div>
              <h4 class="card-title" style="font-size:1rem;">Những phần AI làm tốt</h4>
              <ul class="clean-list">
                <li>Tổng hợp thông tin nền, gợi mở góc nhìn đa dạng và rút ngắn ~60% thời gian chuẩn bị ban đầu.</li>
                <li>Phác thảo nhanh nguyên mẫu hình ảnh ẩn dụ và chia tỷ lệ bố cục lưới trong vài giây.</li>
              </ul>
            </div>
            <div>
              <h4 class="card-title" style="font-size:1rem;">Phần con người trực tiếp chỉnh sửa &amp; hoàn thiện</h4>
              <ul class="clean-list">
                <li><strong>Nội dung (~75% tự viết &amp; biên tập):</strong> Viết lại mở bài bằng thực tế chi tiêu sinh viên tại Hà Nội, bổ sung BNPL/Decoy Effect, loại bỏ câu liệt kê máy móc, tích hợp quy tắc ngân sách 50/30/20.</li>
                <li><strong>Hình ảnh &amp; Đồ họa (~45% hậu kỳ thủ công):</strong> Xóa ký tự lỗi/rác chữ trên nhãn giảm giá của DALL-E 3, đồng bộ bảng màu, đổi font Canva sang <code>Be Vietnam Pro</code> chuẩn tiếng Việt và thống nhất icon line-art.</li>
              </ul>
            </div>
          </div>
        </div>

        <h3 class="subhead">Minh chứng quy trình thiết kế Prompt &amp; Hậu kỳ thủ công</h3>
        <div class="gallery-grid" id="p5-gallery"></div>

        <!-- Clearly marked Pending Deliverable Slot per user instruction -->
        <div class="pending-slot">
          <div class="pending-slot-head">
            <h4>Sản phẩm hoàn thiện (Bài viết 1.200 từ &amp; Infographic hoàn chỉnh)</h4>
            <span class="pending-badge">Vị trí chờ bổ sung sản phẩm cuối</span>
          </div>
          <p>
            Theo thông tin dự án trong báo cáo, hai ấn phẩm đầu ra gồm: (1) Bài viết phân tích chuyên sâu dài khoảng 1.200 từ
            và (2) Infographic tóm tắt 4 bẫy tâm lý tiêu dùng cùng quy tắc phân bổ ngân sách cho sinh viên.
            Hiện tại hai sản phẩm hoàn thiện này chưa được đính kèm trong hồ sơ nộp; khung này được giữ sẵn để tích hợp liên kết bài viết hoặc tệp ảnh Infographic hoàn chỉnh khi hoàn tất xuất bản.
          </p>
        </div>

        <h3 class="subhead">Cân nhắc đạo đức khi ứng dụng AI tạo sinh</h3>
        <div class="three-col">
          <div class="card">
            <h4 class="card-title">Bản quyền &amp; Sở hữu trí tuệ</h4>
            <p>Không coi đầu ra thô của AI là sáng tạo độc quyền; giá trị sở hữu trí tuệ chỉ hình thành khi có sự tái cấu trúc và đóng góp đáng kể của con người.</p>
          </div>
          <div class="card">
            <h4 class="card-title">Ảo giác số liệu &amp; Định kiến</h4>
            <p>AI dễ tạo số liệu kinh tế giả định hoặc mặc định bối cảnh phương Tây trong ảnh minh họa; bắt buộc kiểm chứng chéo (fact-checking) trước khi công bố.</p>
          </div>
          <div class="card">
            <h4 class="card-title">Liêm chính &amp; Minh bạch hóa</h4>
            <p>Công khai đầy đủ các công cụ AI đã sử dụng, lưu lịch sử câu lệnh và tỷ lệ đóng góp thực tế, đồng thời chịu trách nhiệm sau cùng về tính chuẩn xác.</p>
          </div>
        </div>
      </div>
    </article>

    <!-- ====================================================================
         PROJECT 06 — SỬ DỤNG AI CÓ TRÁCH NHIỆM
         ==================================================================== -->
    <article id="project-06" class="project-chapter">
      <div class="container">
        <header class="project-header">
          <div>
            <div class="project-kicker">Project 06 · Bài 6 — Bài tập 4 (Mục 6.4)</div>
            <h2 class="project-title">Sử dụng Trí tuệ nhân tạo Có Trách Nhiệm trong Học thuật</h2>
            <div class="project-meta-chips">
              <span class="meta-chip">Hướng dẫn 4289/ĐHQGHN-ĐT</span>
              <span class="meta-chip">Thực hành với Claude Sonnet</span>
              <span class="meta-chip">Trích dẫn APA 7th</span>
              <span class="meta-chip">6 Nguyên tắc &amp; Infographic</span>
            </div>
          </div>
          <div class="project-number-display" aria-hidden="true">06</div>
        </header>

        <h3 class="subhead">1. Phân tích Chính sách AI tại Đại học Quốc gia Hà Nội (ĐHQGHN)</h3>
        <p style="color: var(--ink-secondary); margin-top: 0;">
          Theo <strong>Hướng dẫn số 4289/ĐHQGHN-ĐT (2023)</strong>, ĐHQGHN xác định AI là công cụ hỗ trợ học tập hợp pháp nhưng sinh viên
          phải <strong>tự chịu trách nhiệm</strong> về tính trung thực học thuật. Khi đối chiếu với HUST, NEU và các trường quốc tế như MIT hay NUS Singapore,
          chính sách hiện hành của ĐHQGHN linh hoạt nhưng cần bổ sung khung phân loại mức độ theo từng học phần (<em>Được phép toàn phần</em> / <em>Có giám sát</em> / <em>Không sử dụng AI</em>).
        </p>

        <div class="table-wrap">
          <table class="editorial-table">
            <thead>
              <tr>
                <th style="width: 260px;">Khía cạnh quy định</th>
                <th>Nội dung chính sách cốt lõi tại ĐHQGHN</th>
              </tr>
            </thead>
            <tbody id="p6-policy-tbody"></tbody>
          </table>
        </div>

        <h3 class="subhead">2. Tình huống thực tế &amp; Quy trình kiểm chứng thông tin AI (Claude Sonnet)</h3>
        <div class="two-col">
          <div class="card card-accent">
            <span class="layer-badge">Quy trình · 3 Prompt tuần tự</span>
            <h3 class="card-title">Nhiệm vụ: Tóm tắt học thuật "Tác động của biến đổi khí hậu đến nông nghiệp Việt Nam" (~400 từ)</h3>
            <ul class="clean-list">
              <li><strong>Prompt 1 (Khung cấu trúc):</strong> Yêu cầu Claude lập dàn ý 4 phần phù hợp mục tiêu học thuật đại học.</li>
              <li><strong>Prompt 2 (Nội dung chi tiết):</strong> Viết phần tác động cụ thể (~150 từ) kèm ví dụ hạn mặn 2016, 2020 tại Đồng bằng sông Cửu Long.</li>
              <li><strong>Prompt 3 (Phản biện ngược):</strong> Yêu cầu AI tự chỉ ra điểm yếu — phát hiện thiếu trích dẫn cụ thể, thiếu góc nhìn sinh kế nông dân và nguy cơ số liệu lỗi thời.</li>
            </ul>
          </div>

          <div class="card">
            <span class="layer-badge layer-badge-brass">Kiểm chứng &amp; Trích dẫn APA 7th</span>
            <h3 class="card-title">4 Bước thẩm định và làm chủ sản phẩm</h3>
            <ul class="clean-list" style="margin-bottom: 14px;">
              <li><strong>Kiểm tra thực tế:</strong> Đối chiếu số liệu xâm nhập mặn với <em>Báo cáo Bộ NN&amp;PTNT (2022)</em> và <em>IPCC AR6 (2021)</em>, phát hiện số liệu AI đưa ra chưa cập nhật.</li>
              <li><strong>Bổ sung &amp; viết lại ~60%:</strong> Thêm phân tích sinh kế, chính sách từ thư viện số và tái cấu trúc theo logic nguyên nhân – hệ quả.</li>
            </ul>
            <div class="citation-block">
              Anthropic. (2025). <em>Claude</em> (phiên bản Claude Sonnet, tháng 3/2025) [Mô hình ngôn ngữ lớn]. https://claude.ai<br />
              <span style="color:var(--ink-secondary);">Ghi chú: Hỗ trợ lập dàn ý, bản thảo và phản biện; ~60% nội dung cuối do tác giả tự viết và đã kiểm chứng số liệu gốc (15/03/2025).</span>
            </div>
          </div>
        </div>

        <h3 class="subhead">3. Phân tích 3 Vấn đề Đạo đức cốt lõi</h3>
        <div class="three-col">
          <div class="card">
            <h4 class="card-title">Ranh giới hỗ trợ &amp; gian lận</h4>
            <p>Nguyên tắc cốt lõi: <em>"Ai là người thực sự tư duy và chịu trách nhiệm?"</em> Nếu không thể giải thích và bảo vệ bài nộp trước giảng viên, đó là phụ thuộc AI quá mức.</p>
          </div>
          <div class="card">
            <h4 class="card-title">Sở hữu trí tuệ &amp; Hallucination</h4>
            <p>Theo Luật SHTT Việt Nam 2022, sản phẩm thuần AI không có yếu tố tác giả con người; đồng thời AI có thể "ảo giác" thông tin sai một cách tự tin.</p>
          </div>
          <div class="card">
            <h4 class="card-title">Nguy cơ suy giảm kỹ năng</h4>
            <p>Khoa học nhận thức chỉ ra việc đấu tranh với ý tưởng (<em>desirable difficulties</em>) tạo nên học tập sâu; giao hết cho AI làm suy giảm tư duy phản biện dài hạn.</p>
          </div>
        </div>

        <h3 class="subhead">4. Bộ 6 Nguyên tắc Cá nhân về Sử dụng AI Có Trách Nhiệm</h3>
        <div class="principles-grid" id="p6-principles-grid"></div>

        <h3 class="subhead">5. Infographic Tổng hợp</h3>
        <div class="infographic-showcase">
          <div
            class="infographic-frame"
            data-lightbox-group="p6"
            data-lightbox-index="0"
            role="button"
            tabindex="0"
            aria-label="Phóng to Infographic Sử dụng AI có trách nhiệm trong học thuật"
          >
            <img
              src="assets/evidence/p6-infographic.png"
              alt="Infographic Sử dụng AI có trách nhiệm trong học thuật"
              loading="lazy"
            />
          </div>
          <div>
            <span class="layer-badge">Sản phẩm trực quan hóa</span>
            <h4 class="card-title" style="font-size: 1.3rem;">Tóm lược Chính sách, Quy trình, Đạo đức &amp; Nguyên tắc Cá nhân</h4>
            <p style="color: var(--ink-secondary);">
              Infographic hệ thống hóa 6 khối nội dung cốt lõi: (1) Chính sách ĐHQGHN, (2) Quy trình 5 bước có trách nhiệm,
              (3) Những điều nên làm, (4) Những điều tuyệt đối tránh, (5) Ba vấn đề đạo đức cốt lõi, và (6) Sáu nguyên tắc cam kết cá nhân.
            </p>
            <button
              type="button"
              class="btn btn-primary"
              data-lightbox-group="p6"
              data-lightbox-index="0"
            >
              Xem Infographic toàn màn hình ↗
            </button>
          </div>
        </div>
      </div>
    </article>

    <!-- ====================================================================
         D. REFLECTION — TỔNG KẾT VÀ PHẢN TƯ
         ==================================================================== -->
    <section id="reflection" class="section section-paper">
      <div class="container">
        <div class="eyebrow">Phần D · Reflection</div>
        <h2 class="section-title">Tổng kết Hành trình &amp; Phản tư Cá nhân</h2>
        <p class="section-lead">
          Nhìn lại sự trưởng thành từ những thao tác tổ chức tệp tin đầu tiên đến tư duy điều phối và kiểm soát AI có trách nhiệm.
        </p>

        <div class="reflection-note">
          <strong>Ghi chú cấu trúc:</strong> Phần nội dung dưới đây được hệ thống hóa từ tiến trình 6 bài tập thực hành của bạn
          để làm khung chuẩn; bạn có thể giữ nguyên hoặc chỉnh sửa trực tiếp trong file <code>index.html</code> (mục <code>#reflection</code>)
          để bổ sung thêm trải nghiệm cảm xúc riêng trước khi nộp bài.
        </div>

        <div class="reflection-grid">
          <article class="editorial-box reveal">
            <h3>1. Kiến thức &amp; Kỹ năng cốt lõi đã tiếp thu</h3>
            <p>
              Học phần giúp tôi ghép nối các mảnh ghép rời rạc thành một quy trình làm việc số khép kín:
              từ nền tảng quản trị tệp tin khoa học (Bài 1), thẩm định độ tin cậy tài liệu học thuật (Bài 2),
              làm chủ ngôn ngữ giao tiếp với AI qua Prompt Engineering (Bài 3), phối hợp nhóm minh bạch trên nền tảng trực tuyến (Bài 4),
              đến điều phối đa công cụ AI tạo sinh (Bài 5) và thiết lập hàng rào đạo đức cá nhân (Bài 6).
            </p>
          </article>

          <article class="editorial-box reveal">
            <h3>2. Những khó khăn thực tế đã gặp phải</h3>
            <p>
              Trong quá trình thực hiện, rào cản lớn nhất không nằm ở công cụ mà ở thói quen làm việc:
              lịch học tín chỉ lệch pha khiến Nhóm 31 khó họp đồng bộ; khi dùng AI tạo ảnh và thiết kế (DALL-E 3, Canva),
              sản phẩm thường gặp lỗi ký tự giả hoặc lỗi font tiếng Việt; còn khi tra cứu học thuật với AI, việc phát hiện số liệu cũ hoặc thiếu nguồn trích dẫn đòi hỏi nhiều thời gian kiểm chứng chéo hơn dự kiến.
            </p>
          </article>

          <article class="editorial-box reveal">
            <h3>3. Cách giải quyết vấn đề &amp; Kỹ năng cải thiện</h3>
            <p>
              Thay vì phó mặc cho công cụ hay làm việc cảm tính, tôi học được cách thiết lập quy ước rõ ràng ngay từ đầu:
              dùng Poll để chốt lịch cố định, phân ranh giới soạn thảo và dùng Comment/Suggesting trên Google Docs,
              chuẩn hóa tên tệp trên Drive; đồng thời áp dụng vòng lặp phản biện Prompt và hậu kỳ thủ công (~60% tự biên tập).
              Nhờ đó, kỹ năng giao tiếp số, tư duy phản biện và quản lý thời gian của tôi cải thiện rõ rệt.
            </p>
          </article>

          <article class="editorial-box reveal">
            <h3>4. Thay đổi nhận thức &amp; Định hướng tương lai</h3>
            <p>
              Trước môn học, AI dễ bị nhìn nhận như một "máy trả lời nhanh". Sau 6 bài thực hành, tôi nhận ra giá trị thật sự
              nằm ở câu hỏi: <em>"Mình có thực sự học được gì và có đủ năng lực bảo vệ kết quả đó không?"</em>.
              Với định hướng theo đuổi ngành <strong>Kế toán</strong> tại VNU-UEB, sự kết hợp giữa kỷ luật dữ liệu, khả năng ngoại ngữ
              và nguyên tắc kiểm chứng trung thực sẽ là hành trang giúp tôi làm chủ công nghệ trong công việc chuyên môn sau này.
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         E. CONTACT — LIÊN HỆ
         ==================================================================== -->
    <section id="contact" class="section">
      <div class="container">
        <div class="contact-panel reveal">
          <div>
            <div class="eyebrow" style="color: #d7be93;">Phần E · Contact</div>
            <h2 class="section-title">Kết nối &amp; Trao đổi Học thuật</h2>
            <p>
              Cảm ơn giảng viên và bạn đọc đã dành thời gian khám phá Digital Portfolio của tôi.
              Mọi góp ý về nội dung học thuật hoặc cơ hội hợp tác học tập, nghiên cứu xin vui lòng liên hệ qua email cá nhân bên cạnh.
            </p>
          </div>

          <div class="contact-card">
            <div class="contact-row">
              <span class="contact-label">Sinh viên</span>
              <span class="contact-value">Dương Vĩnh Trinh · MSV 26052728</span>
            </div>
            <div class="contact-row">
              <span class="contact-label">Đơn vị đào tạo</span>
              <span class="contact-value">Khoa / Ngành Kế toán — Trường ĐH Kinh tế, ĐHQGHN</span>
            </div>
            <div class="contact-row">
              <span class="contact-label">Email liên hệ</span>
              <a class="contact-value" href="mailto:duongvinhtrinh140108@gmail.com">
                duongvinhtrinh140108@gmail.com
              </a>
            </div>
            <div class="contact-actions">
              <a href="mailto:duongvinhtrinh140108@gmail.com" class="btn btn-inverse">Gửi Email</a>
              <button type="button" class="btn btn-ghost-inverse" id="copy-email-btn">
                Sao chép địa chỉ Email
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <div>
        © 2026 <strong>Dương Vĩnh Trinh</strong> — Ngành Kế toán, Lớp QH2026E - KTKT 3, Trường ĐH Kinh tế – ĐHQGHN.
      </div>
      <div>
        Học phần: Nhập môn Công nghệ số và Ứng dụng Trí tuệ nhân tạo (VNU1001 · Nhóm 31).
      </div>
    </div>
  </footer>

  <button type="button" class="back-to-top" id="back-to-top" aria-label="Quay lại đầu trang" title="Quay lại đầu trang">
    ↑
  </button>

  <!-- Full-Screen Lightbox Modal for Evidence Images -->
  <div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-hidden="true" aria-label="Trình xem ảnh minh chứng kích thước lớn">
    <div class="lightbox-topbar">
      <span class="lightbox-counter" id="lightbox-counter">1 / 1</span>
      <button type="button" class="lightbox-close" id="lightbox-close">Đóng (Esc) ✕</button>
    </div>
    <div class="lightbox-stage">
      <button type="button" class="lightbox-nav" id="lightbox-prev" aria-label="Ảnh trước">‹</button>
      <div class="lightbox-img-wrap">
        <img id="lightbox-img" src="" alt="" />
      </div>
      <button type="button" class="lightbox-nav" id="lightbox-next" aria-label="Ảnh tiếp theo">›</button>
    </div>
    <div class="lightbox-caption" id="lightbox-caption"></div>
  </div>

  <script src="js/data.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
