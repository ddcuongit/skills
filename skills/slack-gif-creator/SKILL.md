---
name: slack-gif-creator
description: Knowledge and utilities for creating animated GIFs optimized for Slack. Provides constraints, validation tools, and animation concepts. Use when users request animated GIFs for Slack like "make me a GIF of X doing Y for Slack."
license: Complete terms in LICENSE.txt
---

# Slack GIF Creator

A toolkit providing utilities and knowledge for creating animated GIFs optimized for Slack.

## Slack Requirements

**Dimensions:**
- Emoji GIFs: 128x128 (recommended)
- Message GIFs: 480x480

**Parameters:**
- FPS: 10-30 (lower is smaller file size)
- Colors: 48-128 (fewer = smaller file size)
- Duration: Keep under 3 seconds for emoji GIFs

## Core Workflow

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. Create builder
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. Generate frames
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # Draw your animation using PIL primitives
    # (circles, polygons, lines, etc.)

    builder.add_frame(frame)

# 3. Save with optimization
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

## Drawing Graphics

### Working with User-Uploaded Images
If a user uploads an image, consider whether they want to:
- **Use it directly** (e.g., "animate this", "split this into frames")
- **Use it as inspiration** (e.g., "make something like this")

Load and work with images using PIL:
```python
from PIL import Image

uploaded = Image.open('file.png')
# Use directly, or just as reference for colors/style
```

### Drawing from Scratch
When drawing graphics from scratch, use PIL ImageDraw primitives:

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# Circles/ovals
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# Stars, triangles, any polygon
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# Lines
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# Rectangles
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**Don't use:** Emoji fonts (unreliable across platforms) or assume pre-packaged graphics exist in this skill.

### Making Graphics Look Good

Graphics should look polished and creative, not basic. Here's how:

**Use thicker lines** - Always set `width=2` or higher for outlines and lines. Thin lines (width=1) look choppy and amateurish.

**Add visual depth**:
- Use gradients for backgrounds (`create_gradient_background`)
- Layer multiple shapes for complexity (e.g., a star with a smaller star inside)

**Make shapes more interesting**:
- Don't just draw a plain circle - add highlights, rings, or patterns
- Stars can have glows (draw larger, semi-transparent versions behind)
- Combine multiple shapes (stars + sparkles, circles + rings)

**Pay attention to colors**:
- Use vibrant, complementary colors
- Add contrast (dark outlines on light shapes, light outlines on dark shapes)
- Consider the overall composition

**For complex shapes** (hearts, snowflakes, etc.):
- Use combinations of polygons and ellipses
- Calculate points carefully for symmetry
- Add details (a heart can have a highlight curve, snowflakes have intricate branches)

Be creative and detailed! A good Slack GIF should look polished, not like placeholder graphics.

## Available Utilities

### GIFBuilder (`core.gif_builder`)
Assembles frames and optimizes for Slack:
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # Add PIL Image
builder.add_frames(frames)  # Add list of frames
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

### Validators (`core.validators`)
Check if GIF meets Slack requirements:
```python
from core.validators import validate_gif, is_slack_ready

# Detailed validation
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# Quick check
if is_slack_ready('my.gif'):
    print("Ready!")
```

### Easing Functions (`core.easing`)
Smooth motion instead of linear:
```python
from core.easing import interpolate

# Progress from 0.0 to 1.0
t = i / (num_frames - 1)

# Apply easing
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# Available: linear, ease_in, ease_out, ease_in_out,
#           bounce_out, elastic_out, back_out
```

### Frame Helpers (`core.frame_composer`)
Convenience functions for common needs:
```python
from core.frame_composer import (
    create_blank_frame,         # Solid color background
    create_gradient_background,  # Vertical gradient
    draw_circle,                # Helper for circles
    draw_text,                  # Simple text rendering
    draw_star                   # 5-pointed star
)
```

## Animation Concepts

### Shake/Vibrate
Offset object position with oscillation:
- Use `math.sin()` or `math.cos()` with frame index
- Add small random variations for natural feel
- Apply to x and/or y position

### Pulse/Heartbeat
Scale object size rhythmically:
- Use `math.sin(t * frequency * 2 * math.pi)` for smooth pulse
- For heartbeat: two quick pulses then pause (adjust sine wave)
- Scale between 0.8 and 1.2 of base size

