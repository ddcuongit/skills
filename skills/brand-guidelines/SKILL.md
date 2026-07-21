---
name: brand-guidelines
description: Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel. Use it when brand colors or style guidelines, visual formatting, or company design standards apply.
license: Complete terms in LICENSE.txt
---

# Anthropic Brand Styling

## Overview

To access Anthropic's official brand identity and style resources, use this skill.

**Keywords**: branding, corporate identity, visual identity, post-processing, styling, brand colors, typography, Anthropic brand, visual formatting, visual design

## Brand Guidelines

### Colors

**Main Colors:**

- Dark: `#141413` - Primary text and dark backgrounds
- Light: `#faf9f5` - Light backgrounds and text on dark
- Mid Gray: `#b0aea5` - Secondary elements
- Light Gray: `#e8e6dc` - Subtle backgrounds

**Accent Colors:**

- Orange: `#d97757` - Primary accent
- Blue: `#6a9bcc` - Secondary accent
- Green: `#788c5d` - Tertiary accent

### Typography

- **Headings**: Poppins (with Arial fallback)
- **Body Text**: Lora (with Georgia fallback)
- **Note**: Fonts should be pre-installed in your environment for best results

## Features

### Smart Font Application

- Applies Poppins font to headings (24pt and larger)
- Applies Lora font to body text
- Automatically falls back to Arial/Georgia if custom fonts unavailable
- Preserves readability across all systems

### Text Styling

- Headings (24pt+): Poppins font
- Body text: Lora font
- Smart color selection based on background
- Preserves text hierarchy and formatting

### Shape and Accent Colors

- Non-text shapes use accent colors
- Cycles through orange, blue, and green accents
- Maintains visual interest while staying on-brand

## Technical Details

### Font Management

- Uses system-installed Poppins and Lora fonts when available
- Provides automatic fallback to Arial (headings) and Georgia (body)
- No font installation required - works with existing system fonts
- For best results, pre-install Poppins and Lora fonts in your environment

### Color Application

- Uses RGB color values for precise brand matching
- Applied via python-pptx's RGBColor class
- Maintains color fidelity across different systems

---

## Bản dịch tiếng Việt

# Tạo phong cách theo Thương hiệu Anthropic

## Tổng quan

Để truy cập bộ nhận diện thương hiệu chính thức và tài nguyên phong cách của Anthropic, hãy dùng skill này.

**Từ khóa**: branding, nhận diện thương hiệu (corporate identity), nhận diện hình ảnh (visual identity), hậu xử lý (post-processing), tạo phong cách (styling), màu thương hiệu, typography, thương hiệu Anthropic, định dạng hình ảnh, thiết kế hình ảnh

## Hướng dẫn Thương hiệu

### Màu sắc

**Màu chính:**

- Dark: `#141413` - Văn bản chính và nền tối
- Light: `#faf9f5` - Nền sáng và chữ trên nền tối
- Mid Gray: `#b0aea5` - Các yếu tố phụ
- Light Gray: `#e8e6dc` - Nền tinh tế

**Màu điểm nhấn (Accent):**

- Orange: `#d97757` - Điểm nhấn chính
- Blue: `#6a9bcc` - Điểm nhấn phụ
- Green: `#788c5d` - Điểm nhấn thứ ba

### Typography

- **Tiêu đề**: Poppins (dự phòng Arial)
- **Văn bản thân bài**: Lora (dự phòng Georgia)
- **Lưu ý**: Các font nên được cài đặt sẵn trong môi trường của bạn để có kết quả tốt nhất

## Tính năng

### Áp dụng Font thông minh

- Áp dụng font Poppins cho tiêu đề (24pt trở lên)
- Áp dụng font Lora cho văn bản thân bài
- Tự động dự phòng sang Arial/Georgia nếu font tùy chỉnh không có sẵn
- Duy trì khả năng đọc trên mọi hệ thống

### Tạo phong cách Văn bản

- Tiêu đề (24pt+): font Poppins
- Văn bản thân bài: font Lora
- Lựa chọn màu thông minh dựa trên nền
- Duy trì thứ bậc và định dạng văn bản

### Màu Hình khối và Điểm nhấn

- Các hình khối không phải văn bản dùng màu điểm nhấn
- Luân phiên qua các điểm nhấn orange, blue, và green
- Duy trì sự thú vị thị giác trong khi vẫn đúng chuẩn thương hiệu

## Chi tiết Kỹ thuật

### Quản lý Font

- Dùng font Poppins và Lora đã cài đặt trên hệ thống khi có sẵn
- Cung cấp dự phòng tự động sang Arial (tiêu đề) và Georgia (thân bài)
- Không cần cài đặt font - hoạt động với font hệ thống có sẵn
- Để có kết quả tốt nhất, hãy cài đặt sẵn font Poppins và Lora trong môi trường của bạn

### Áp dụng Màu sắc

- Dùng giá trị màu RGB để khớp thương hiệu chính xác
- Áp dụng qua class RGBColor của python-pptx
- Duy trì độ trung thực màu sắc trên các hệ thống khác nhau
