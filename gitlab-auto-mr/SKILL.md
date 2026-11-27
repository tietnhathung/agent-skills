---
name: gitlab-auto-mr
description: Tự động chuẩn bị nhánh và tạo Merge Request (MR) trên GitLab bằng GitLab CLI (glab) cho môi trường STG hoặc PROD. Sử dụng skill này khi người dùng yêu cầu tạo MR, tạo merge request, đẩy code lên STG hoặc PROD, hoặc cherry-pick commit từ nhánh phát triển sang nhánh staging/production.
---

# GitLab Auto Merge Request

Tự động hóa quy trình chuẩn bị nhánh và tạo Merge Request (MR) trên GitLab bằng `glab` CLI cho hai môi trường mục tiêu là `STG` và `PROD`.

## Khi nào sử dụng

- Người dùng yêu cầu tạo Merge Request (MR) lên `STG` hoặc `PROD`.
- Người dùng muốn cherry-pick commit từ nhánh phát triển sang nhánh `STG` rồi tạo MR.
- Người dùng nhắc đến `glab mr create`, tạo MR tự động, hoặc merge code lên staging/production.

## Quy trình thực hiện

### Bước 1: Kiểm tra thông tin đầu vào

Xác minh 2 thông tin bắt buộc trước khi chạy bất kỳ lệnh Git nào:

1. **Nhánh phát triển (source branch):** Tên nhánh chứa code cần merge (ví dụ: `develop/feat-login`, `prod/fix-payment`, `feat/order-api`).
2. **Môi trường mục tiêu (target environment):** Chỉ chấp nhận `STG` hoặc `PROD`.

**Quy tắc dừng:**

- Nếu thiếu **nhánh phát triển**, DỪNG LẠI ngay và hỏi người dùng cung cấp tên nhánh phát triển.
- Nếu thiếu **môi trường mục tiêu (`STG` | `PROD`)**, DỪNG LẠI ngay và hỏi người dùng muốn tạo MR vào `STG` hay `PROD`.
- Không tự ý đoán nhánh hoặc môi trường nếu người dùng chưa xác nhận.

### Bước 2: Xử lý theo môi trường mục tiêu

Trước tiên, cập nhật thông tin remote mới nhất:

```bash
git fetch origin
```

Xác định tên nhánh gốc tương ứng trên remote (ví dụ: `stg` hoặc `staging` cho STG; `prod`, `production`, `main`, hoặc `master` cho PROD bằng cách kiểm tra `git branch -r`).

#### Trường hợp A: Môi trường là `STG`

1. **Tạo nhánh mới từ code mới nhất của STG:**

   ```bash
   git checkout -b <ten-nhanh-stg-moi> origin/<nhanh-stg>
   ```

2. **Quy tắc đặt tên `<ten-nhanh-stg-moi>`:**
   - Giữ nguyên cấu trúc tên của nhánh phát triển, thay thế các tiền tố hoặc hậu tố môi trường như `prod`, `production`, `develop`, `dev` thành `stg` (giữ nguyên kiểu chữ hoa/thường hoặc dấu phân cách `/` hay `-`).
     - Ví dụ: `prod/fix-payment` $\rightarrow$ `stg/fix-payment`
     - Ví dụ: `develop-user-auth` $\rightarrow$ `stg-user-auth`
     - Ví dụ: `feature/login-prod` $\rightarrow$ `feature/login-stg`
   - Nếu nhánh phát triển **không có** các tiền tố/hậu tố trên, thêm tiền tố `stg/` (hoặc `-stg` nếu nhánh đang dùng dấu `-`) để phân biệt.
     - Ví dụ: `feat/add-webhook` $\rightarrow$ `stg/feat/add-webhook`
     - Ví dụ: `fix-timeout` $\rightarrow$ `stg-fix-timeout`

3. **Cherry-pick các commit từ nhánh phát triển:**
   - Lấy danh sách commit riêng của nhánh phát triển (so với nhánh gốc `PROD` hoặc merge-base tương ứng) theo thứ tự từ cũ đến mới:

     ```bash
     git log origin/<nhanh-prod>..origin/<nhanh-phat-trien> --reverse --format="%H"
     ```

   - Thực hiện cherry-pick từng commit (hoặc dải commit) vào `<ten-nhanh-stg-moi>`:

     ```bash
     git cherry-pick <commit-hash-1> <commit-hash-2> ...
     ```

   - Nếu xảy ra **merge conflict**, dừng lại ngay, thông báo danh sách file bị xung đột cho người dùng xử lý thủ công trước khi tiếp tục.

4. **Push nhánh mới lên remote:**

   ```bash
   git push -u origin <ten-nhanh-stg-moi>
   ```

5. Chuyển sang **Bước 3** với source branch là `<ten-nhanh-stg-moi>` và target branch là `<nhanh-stg>`.

#### Trường hợp B: Môi trường là `PROD`

- Bỏ qua bước tạo nhánh và cherry-pick.
- Chuyển thẳng sang **Bước 3** với source branch là `<nhanh-phat-trien>` và target branch là `<nhanh-prod>`.

### Bước 3: Tạo Merge Request bằng GitLab CLI

Sử dụng `glab` CLI để tạo Merge Request:

```bash
glab mr create \
  --source-branch "<source-branch>" \
  --target-branch "<target-branch>" \
  --title "<tieu-de-mr>" \
  --description "<mo-ta-tom-tat-cac-commit>" \
  --yes
```

- **Tiêu đề MR:** Ngắn gọn, rõ ràng theo quy ước của repo (ví dụ: `[STG] <tên-tính-năng>` hoặc `[PROD] <tên-tính-năng>`).
- **Mô tả MR:** Liệt kê danh sách các commit / thay đổi chính đã bao gồm trong MR.
- Sau khi tạo thành công, trả về link URL của Merge Request cho người dùng.

## Lưu ý và Xử lý lỗi (Gotchas)

- **Trạng thái working tree:** Luôn kiểm tra `git status` trước khi chuyển nhánh. Nếu có thay đổi chưa commit, nhắc người dùng stash hoặc commit trước khi chạy quy trình.
- **Nhánh STG mới đã tồn tại:** Nếu `<ten-nhanh-stg-moi>` đã tồn tại trên local hoặc remote, hỏi người dùng xem có muốn xóa/tạo lại nhánh mới hay cập nhật trên nhánh cũ.
- **Xác thực GitLab CLI:** Nếu `glab` báo lỗi chưa đăng nhập, hướng dẫn người dùng chạy `glab auth login` trước khi thử lại.
- **Không dùng force push:** Không tự ý chạy `git push --force` nếu không có sự đồng ý rõ ràng từ người dùng.