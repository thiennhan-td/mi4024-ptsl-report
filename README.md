# Báo cáo Bài tập lớn MI4024 -- Phân tích số liệu (Nhóm 3)

**Chủ đề:** Chương 9 -- Phân tích nhân tố và suy luận thống kê cho các ma trận hiệp phương sai có cấu trúc.  
**Mẫu trình bày:** Chuẩn báo cáo / luận văn tối giản Đại học Bách khoa Hà Nội (lớp `report`, đen trắng, không khung màu trang trí).

## 1. Phân chia file cho 10 thành viên

Mỗi thành viên chỉ chỉnh sửa đúng file `.tex` được phân công trong `sections/` để tránh xung đột:

| Chương / Mục | File trong báo cáo | File slide nguồn (`mi4024-ptsl`) |
|---|---|---|
| Trang bìa | `sections/00_bia.tex` | *(Nhóm trưởng cập nhật)* |
| Lời mở đầu | `sections/00_loi_mo_dau.tex` | *(Nhóm trưởng / đại diện)* |
| Phân công & đánh giá | `sections/00_danh_gia_nhom.tex` | *(Bảng 10 thành viên)* |
| **Chương 1. Giới thiệu** | `sections/01_gioi_thieu.tex` | `gt.tex` |
| **Chương 2. Mô hình nhân tố trực giao** | `sections/02_mo_hinh_truc_giao.tex` | `mhnttg.tex` |
| **Mục 3.1. PCA** | `sections/03_uoc_luong/3_1_pca.tex` | `PCA.tex` |
| **Mục 3.2. PFM** | `sections/03_uoc_luong/3_2_pfm.tex` | `PFM.tex` |
| **Mục 3.3. MLE** | `sections/03_uoc_luong/3_3_mle.tex` | `MLE.tex` |
| **Mục 3.4. Kiểm định mẫu lớn** | `sections/03_uoc_luong/3_4_kiem_dinh.tex` | `Kiem_dinh_mau_lon.tex` |
| **Chương 4. Xoay nhân tố** | `sections/04_xoay_nhan_to.tex` | `Rotation.tex` + `Code Varimax/` |
| **Mục 5.1. Điểm nhân tố: OLS & Bartlett** | `sections/05_diem_nhan_to/5_1_bartlett.tex` | `Bartlett_Method.tex` |
| **Mục 5.2. Điểm nhân tố: Hồi quy** | `sections/05_diem_nhan_to/5_2_regression.tex` | `Regression_Method.tex` |
| **Mục 6.1. Dữ liệu, tiền xử lý, ngoại lai** | `sections/06_du_lieu_thuc_te/6_1_du_lieu_tien_xu_ly.tex` | `tv8_slides.tex` |
| **Mục 6.2. Tương quan, KMO, Bartlett, Cronbach** | `sections/06_du_lieu_thuc_te/6_2_kiem_tra_dieu_kien.tex` | `TV9.tex` |
| **Mục 6.3. Trích nhân tố, Varimax & điểm** | `sections/06_du_lieu_thuc_te/6_3_trich_xoay_diem.tex` | `tv10.tex` |
| **Tổng kết** | `sections/07_tong_ket.tex` | *(Tổng hợp sau cùng)* |

## 2. Quy ước chung

1. Không thêm `\usepackage` vào file con (mọi gói lệnh khai báo tập trung tại `preamble.tex`).
2. Ký hiệu toán học dùng chung: `\vect{X}`, `\mat{L}`, `\mat{L}\T`, `\Cov`, `\Var`, `\Corr`, `\tr`, `\diag`, `\E`.
3. Môi trường toán học cổ điển (`amsthm`): `definition`, `theorem`, `proposition`, `lemma`, `corollary`, `example`, `remark`.
4. Hình ảnh đặt trong `figures/` (đặt thêm `logo_hust.png` nếu muốn hiện logo ở trang bìa).
5. Biên dịch bằng **pdfLaTeX** (`pdflatex main.tex` -> `bibtex main` -> `pdflatex main.tex` x2).