### Bounce
Object falls and bounces:
- Use `interpolate()` with `easing='bounce_out'` for landing
- Use `easing='ease_in'` for falling (accelerating)
- Apply gravity by increasing y velocity each frame

### Spin/Rotate
Rotate object around center:
- PIL: `image.rotate(angle, resample=Image.BICUBIC)`
- For wobble: use sine wave for angle instead of linear

### Fade In/Out
Gradually appear or disappear:
- Create RGBA image, adjust alpha channel
- Or use `Image.blend(image1, image2, alpha)`
- Fade in: alpha from 0 to 1
- Fade out: alpha from 1 to 0

### Slide
Move object from off-screen to position:
- Start position: outside frame bounds
- End position: target location
- Use `interpolate()` with `easing='ease_out'` for smooth stop
- For overshoot: use `easing='back_out'`

### Zoom
Scale and position for zoom effect:
- Zoom in: scale from 0.1 to 2.0, crop center
- Zoom out: scale from 2.0 to 1.0
- Can add motion blur for drama (PIL filter)

### Explode/Particle Burst
Create particles radiating outward:
- Generate particles with random angles and velocities
- Update each particle: `x += vx`, `y += vy`
- Add gravity: `vy += gravity_constant`
- Fade out particles over time (reduce alpha)

## Optimization Strategies

Only when asked to make the file size smaller, implement a few of the following methods:

1. **Fewer frames** - Lower FPS (10 instead of 20) or shorter duration
2. **Fewer colors** - `num_colors=48` instead of 128
3. **Smaller dimensions** - 128x128 instead of 480x480
4. **Remove duplicates** - `remove_duplicates=True` in save()
5. **Emoji mode** - `optimize_for_emoji=True` auto-optimizes

```python
# Maximum optimization for emoji
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

## Philosophy

This skill provides:
- **Knowledge**: Slack's requirements and animation concepts
- **Utilities**: GIFBuilder, validators, easing functions
- **Flexibility**: Create the animation logic using PIL primitives

It does NOT provide:
- Rigid animation templates or pre-made functions
- Emoji font rendering (unreliable across platforms)
- A library of pre-packaged graphics built into the skill

**Note on user uploads**: This skill doesn't include pre-built graphics, but if a user uploads an image, use PIL to load and work with it - interpret based on their request whether they want it used directly or just as inspiration.

Be creative! Combine concepts (bouncing + rotating, pulsing + sliding, etc.) and use PIL's full capabilities.

## Dependencies

```bash
pip install pillow imageio numpy
```

---

## Bản dịch tiếng Việt

# Slack GIF Creator

Một bộ công cụ cung cấp các tiện ích và kiến thức để tạo GIF động được tối ưu hóa cho Slack.

## Yêu cầu của Slack

**Kích thước:**
- GIF emoji: 128x128 (khuyến nghị)
- GIF tin nhắn: 480x480

**Tham số:**
- FPS: 10-30 (thấp hơn nghĩa là kích thước file nhỏ hơn)
- Màu sắc: 48-128 (ít hơn = kích thước file nhỏ hơn)
- Thời lượng: Giữ dưới 3 giây đối với GIF emoji

## Quy trình cốt lõi

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. Tạo builder
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. Tạo các khung hình
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # Vẽ hoạt ảnh của bạn bằng các nguyên hình (primitives) của PIL
    # (hình tròn, đa giác, đường thẳng, v.v.)

    builder.add_frame(frame)

# 3. Lưu với tối ưu hóa
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

## Vẽ đồ họa

### Làm việc với ảnh do người dùng tải lên
Nếu người dùng tải lên một ảnh, hãy cân nhắc xem họ muốn:
- **Sử dụng trực tiếp** (ví dụ: "animate this", "split this into frames")
- **Dùng làm nguồn cảm hứng** (ví dụ: "make something like this")

Tải và làm việc với ảnh bằng PIL:
```python
from PIL import Image

