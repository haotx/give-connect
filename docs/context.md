# 🌱 Project Context: ThienNguyen Connect (Hybrid Model)

## 🎯 Mục tiêu
Xây dựng nền tảng kết nối **người cho**, **người cần**, và **người quản lý trung gian uy tín** nhằm chia sẻ đồ cũ (máy tính, điện thoại, xe, đồ sinh hoạt...) cho học sinh – sinh viên khó khăn.

---

## 🧩 Mô hình hoạt động (Hybrid)
- Người **cho** đăng đồ tặng → Người **quản lý** duyệt và xác minh → Người **cần** gửi yêu cầu → Người **quản lý** ghép đôi & xác nhận trao tặng.
- Website là cầu nối trung gian, đảm bảo **minh bạch – đúng đối tượng – dễ sử dụng**.

---

## ⚙️ Công nghệ chính
| Thành phần | Công nghệ đề xuất |
|-------------|------------------|
| Frontend | React (hoặc Next.js) + Bootstrap / Tailwind |
| Backend | Spring Boot REST API |
| Auth | Keycloak (RBAC: admin, manager, donor, receiver) |
| Database | PostgreSQL |
| Storage | Cloudinary / Firebase Storage |
| Hosting | Vercel (FE) + Render/Railway (BE) |

---

## 🧱 Kiến trúc hệ thống
[FE React/Next] → [Spring Boot API] → [PostgreSQL]
↘︎→ [Keycloak Auth]
↘︎→ [Cloudinary Storage]

---

## 👥 Vai trò & Quyền
| Role | Quyền chính |
|------|--------------|
| **Admin** | Toàn quyền quản lý, thống kê, phân quyền |
| **Manager** | Duyệt đồ, xác minh hồ sơ, ghép đôi người cho – người nhận |
| **Donor** | Đăng & quản lý đồ tặng |
| **Receiver** | Gửi hồ sơ, theo dõi kết quả |

---

## 🚀 Quy trình phát triển (Agile 4 giai đoạn)
### 1️⃣ Phase 1 – Planning & Design (2 tuần)
- Xác định user flow, use case, wireframe  
- Thiết kế kiến trúc & schema CSDL  

### 2️⃣ Phase 2 – MVP Development (1.5 tháng)
- Đăng nhập, đăng đồ, gửi yêu cầu, duyệt đơn  
- Dashboard quản lý cơ bản  

### 3️⃣ Phase 3 – Testing & Pilot (1 tháng)
- Chạy thử với 1–2 nhóm quản lý thật  
- Thu thập phản hồi, tinh chỉnh UX/UI  

### 4️⃣ Phase 4 – Launch & Scale (1 tháng)
- Public website, thêm tính năng thống kê, thông báo  
- Tối ưu bảo mật, hiệu năng, SEO  

---

## 🧭 Quy tắc phát triển
- **Luôn có môi trường staging** để test.  
- **Quy trình Git:** `dev` → `staging` → `main`  
- **Issue tracking:** GitHub Projects / Jira  
- **CI/CD:** GitHub Actions (build, test, deploy tự động)  
- **Code style:** ESLint + Prettier + Conventional Commits  

---

## 📊 Kết quả mong đợi
- Website minh bạch, dễ dùng, vận hành trơn tru.  
- Kết nối thực tế ít nhất 100 người cho – nhận trong 6 tháng đầu.  
- Mở API công khai để các tổ chức thiện nguyện khác có thể tích hợp.

---

*(Cập nhật: v1.0 – Khởi tạo dự án)*
