---
name: web-artifacts-builder
description: Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui). Use for complex artifacts requiring state management, routing, or shadcn/ui components - not for simple single-file HTML/JSX artifacts.
license: Complete terms in LICENSE.txt
---

# Web Artifacts Builder

To build powerful frontend claude.ai artifacts, follow these steps:
1. Initialize the frontend repo using `scripts/init-artifact.sh`
2. Develop your artifact by editing the generated code
3. Bundle all code into a single HTML file using `scripts/bundle-artifact.sh`
4. Display artifact to user
5. (Optional) Test the artifact

**Stack**: React 18 + TypeScript + Vite + Parcel (bundling) + Tailwind CSS + shadcn/ui

## Design & Style Guidelines

VERY IMPORTANT: To avoid what is often referred to as "AI slop", avoid using excessive centered layouts, purple gradients, uniform rounded corners, and Inter font.

## Quick Start

### Step 1: Initialize Project

Run the initialization script to create a new React project:
```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

This creates a fully configured project with:
- ✅ React + TypeScript (via Vite)
- ✅ Tailwind CSS 3.4.1 with shadcn/ui theming system
- ✅ Path aliases (`@/`) configured
- ✅ 40+ shadcn/ui components pre-installed
- ✅ All Radix UI dependencies included
- ✅ Parcel configured for bundling (via .parcelrc)
- ✅ Node 18+ compatibility (auto-detects and pins Vite version)

### Step 2: Develop Your Artifact

To build the artifact, edit the generated files. See **Common Development Tasks** below for guidance.

### Step 3: Bundle to Single HTML File

To bundle the React app into a single HTML artifact:
```bash
bash scripts/bundle-artifact.sh
```

This creates `bundle.html` - a self-contained artifact with all JavaScript, CSS, and dependencies inlined. This file can be directly shared in Claude conversations as an artifact.

**Requirements**: Your project must have an `index.html` in the root directory.

**What the script does**:
- Installs bundling dependencies (parcel, @parcel/config-default, parcel-resolver-tspaths, html-inline)
- Creates `.parcelrc` config with path alias support
- Builds with Parcel (no source maps)
- Inlines all assets into single HTML using html-inline

### Step 4: Share Artifact with User

Finally, share the bundled HTML file in conversation with the user so they can view it as an artifact.

### Step 5: Testing/Visualizing the Artifact (Optional)

Note: This is a completely optional step. Only perform if necessary or requested.

To test/visualize the artifact, use available tools (including other Skills or built-in tools like Playwright or Puppeteer). In general, avoid testing the artifact upfront as it adds latency between the request and when the finished artifact can be seen. Test later, after presenting the artifact, if requested or if issues arise.

## Reference

- **shadcn/ui components**: https://ui.shadcn.com/docs/components

---

## Bản dịch tiếng Việt

# Web Artifacts Builder

Để xây dựng các artifact frontend claude.ai mạnh mẽ, hãy làm theo các bước sau:
1. Khởi tạo repo frontend bằng `scripts/init-artifact.sh`
2. Phát triển artifact của bạn bằng cách chỉnh sửa code đã sinh ra
3. Đóng gói toàn bộ code thành một file HTML duy nhất bằng `scripts/bundle-artifact.sh`
4. Hiển thị artifact cho người dùng
5. (Tùy chọn) Kiểm thử artifact

**Stack**: React 18 + TypeScript + Vite + Parcel (đóng gói) + Tailwind CSS + shadcn/ui

## Hướng dẫn Thiết kế & Phong cách

RẤT QUAN TRỌNG: Để tránh cái thường được gọi là "AI slop" (sản phẩm AI cẩu thả, rập khuôn), tránh dùng quá nhiều bố cục căn giữa, gradient màu tím, các góc bo tròn đồng nhất, và font Inter.

## Bắt đầu nhanh

### Bước 1: Khởi tạo dự án

Chạy script khởi tạo để tạo một dự án React mới:
```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

Việc này tạo ra một dự án được cấu hình đầy đủ với:
- ✅ React + TypeScript (qua Vite)
- ✅ Tailwind CSS 3.4.1 với hệ thống theming của shadcn/ui
- ✅ Alias đường dẫn (`@/`) đã được cấu hình
- ✅ 40+ component shadcn/ui đã được cài đặt sẵn
- ✅ Mọi phụ thuộc Radix UI đã được bao gồm
- ✅ Parcel đã được cấu hình để đóng gói (qua .parcelrc)
- ✅ Tương thích Node 18+ (tự động phát hiện và ghim phiên bản Vite)

### Bước 2: Phát triển Artifact của bạn

Để xây dựng artifact, hãy chỉnh sửa các file đã sinh ra. Xem **Các tác vụ phát triển thường gặp** bên dưới để được hướng dẫn.

### Bước 3: Đóng gói thành một file HTML duy nhất

Để đóng gói ứng dụng React thành một artifact HTML duy nhất:
```bash
bash scripts/bundle-artifact.sh
```

Việc này tạo ra `bundle.html` - một artifact tự chứa (self-contained) với toàn bộ JavaScript, CSS, và các phụ thuộc được nhúng inline. File này có thể được chia sẻ trực tiếp trong các cuộc trò chuyện Claude như một artifact.

**Yêu cầu**: Dự án của bạn phải có một `index.html` ở thư mục gốc.

**Script này làm gì**:
- Cài đặt các phụ thuộc đóng gói (parcel, @parcel/config-default, parcel-resolver-tspaths, html-inline)
- Tạo cấu hình `.parcelrc` với hỗ trợ alias đường dẫn
- Build bằng Parcel (không có source map)
- Nhúng inline mọi asset vào một HTML duy nhất bằng html-inline

### Bước 4: Chia sẻ Artifact với Người dùng

Cuối cùng, chia sẻ file HTML đã đóng gói trong cuộc trò chuyện với người dùng để họ có thể xem nó như một artifact.

### Bước 5: Kiểm thử/Trực quan hóa Artifact (Tùy chọn)

Lưu ý: Đây là một bước hoàn toàn tùy chọn. Chỉ thực hiện nếu cần thiết hoặc được yêu cầu.

Để kiểm thử/trực quan hóa artifact, hãy dùng các công cụ có sẵn (bao gồm các Skill khác hoặc công cụ tích hợp sẵn như Playwright hoặc Puppeteer). Nói chung, tránh kiểm thử artifact trước vì việc này làm tăng độ trễ giữa yêu cầu và thời điểm artifact hoàn thiện có thể được xem. Hãy kiểm thử sau, sau khi trình bày artifact, nếu được yêu cầu hoặc nếu phát sinh vấn đề.

## Tham khảo

- **Các component shadcn/ui**: https://ui.shadcn.com/docs/components