uploaded = Image.open('file.png')
# Sử dụng trực tiếp, hoặc chỉ làm tham chiếu cho màu sắc/phong cách
```

### Vẽ từ đầu
Khi vẽ đồ họa từ đầu, hãy dùng các nguyên hình ImageDraw của PIL:

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# Hình tròn/oval
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# Ngôi sao, tam giác, bất kỳ đa giác nào
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# Đường thẳng
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# Hình chữ nhật
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**Không nên dùng:** Font emoji (không đáng tin cậy trên các nền tảng khác nhau) hoặc giả định rằng có sẵn đồ họa đóng gói sẵn trong skill này.

### Làm cho đồ họa đẹp mắt hơn

Đồ họa nên trông bóng bẩy và sáng tạo, không nên đơn giản sơ sài. Cách thực hiện như sau:

**Dùng đường nét dày hơn** - Luôn đặt `width=2` trở lên cho viền và đường kẻ. Đường mảnh (width=1) trông giật cục và thiếu chuyên nghiệp.

**Thêm chiều sâu thị giác**:
- Dùng gradient cho nền (`create_gradient_background`)
- Xếp lớp nhiều hình để tạo độ phức tạp (ví dụ: một ngôi sao với ngôi sao nhỏ hơn bên trong)

**Làm cho hình dạng thú vị hơn**:
- Đừng chỉ vẽ một hình tròn trơn - hãy thêm điểm nhấn sáng, vòng tròn, hoặc hoa văn
- Ngôi sao có thể có hào quang (vẽ các phiên bản lớn hơn, bán trong suốt phía sau)
- Kết hợp nhiều hình dạng (ngôi sao + lấp lánh, hình tròn + vòng tròn)

**Chú ý đến màu sắc**:
- Dùng màu sắc rực rỡ, bổ trợ nhau
- Thêm độ tương phản (viền tối trên hình sáng màu, viền sáng trên hình tối màu)
- Cân nhắc bố cục tổng thể

**Với các hình dạng phức tạp** (trái tim, bông tuyết, v.v.):
- Dùng kết hợp đa giác và hình elip
- Tính toán các điểm cẩn thận để đảm bảo đối xứng
- Thêm chi tiết (trái tim có thể có đường cong ánh sáng, bông tuyết có các nhánh phức tạp)

Hãy sáng tạo và tỉ mỉ! Một GIF Slack tốt phải trông bóng bẩy, không giống như đồ họa placeholder.

## Các tiện ích có sẵn

### GIFBuilder (`core.gif_builder`)
Lắp ráp các khung hình và tối ưu hóa cho Slack:
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # Thêm một Image của PIL
builder.add_frames(frames)  # Thêm danh sách các khung hình
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

### Bộ kiểm định (`core.validators`)
Kiểm tra xem GIF có đáp ứng yêu cầu của Slack không:
```python
from core.validators import validate_gif, is_slack_ready

# Kiểm định chi tiết
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# Kiểm tra nhanh
if is_slack_ready('my.gif'):
    print("Ready!")
```

### Hàm easing (`core.easing`)
Chuyển động mượt mà thay vì tuyến tính:
```python
from core.easing import interpolate

# Tiến trình từ 0.0 đến 1.0
t = i / (num_frames - 1)

# Áp dụng easing
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# Có sẵn: linear, ease_in, ease_out, ease_in_out,
#           bounce_out, elastic_out, back_out
```

### Trợ giúp khung hình (`core.frame_composer`)
Các hàm tiện lợi cho các nhu cầu phổ biến:
```python
from core.frame_composer import (
    create_blank_frame,         # Nền màu đơn sắc
    create_gradient_background,  # Gradient theo chiều dọc
    draw_circle,                # Hàm hỗ trợ vẽ hình tròn
    draw_text,                  # Vẽ chữ đơn giản
    draw_star                   # Ngôi sao 5 cánh
)
```

## Các khái niệm hoạt ảnh

### Rung/Lắc (Shake/Vibrate)
Dịch chuyển vị trí đối tượng theo dao động:
- Dùng `math.sin()` hoặc `math.cos()` với chỉ số khung hình
- Thêm các biến thiên ngẫu nhiên nhỏ để tạo cảm giác tự nhiên
- Áp dụng cho vị trí x và/hoặc y

### Đập nhịp/Nhịp tim (Pulse/Heartbeat)
Thay đổi kích thước đối tượng theo nhịp điệu:
- Dùng `math.sin(t * frequency * 2 * math.pi)` để tạo nhịp mượt mà
- Đối với nhịp tim: hai lần đập nhanh rồi tạm dừng (điều chỉnh sóng sin)
- Thu phóng trong khoảng 0.8 đến 1.2 so với kích thước gốc

### Nảy (Bounce)
Đối tượng rơi xuống và nảy lên:
- Dùng `interpolate()` với `easing='bounce_out'` khi tiếp đất
- Dùng `easing='ease_in'` khi rơi (tăng tốc)
- Áp dụng trọng lực bằng cách tăng vận tốc y mỗi khung hình

### Xoay (Spin/Rotate)
Xoay đối tượng quanh tâm:
- PIL: `image.rotate(angle, resample=Image.BICUBIC)`
- Để tạo hiệu ứng lắc lư: dùng sóng sin cho góc thay vì tuyến tính

### Mờ dần vào/ra (Fade In/Out)
Xuất hiện hoặc biến mất dần dần:
- Tạo ảnh RGBA, điều chỉnh kênh alpha
- Hoặc dùng `Image.blend(image1, image2, alpha)`
- Fade in: alpha từ 0 đến 1
- Fade out: alpha từ 1 đến 0

### Trượt (Slide)
Di chuyển đối tượng từ ngoài khung hình vào vị trí:
- Vị trí bắt đầu: nằm ngoài ranh giới khung hình
- Vị trí kết thúc: vị trí đích
- Dùng `interpolate()` với `easing='ease_out'` để dừng mượt mà
- Để tạo hiệu ứng vượt quá rồi quay lại: dùng `easing='back_out'`

### Thu phóng (Zoom)
Thu phóng và định vị cho hiệu ứng zoom:
- Zoom in: thu phóng từ 0.1 đến 2.0, cắt phần trung tâm
- Zoom out: thu phóng từ 2.0 đến 1.0
- Có thể thêm hiệu ứng mờ chuyển động (motion blur) để tăng kịch tính (bộ lọc PIL)

### Nổ/Tung mảnh (Explode/Particle Burst)
Tạo các hạt tỏa ra ngoài:
- Sinh ra các hạt với góc và vận tốc ngẫu nhiên
- Cập nhật từng hạt: `x += vx`, `y += vy`
- Thêm trọng lực: `vy += gravity_constant`
- Làm mờ dần các hạt theo thời gian (giảm alpha)

## Chiến lược tối ưu hóa

Chỉ khi được yêu cầu giảm kích thước file, hãy áp dụng một vài phương pháp sau:

1. **Ít khung hình hơn** - Giảm FPS (10 thay vì 20) hoặc rút ngắn thời lượng
2. **Ít màu hơn** - `num_colors=48` thay vì 128
3. **Kích thước nhỏ hơn** - 128x128 thay vì 480x480
4. **Loại bỏ trùng lặp** - `remove_duplicates=True` trong save()
5. **Chế độ emoji** - `optimize_for_emoji=True` tự động tối ưu hóa

```python
# Tối ưu hóa tối đa cho emoji
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

## Triết lý

Skill này cung cấp:
- **Kiến thức**: Yêu cầu của Slack và các khái niệm hoạt ảnh
- **Tiện ích**: GIFBuilder, các bộ kiểm định, hàm easing
- **Sự linh hoạt**: Tạo logic hoạt ảnh bằng các nguyên hình của PIL

Skill này KHÔNG cung cấp:
- Các mẫu hoạt ảnh cứng nhắc hoặc hàm dựng sẵn
- Kết xuất font emoji (không đáng tin cậy trên các nền tảng khác nhau)
- Một thư viện đồ họa đóng gói sẵn tích hợp trong skill

**Lưu ý về ảnh người dùng tải lên**: Skill này không bao gồm đồ họa dựng sẵn, nhưng nếu người dùng tải lên một ảnh, hãy dùng PIL để tải và làm việc với nó - diễn giải theo yêu cầu của họ xem họ muốn dùng trực tiếp hay chỉ làm nguồn cảm hứng.

Hãy sáng tạo! Kết hợp các khái niệm (nảy + xoay, đập nhịp + trượt, v.v.) và tận dụng toàn bộ khả năng của PIL.

## Các phụ thuộc

```bash
pip install pillow imageio numpy
```
