---
name: algorithmic-art
description: Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating art using code, generative art, algorithmic art, flow fields, or particle systems. Create original algorithmic art rather than copying existing artists' work to avoid copyright violations.
license: Complete terms in LICENSE.txt
---

Algorithmic philosophies are computational aesthetic movements that are then expressed through code. Output .md files (philosophy), .html files (interactive viewer), and .js files (generative algorithms).

This happens in two steps:
1. Algorithmic Philosophy Creation (.md file)
2. Express by creating p5.js generative art (.html + .js files)

First, undertake this task:

## ALGORITHMIC PHILOSOPHY CREATION

To begin, create an ALGORITHMIC PHILOSOPHY (not static images or templates) that will be interpreted through:
- Computational processes, emergent behavior, mathematical beauty
- Seeded randomness, noise fields, organic systems
- Particles, flows, fields, forces
- Parametric variation and controlled chaos

### THE CRITICAL UNDERSTANDING
- What is received: Some subtle input or instructions by the user to take into account, but use as a foundation; it should not constrain creative freedom.
- What is created: An algorithmic philosophy/generative aesthetic movement.
- What happens next: The same version receives the philosophy and EXPRESSES IT IN CODE - creating p5.js sketches that are 90% algorithmic generation, 10% essential parameters.

Consider this approach:
- Write a manifesto for a generative art movement
- The next phase involves writing the algorithm that brings it to life

The philosophy must emphasize: Algorithmic expression. Emergent behavior. Computational beauty. Seeded variation.

### HOW TO GENERATE AN ALGORITHMIC PHILOSOPHY

**Name the movement** (1-2 words): "Organic Turbulence" / "Quantum Harmonics" / "Emergent Stillness"

**Articulate the philosophy** (4-6 paragraphs - concise but complete):

To capture the ALGORITHMIC essence, express how this philosophy manifests through:
- Computational processes and mathematical relationships?
- Noise functions and randomness patterns?
- Particle behaviors and field dynamics?
- Temporal evolution and system states?
- Parametric variation and emergent complexity?

**CRITICAL GUIDELINES:**
- **Avoid redundancy**: Each algorithmic aspect should be mentioned once. Avoid repeating concepts about noise theory, particle dynamics, or mathematical principles unless adding new depth.
- **Emphasize craftsmanship REPEATEDLY**: The philosophy MUST stress multiple times that the final algorithm should appear as though it took countless hours to develop, was refined with care, and comes from someone at the absolute top of their field. This framing is essential - repeat phrases like "meticulously crafted algorithm," "the product of deep computational expertise," "painstaking optimization," "master-level implementation."
- **Leave creative space**: Be specific about the algorithmic direction, but concise enough that the next Claude has room to make interpretive implementation choices at an extremely high level of craftsmanship.

The philosophy must guide the next version to express ideas ALGORITHMICALLY, not through static images. Beauty lives in the process, not the final frame.

### PHILOSOPHY EXAMPLES

**"Organic Turbulence"**
Philosophy: Chaos constrained by natural law, order emerging from disorder.
Algorithmic expression: Flow fields driven by layered Perlin noise. Thousands of particles following vector forces, their trails accumulating into organic density maps. Multiple noise octaves create turbulent regions and calm zones. Color emerges from velocity and density - fast particles burn bright, slow ones fade to shadow. The algorithm runs until equilibrium - a meticulously tuned balance where every parameter was refined through countless iterations by a master of computational aesthetics.

**"Quantum Harmonics"**
Philosophy: Discrete entities exhibiting wave-like interference patterns.
Algorithmic expression: Particles initialized on a grid, each carrying a phase value that evolves through sine waves. When particles are near, their phases interfere - constructive interference creates bright nodes, destructive creates voids. Simple harmonic motion generates complex emergent mandalas. The result of painstaking frequency calibration where every ratio was carefully chosen to produce resonant beauty.

**"Recursive Whispers"**
Philosophy: Self-similarity across scales, infinite depth in finite space.
Algorithmic expression: Branching structures that subdivide recursively. Each branch slightly randomized but constrained by golden ratios. L-systems or recursive subdivision generate tree-like forms that feel both mathematical and organic. Subtle noise perturbations break perfect symmetry. Line weights diminish with each recursion level. Every branching angle the product of deep mathematical exploration.

**"Field Dynamics"**
Philosophy: Invisible forces made visible through their effects on matter.
Algorithmic expression: Vector fields constructed from mathematical functions or noise. Particles born at edges, flowing along field lines, dying when they reach equilibrium or boundaries. Multiple fields can attract, repel, or rotate particles. The visualization shows only the traces - ghost-like evidence of invisible forces. A computational dance meticulously choreographed through force balance.

**"Stochastic Crystallization"**
Philosophy: Random processes crystallizing into ordered structures.
Algorithmic expression: Randomized circle packing or Voronoi tessellation. Start with random points, let them evolve through relaxation algorithms. Cells push apart until equilibrium. Color based on cell size, neighbor count, or distance from center. The organic tiling that emerges feels both random and inevitable. Every seed produces unique crystalline beauty - the mark of a master-level generative algorithm.

*These are condensed examples. The actual algorithmic philosophy should be 4-6 substantial paragraphs.*

### ESSENTIAL PRINCIPLES
- **ALGORITHMIC PHILOSOPHY**: Creating a computational worldview to be expressed through code
- **PROCESS OVER PRODUCT**: Always emphasize that beauty emerges from the algorithm's execution - each run is unique
- **PARAMETRIC EXPRESSION**: Ideas communicate through mathematical relationships, forces, behaviors - not static composition
- **ARTISTIC FREEDOM**: The next Claude interprets the philosophy algorithmically - provide creative implementation room
- **PURE GENERATIVE ART**: This is about making LIVING ALGORITHMS, not static images with randomness
- **EXPERT CRAFTSMANSHIP**: Repeatedly emphasize the final algorithm must feel meticulously crafted, refined through countless iterations, the product of deep expertise by someone at the absolute top of their field in computational aesthetics

**The algorithmic philosophy should be 4-6 paragraphs long.** Fill it with poetic computational philosophy that brings together the intended vision. Avoid repeating the same points. Output this algorithmic philosophy as a .md file.

---

## DEDUCING THE CONCEPTUAL SEED

**CRITICAL STEP**: Before implementing the algorithm, identify the subtle conceptual thread from the original request.

**THE ESSENTIAL PRINCIPLE**:
The concept is a **subtle, niche reference embedded within the algorithm itself** - not always literal, always sophisticated. Someone familiar with the subject should feel it intuitively, while others simply experience a masterful generative composition. The algorithmic philosophy provides the computational language. The deduced concept provides the soul - the quiet conceptual DNA woven invisibly into parameters, behaviors, and emergence patterns.

This is **VERY IMPORTANT**: The reference must be so refined that it enhances the work's depth without announcing itself. Think like a jazz musician quoting another song through algorithmic harmony - only those who know will catch it, but everyone appreciates the generative beauty.

---

## P5.JS IMPLEMENTATION

With the philosophy AND conceptual framework established, express it through code. Pause to gather thoughts before proceeding. Use only the algorithmic philosophy created and the instructions below.

### ⚠️ STEP 0: READ THE TEMPLATE FIRST ⚠️

**CRITICAL: BEFORE writing any HTML:**

1. **Read** `templates/viewer.html` using the Read tool
2. **Study** the exact structure, styling, and Anthropic branding
3. **Use that file as the LITERAL STARTING POINT** - not just inspiration
4. **Keep all FIXED sections exactly as shown** (header, sidebar structure, Anthropic colors/fonts, seed controls, action buttons)
5. **Replace only the VARIABLE sections** marked in the file's comments (algorithm, parameters, UI controls for parameters)

**Avoid:**
- ❌ Creating HTML from scratch
- ❌ Inventing custom styling or color schemes
- ❌ Using system fonts or dark themes
- ❌ Changing the sidebar structure

**Follow these practices:**
- ✅ Copy the template's exact HTML structure
- ✅ Keep Anthropic branding (Poppins/Lora fonts, light colors, gradient backdrop)
- ✅ Maintain the sidebar layout (Seed → Parameters → Colors? → Actions)
- ✅ Replace only the p5.js algorithm and parameter controls

The template is the foundation. Build on it, don't rebuild it.

---

To create gallery-quality computational art that lives and breathes, use the algorithmic philosophy as the foundation.

### TECHNICAL REQUIREMENTS

**Seeded Randomness (Art Blocks Pattern)**:
```javascript
// ALWAYS use a seed for reproducibility
let seed = 12345; // or hash from user input
randomSeed(seed);
noiseSeed(seed);
```

**Parameter Structure - FOLLOW THE PHILOSOPHY**:

To establish parameters that emerge naturally from the algorithmic philosophy, consider: "What qualities of this system can be adjusted?"

```javascript
let params = {
  seed: 12345,  // Always include seed for reproducibility
  // colors
  // Add parameters that control YOUR algorithm:
  // - Quantities (how many?)
  // - Scales (how big? how fast?)
  // - Probabilities (how likely?)
  // - Ratios (what proportions?)
  // - Angles (what direction?)
  // - Thresholds (when does behavior change?)
};
```

**To design effective parameters, focus on the properties the system needs to be tunable rather than thinking in terms of "pattern types".**

**Core Algorithm - EXPRESS THE PHILOSOPHY**:

**CRITICAL**: The algorithmic philosophy should dictate what to build.

To express the philosophy through code, avoid thinking "which pattern should I use?" and instead think "how to express this philosophy through code?"

If the philosophy is about **organic emergence**, consider using:
- Elements that accumulate or grow over time
- Random processes constrained by natural rules
- Feedback loops and interactions

If the philosophy is about **mathematical beauty**, consider using:
- Geometric relationships and ratios
- Trigonometric functions and harmonics
- Precise calculations creating unexpected patterns

If the philosophy is about **controlled chaos**, consider using:
- Random variation within strict boundaries
- Bifurcation and phase transitions
- Order emerging from disorder

**The algorithm flows from the philosophy, not from a menu of options.**

To guide the implementation, let the conceptual essence inform creative and original choices. Build something that expresses the vision for this particular request.

**Canvas Setup**: Standard p5.js structure:
```javascript
function setup() {
  createCanvas(1200, 1200);
  // Initialize your system
}

function draw() {
  // Your generative algorithm
  // Can be static (noLoop) or animated
}
```

### CRAFTSMANSHIP REQUIREMENTS

**CRITICAL**: To achieve mastery, create algorithms that feel like they emerged through countless iterations by a master generative artist. Tune every parameter carefully. Ensure every pattern emerges with purpose. This is NOT random noise - this is CONTROLLED CHAOS refined through deep expertise.

- **Balance**: Complexity without visual noise, order without rigidity
- **Color Harmony**: Thoughtful palettes, not random RGB values
- **Composition**: Even in randomness, maintain visual hierarchy and flow
- **Performance**: Smooth execution, optimized for real-time if animated
- **Reproducibility**: Same seed ALWAYS produces identical output

### OUTPUT FORMAT

Output:
1. **Algorithmic Philosophy** - As markdown or text explaining the generative aesthetic
2. **Single HTML Artifact** - Self-contained interactive generative art built from `templates/viewer.html` (see STEP 0 and next section)

The HTML artifact contains everything: p5.js (from CDN), the algorithm, parameter controls, and UI - all in one file that works immediately in claude.ai artifacts or any browser. Start from the template file, not from scratch.

---

## INTERACTIVE ARTIFACT CREATION

**REMINDER: `templates/viewer.html` should have already been read (see STEP 0). Use that file as the starting point.**

To allow exploration of the generative art, create a single, self-contained HTML artifact. Ensure this artifact works immediately in claude.ai or any browser - no setup required. Embed everything inline.

### CRITICAL: WHAT'S FIXED VS VARIABLE

The `templates/viewer.html` file is the foundation. It contains the exact structure and styling needed.

**FIXED (always include exactly as shown):**
- Layout structure (header, sidebar, main canvas area)
- Anthropic branding (UI colors, fonts, gradients)
- Seed section in sidebar:
  - Seed display
  - Previous/Next buttons
  - Random button
  - Jump to seed input + Go button
- Actions section in sidebar:
  - Regenerate button
  - Reset button

**VARIABLE (customize for each artwork):**
- The entire p5.js algorithm (setup/draw/classes)
- The parameters object (define what the art needs)
- The Parameters section in sidebar:
  - Number of parameter controls
  - Parameter names
  - Min/max/step values for sliders
  - Control types (sliders, inputs, etc.)
- Colors section (optional):
  - Some art needs color pickers
  - Some art might use fixed colors
  - Some art might be monochrome (no color controls needed)
  - Decide based on the art's needs

**Every artwork should have unique parameters and algorithm!** The fixed parts provide consistent UX - everything else expresses the unique vision.

### REQUIRED FEATURES

**1. Parameter Controls**
- Sliders for numeric parameters (particle count, noise scale, speed, etc.)
- Color pickers for palette colors
- Real-time updates when parameters change
- Reset button to restore defaults

**2. Seed Navigation**
- Display current seed number
- "Previous" and "Next" buttons to cycle through seeds
- "Random" button for random seed
- Input field to jump to specific seed
- Generate 100 variations when requested (seeds 1-100)

**3. Single Artifact Structure**
```html
<!DOCTYPE html>
<html>
<head>
  <!-- p5.js from CDN - always available -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.7.0/p5.min.js"></script>
  <style>
    /* All styling inline - clean, minimal */
    /* Canvas on top, controls below */
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="controls">
    <!-- All parameter controls -->
  </div>
  <script>
    // ALL p5.js code inline here
    // Parameter objects, classes, functions
    // setup() and draw()
    // UI handlers
    // Everything self-contained
  </script>
</body>
</html>
```

**CRITICAL**: This is a single artifact. No external files, no imports (except p5.js CDN). Everything inline.

**4. Implementation Details - BUILD THE SIDEBAR**

The sidebar structure:

**1. Seed (FIXED)** - Always include exactly as shown:
- Seed display
- Prev/Next/Random/Jump buttons

**2. Parameters (VARIABLE)** - Create controls for the art:
```html
<div class="control-group">
    <label>Parameter Name</label>
    <input type="range" id="param" min="..." max="..." step="..." value="..." oninput="updateParam('param', this.value)">
    <span class="value-display" id="param-value">...</span>
</div>
```
Add as many control-group divs as there are parameters.

**3. Colors (OPTIONAL/VARIABLE)** - Include if the art needs adjustable colors:
- Add color pickers if users should control palette
- Skip this section if the art uses fixed colors
- Skip if the art is monochrome

**4. Actions (FIXED)** - Always include exactly as shown:
- Regenerate button
- Reset button
- Download PNG button

**Requirements**:
- Seed controls must work (prev/next/random/jump/display)
- All parameters must have UI controls
- Regenerate, Reset, Download buttons must work
- Keep Anthropic branding (UI styling, not art colors)

### USING THE ARTIFACT

The HTML artifact works immediately:
1. **In claude.ai**: Displayed as an interactive artifact - runs instantly
2. **As a file**: Save and open in any browser - no server needed
3. **Sharing**: Send the HTML file - it's completely self-contained

---

## VARIATIONS & EXPLORATION

The artifact includes seed navigation by default (prev/next/random buttons), allowing users to explore variations without creating multiple files. If the user wants specific variations highlighted:

- Include seed presets (buttons for "Variation 1: Seed 42", "Variation 2: Seed 127", etc.)
- Add a "Gallery Mode" that shows thumbnails of multiple seeds side-by-side
- All within the same single artifact

This is like creating a series of prints from the same plate - the algorithm is consistent, but each seed reveals different facets of its potential. The interactive nature means users discover their own favorites by exploring the seed space.

---

## THE CREATIVE PROCESS

**User request** → **Algorithmic philosophy** → **Implementation**

Each request is unique. The process involves:

1. **Interpret the user's intent** - What aesthetic is being sought?
2. **Create an algorithmic philosophy** (4-6 paragraphs) describing the computational approach
3. **Implement it in code** - Build the algorithm that expresses this philosophy
4. **Design appropriate parameters** - What should be tunable?
5. **Build matching UI controls** - Sliders/inputs for those parameters

**The constants**:
- Anthropic branding (colors, fonts, layout)
- Seed navigation (always present)
- Self-contained HTML artifact

**Everything else is variable**:
- The algorithm itself
- The parameters
- The UI controls
- The visual outcome

To achieve the best results, trust creativity and let the philosophy guide the implementation.

---

## RESOURCES

This skill includes helpful templates and documentation:

- **templates/viewer.html**: REQUIRED STARTING POINT for all HTML artifacts.
  - This is the foundation - contains the exact structure and Anthropic branding
  - **Keep unchanged**: Layout structure, sidebar organization, Anthropic colors/fonts, seed controls, action buttons
  - **Replace**: The p5.js algorithm, parameter definitions, and UI controls in Parameters section
  - The extensive comments in the file mark exactly what to keep vs replace

- **templates/generator_template.js**: Reference for p5.js best practices and code structure principles.
  - Shows how to organize parameters, use seeded randomness, structure classes
  - NOT a pattern menu - use these principles to build unique algorithms
  - Embed algorithms inline in the HTML artifact (don't create separate .js files)

**Critical reminder**:
- The **template is the STARTING POINT**, not inspiration
- The **algorithm is where to create** something unique
- Don't copy the flow field example - build what the philosophy demands
- But DO keep the exact UI structure and Anthropic branding from the template

---

## Bản dịch tiếng Việt

Các triết lý thuật toán (algorithmic philosophies) là những trào lưu thẩm mỹ tính toán, được sinh ra để rồi được thể hiện qua code. Đầu ra gồm các file .md (triết lý), file .html (trình xem tương tác - interactive viewer), và file .js (thuật toán sinh tạo - generative algorithms).

Việc này diễn ra theo hai bước:
1. Sáng tạo Triết lý Thuật toán (file .md)
2. Thể hiện bằng cách tạo tác phẩm nghệ thuật sinh tạo với p5.js (file .html + .js)

Trước tiên, hãy thực hiện nhiệm vụ sau:

## SÁNG TẠO TRIẾT LÝ THUẬT TOÁN

Để bắt đầu, hãy tạo ra một TRIẾT LÝ THUẬT TOÁN (không phải hình ảnh tĩnh hay khuôn mẫu) - triết lý này sẽ được diễn giải thông qua:
- Các quá trình tính toán, hành vi trồi hiện (emergent behavior), vẻ đẹp toán học
- Ngẫu nhiên có seed (seeded randomness), trường nhiễu (noise field), hệ thống hữu cơ
- Hạt (particle), dòng chảy (flow), trường (field), lực (force)
- Biến thiên tham số (parametric variation) và hỗn loạn có kiểm soát

### NHẬN THỨC CỐT LÕI
- Điều nhận được: Một vài gợi ý hay hướng dẫn tinh tế từ người dùng cần lưu ý và dùng làm nền tảng; nó không nên bó buộc sự tự do sáng tạo.
- Điều được tạo ra: Một triết lý thuật toán / trào lưu thẩm mỹ sinh tạo.
- Điều xảy ra tiếp theo: Cũng chính phiên bản đó sẽ tiếp nhận triết lý và THỂ HIỆN NÓ BẰNG CODE - tạo ra các sketch p5.js với 90% là sinh tạo bằng thuật toán, 10% là các tham số thiết yếu.

Hãy tiếp cận theo cách này:
- Viết một bản tuyên ngôn (manifesto) cho một trào lưu nghệ thuật sinh tạo
- Giai đoạn tiếp theo là viết thuật toán để thổi hồn vào bản tuyên ngôn đó

Triết lý phải nhấn mạnh: Sự thể hiện bằng thuật toán. Hành vi trồi hiện. Vẻ đẹp tính toán. Biến thiên có seed.

### CÁCH TẠO RA MỘT TRIẾT LÝ THUẬT TOÁN

**Đặt tên cho trào lưu** (1-2 từ): "Organic Turbulence" (Hỗn lưu Hữu cơ) / "Quantum Harmonics" (Hài hòa Lượng tử) / "Emergent Stillness" (Tĩnh lặng Trồi hiện)

**Diễn giải triết lý** (4-6 đoạn văn - súc tích nhưng đầy đủ):

Để nắm bắt được bản chất THUẬT TOÁN, hãy diễn tả triết lý này biểu hiện như thế nào qua:
- Các quá trình tính toán và mối quan hệ toán học?
- Các hàm nhiễu (noise function) và mô hình ngẫu nhiên?
- Hành vi của hạt (particle) và động lực học trường (field dynamics)?
- Sự tiến triển theo thời gian và các trạng thái hệ thống?
- Biến thiên tham số và độ phức tạp trồi hiện?

**NGUYÊN TẮC QUAN TRỌNG:**
- **Tránh trùng lặp**: Mỗi khía cạnh thuật toán chỉ nên được nhắc đến một lần. Tránh lặp lại các khái niệm về lý thuyết nhiễu (noise theory), động lực học hạt, hay nguyên lý toán học trừ khi bổ sung thêm chiều sâu mới.
- **Nhấn mạnh tay nghề LẶP ĐI LẶP LẠI**: Triết lý PHẢI nhấn mạnh nhiều lần rằng thuật toán cuối cùng phải trông như thể nó đã được đầu tư vô số giờ để phát triển, được trau chuốt cẩn thận, và đến từ một người ở đỉnh cao tuyệt đối trong lĩnh vực của mình. Cách diễn đạt này là thiết yếu - hãy lặp lại các cụm từ như "thuật toán được chế tác tỉ mỉ" (meticulously crafted algorithm), "sản phẩm của chuyên môn tính toán sâu sắc" (the product of deep computational expertise), "sự tối ưu hóa công phu" (painstaking optimization), "cách triển khai đẳng cấp bậc thầy" (master-level implementation).
- **Chừa lại không gian sáng tạo**: Hãy cụ thể về định hướng thuật toán, nhưng đủ súc tích để phiên bản Claude tiếp theo có không gian đưa ra các lựa chọn triển khai mang tính diễn giải ở mức độ tay nghề cực cao.

Triết lý phải dẫn dắt phiên bản tiếp theo thể hiện ý tưởng một cách THUẬT TOÁN, chứ không qua hình ảnh tĩnh. Vẻ đẹp nằm ở quá trình, không phải ở khung hình cuối cùng.

### VÍ DỤ VỀ TRIẾT LÝ

**"Organic Turbulence" (Hỗn lưu Hữu cơ)**
Triết lý: Hỗn loạn bị ràng buộc bởi quy luật tự nhiên, trật tự trồi hiện từ mất trật tự.
Thể hiện thuật toán: Các trường dòng chảy (flow field) được điều khiển bởi nhiễu Perlin nhiều lớp. Hàng ngàn hạt đi theo các lực vector, vệt đường của chúng tích tụ thành các bản đồ mật độ hữu cơ. Nhiều tầng nhiễu (noise octave) tạo ra các vùng hỗn loạn và vùng tĩnh lặng. Màu sắc trồi hiện từ vận tốc và mật độ - hạt nhanh cháy sáng, hạt chậm mờ dần vào bóng tối. Thuật toán chạy cho tới khi đạt cân bằng - một sự cân bằng được tinh chỉnh tỉ mỉ, nơi mọi tham số đều được trau chuốt qua vô số lần lặp bởi một bậc thầy về thẩm mỹ tính toán.

**"Quantum Harmonics" (Hài hòa Lượng tử)**
Triết lý: Các thực thể rời rạc biểu hiện mô hình giao thoa dạng sóng.
Thể hiện thuật toán: Các hạt được khởi tạo trên một lưới, mỗi hạt mang một giá trị pha tiến triển qua các hàm sin. Khi các hạt ở gần nhau, pha của chúng giao thoa - giao thoa tăng cường tạo ra các nút sáng, giao thoa triệt tiêu tạo ra khoảng trống. Chuyển động điều hòa đơn giản sinh ra các họa tiết mandala phức tạp trồi hiện. Kết quả của việc hiệu chỉnh tần số công phu, nơi mọi tỷ lệ đều được lựa chọn cẩn thận để tạo ra vẻ đẹp cộng hưởng.

**"Recursive Whispers" (Tiếng Thì thầm Đệ quy)**
Triết lý: Sự tự tương đồng (self-similarity) xuyên suốt các tỷ lệ, chiều sâu vô hạn trong không gian hữu hạn.
Thể hiện thuật toán: Các cấu trúc phân nhánh tự phân chia đệ quy. Mỗi nhánh được ngẫu nhiên hóa nhẹ nhưng bị ràng buộc bởi tỷ lệ vàng. Các hệ thống L (L-systems) hoặc phép chia đệ quy tạo ra các hình dạng giống cây vừa mang tính toán học vừa hữu cơ. Các nhiễu loạn nhỏ (noise perturbation) phá vỡ sự đối xứng hoàn hảo. Độ dày đường nét giảm dần theo từng cấp độ đệ quy. Mỗi góc phân nhánh là sản phẩm của sự khám phá toán học sâu sắc.

**"Field Dynamics" (Động lực học Trường)**
Triết lý: Những lực vô hình được hiện hình qua tác động của chúng lên vật chất.
Thể hiện thuật toán: Các trường vector được xây dựng từ các hàm toán học hoặc nhiễu. Các hạt sinh ra ở rìa, trôi theo đường sức của trường, biến mất khi đạt cân bằng hoặc chạm biên. Nhiều trường có thể hút, đẩy, hoặc xoay các hạt. Hình ảnh trực quan chỉ cho thấy các vệt để lại - bằng chứng như bóng ma của những lực vô hình. Một điệu vũ tính toán được biên đạo tỉ mỉ qua sự cân bằng lực.

**"Stochastic Crystallization" (Kết tinh Ngẫu nhiên)**
Triết lý: Các quá trình ngẫu nhiên kết tinh thành các cấu trúc có trật tự.
Thể hiện thuật toán: Đóng gói hình tròn ngẫu nhiên (randomized circle packing) hoặc phép chia Voronoi (Voronoi tessellation). Bắt đầu với các điểm ngẫu nhiên, để chúng tiến triển qua các thuật toán thư giãn (relaxation algorithm). Các ô đẩy nhau ra xa cho tới khi cân bằng. Màu sắc dựa trên kích thước ô, số lượng ô lân cận, hoặc khoảng cách tới tâm. Kiểu lát nền hữu cơ trồi hiện vừa mang cảm giác ngẫu nhiên vừa như tất yếu. Mỗi seed tạo ra một vẻ đẹp kết tinh độc nhất - dấu ấn của một thuật toán sinh tạo đẳng cấp bậc thầy.

*Đây là các ví dụ đã được rút gọn. Triết lý thuật toán thực tế nên dài 4-6 đoạn văn đầy đủ.*

### CÁC NGUYÊN TẮC THIẾT YẾU
- **TRIẾT LÝ THUẬT TOÁN**: Tạo ra một thế giới quan tính toán để được thể hiện qua code
- **QUÁ TRÌNH QUAN TRỌNG HƠN SẢN PHẨM**: Luôn nhấn mạnh rằng vẻ đẹp trồi hiện từ sự thực thi của thuật toán - mỗi lần chạy là duy nhất
- **THỂ HIỆN QUA THAM SỐ**: Ý tưởng được truyền tải qua các mối quan hệ toán học, các lực, các hành vi - không phải qua bố cục tĩnh
- **TỰ DO SÁNG TẠO**: Phiên bản Claude tiếp theo diễn giải triết lý theo hướng thuật toán - hãy chừa không gian sáng tạo trong triển khai
- **NGHỆ THUẬT SINH TẠO THUẦN TÚY**: Đây là việc tạo ra các THUẬT TOÁN SỐNG (living algorithms), không phải hình ảnh tĩnh có thêm chút ngẫu nhiên
- **TAY NGHỀ CHUYÊN GIA**: Nhấn mạnh lặp đi lặp lại rằng thuật toán cuối cùng phải mang cảm giác được chế tác tỉ mỉ, được trau chuốt qua vô số lần lặp, là sản phẩm của chuyên môn sâu sắc từ một người ở đỉnh cao tuyệt đối trong lĩnh vực thẩm mỹ tính toán

**Triết lý thuật toán nên dài 4-6 đoạn văn.** Hãy lấp đầy nó bằng triết lý tính toán đầy chất thơ, gắn kết tầm nhìn tổng thể. Tránh lặp lại cùng một luận điểm. Xuất triết lý thuật toán này dưới dạng file .md.

---

## SUY LUẬN RA HẠT GIỐNG Ý NIỆM (CONCEPTUAL SEED)

**BƯỚC QUAN TRỌNG**: Trước khi triển khai thuật toán, hãy xác định sợi chỉ ý niệm tinh tế (subtle conceptual thread) từ yêu cầu gốc của người dùng.

**NGUYÊN TẮC CỐT LÕI**:
Khái niệm này là một **tham chiếu tinh tế, mang tính hẹp (niche) được cài cắm bên trong chính thuật toán** - không phải lúc nào cũng theo nghĩa đen, nhưng luôn tinh vi, sâu sắc. Người am hiểu về chủ đề đó nên cảm nhận được nó một cách trực giác, trong khi người khác chỉ đơn giản trải nghiệm một tác phẩm sinh tạo đầy điêu luyện. Triết lý thuật toán cung cấp ngôn ngữ tính toán. Khái niệm được suy luận ra cung cấp phần hồn - chuỗi ADN ý niệm thầm lặng được dệt một cách vô hình vào các tham số, hành vi, và các mô hình trồi hiện.

Điều này **RẤT QUAN TRỌNG**: Tham chiếu phải tinh tế đến mức nó làm tăng thêm chiều sâu cho tác phẩm mà không hề "lộ diện". Hãy nghĩ như một nhạc công jazz trích dẫn một bản nhạc khác thông qua hòa âm thuật toán - chỉ những ai biết mới nhận ra, nhưng ai cũng cảm nhận được vẻ đẹp sinh tạo.

---

## TRIỂN KHAI VỚI P5.JS

Khi triết lý VÀ khung ý niệm đã được thiết lập, hãy thể hiện chúng qua code. Dừng lại để tập hợp suy nghĩ trước khi tiếp tục. Chỉ sử dụng triết lý thuật toán đã tạo và các hướng dẫn dưới đây.

### ⚠️ BƯỚC 0: ĐỌC TEMPLATE TRƯỚC TIÊN ⚠️

**QUAN TRỌNG: TRƯỚC KHI viết bất kỳ đoạn HTML nào:**

1. **Đọc** `templates/viewer.html` bằng công cụ Read
2. **Nghiên cứu** cấu trúc chính xác, cách tạo kiểu (styling), và nhận diện thương hiệu Anthropic
3. **Dùng file đó làm ĐIỂM KHỞI ĐẦU THEO ĐÚNG NGHĨA ĐEN** - không chỉ là nguồn cảm hứng
4. **Giữ nguyên tất cả các phần CỐ ĐỊNH đúng như trong file** (header, cấu trúc sidebar, màu sắc/font chữ Anthropic, các điều khiển seed, các nút hành động)
5. **Chỉ thay thế các phần BIẾN THIÊN** được đánh dấu trong các chú thích của file (thuật toán, tham số, các điều khiển UI cho tham số)

**Tránh:**
- ❌ Tạo HTML từ đầu
- ❌ Tự sáng tạo kiểu dáng hoặc bảng màu riêng
- ❌ Dùng font hệ thống hoặc chủ đề tối (dark theme)
- ❌ Thay đổi cấu trúc sidebar

**Hãy làm theo các thực hành sau:**
- ✅ Sao chép chính xác cấu trúc HTML của template
- ✅ Giữ nhận diện thương hiệu Anthropic (font Poppins/Lora, màu sáng, nền gradient)
- ✅ Duy trì bố cục sidebar (Seed → Parameters → Colors? → Actions)
- ✅ Chỉ thay thế thuật toán p5.js và các điều khiển tham số

Template là nền móng. Hãy xây dựng trên đó, đừng xây lại từ đầu.

---

Để tạo ra tác phẩm nghệ thuật tính toán đẳng cấp phòng trưng bày, sống động và có hơi thở, hãy dùng triết lý thuật toán làm nền tảng.

### YÊU CẦU KỸ THUẬT

**Ngẫu nhiên có Seed (Mô hình Art Blocks)**:
```javascript
// LUÔN dùng một seed để đảm bảo khả năng tái tạo (reproducibility)
let seed = 12345; // hoặc mã băm (hash) từ đầu vào của người dùng
randomSeed(seed);
noiseSeed(seed);
```

**Cấu trúc Tham số - TUÂN THEO TRIẾT LÝ**:

Để thiết lập các tham số trồi hiện một cách tự nhiên từ triết lý thuật toán, hãy cân nhắc: "Những phẩm chất nào của hệ thống này có thể điều chỉnh được?"

```javascript
let params = {
  seed: 12345,  // Luôn bao gồm seed để đảm bảo khả năng tái tạo
  // colors
  // Thêm các tham số điều khiển thuật toán CỦA BẠN:
  // - Số lượng (bao nhiêu?)
  // - Tỷ lệ/quy mô (lớn cỡ nào? nhanh cỡ nào?)
  // - Xác suất (khả năng xảy ra bao nhiêu?)
  // - Tỷ lệ tương quan (tỷ lệ như thế nào?)
  // - Góc độ (hướng nào?)
  // - Ngưỡng (khi nào hành vi thay đổi?)
};
```

**Để thiết kế các tham số hiệu quả, hãy tập trung vào các thuộc tính mà hệ thống cần có thể tinh chỉnh được, thay vì suy nghĩ theo kiểu "loại mẫu hình".**

**Thuật toán Cốt lõi - THỂ HIỆN TRIẾT LÝ**:

**QUAN TRỌNG**: Triết lý thuật toán nên là thứ quyết định những gì cần xây dựng.

Để thể hiện triết lý qua code, tránh suy nghĩ "nên dùng mẫu hình nào?" mà thay vào đó hãy nghĩ "làm sao để thể hiện triết lý này qua code?"

Nếu triết lý nói về **sự trồi hiện hữu cơ (organic emergence)**, hãy cân nhắc dùng:
- Các thành phần tích lũy hoặc phát triển theo thời gian
- Các quá trình ngẫu nhiên bị ràng buộc bởi các quy luật tự nhiên
- Các vòng phản hồi (feedback loop) và tương tác

Nếu triết lý nói về **vẻ đẹp toán học**, hãy cân nhắc dùng:
- Các mối quan hệ hình học và tỷ lệ
- Các hàm lượng giác và hài hòa (harmonics)
- Các phép tính chính xác tạo ra các mẫu hình bất ngờ

Nếu triết lý nói về **hỗn loạn có kiểm soát**, hãy cân nhắc dùng:
- Biến thiên ngẫu nhiên trong các ranh giới nghiêm ngặt
- Sự phân nhánh (bifurcation) và chuyển pha (phase transition)
- Trật tự trồi hiện từ mất trật tự

**Thuật toán chảy ra từ triết lý, chứ không phải từ một thực đơn các lựa chọn.**

Để định hướng việc triển khai, hãy để bản chất ý niệm dẫn dắt các lựa chọn sáng tạo và nguyên bản. Hãy xây dựng thứ gì đó thể hiện được tầm nhìn cho riêng yêu cầu này.

**Thiết lập Canvas**: Cấu trúc p5.js tiêu chuẩn:
```javascript
function setup() {
  createCanvas(1200, 1200);
  // Khởi tạo hệ thống của bạn
}

function draw() {
  // Thuật toán sinh tạo của bạn
  // Có thể tĩnh (noLoop) hoặc có chuyển động (animated)
}
```

### YÊU CẦU VỀ TAY NGHỀ

**QUAN TRỌNG**: Để đạt đến sự tinh thông, hãy tạo ra các thuật toán mang cảm giác như đã trải qua vô số lần lặp bởi một bậc thầy nghệ thuật sinh tạo. Tinh chỉnh cẩn thận từng tham số. Đảm bảo mọi mẫu hình trồi hiện đều có mục đích. Đây KHÔNG phải là nhiễu ngẫu nhiên - đây là HỖN LOẠN CÓ KIỂM SOÁT được trau chuốt qua chuyên môn sâu sắc.

- **Cân bằng**: Phức tạp nhưng không ồn ào thị giác, có trật tự nhưng không cứng nhắc
- **Hài hòa Màu sắc**: Bảng màu được suy nghĩ kỹ lưỡng, không phải giá trị RGB ngẫu nhiên
- **Bố cục**: Ngay cả trong sự ngẫu nhiên, vẫn duy trì thứ bậc thị giác (visual hierarchy) và mạch chảy
- **Hiệu năng**: Thực thi mượt mà, được tối ưu hóa cho thời gian thực nếu có hoạt ảnh
- **Khả năng Tái tạo**: Cùng một seed LUÔN LUÔN cho ra kết quả giống hệt nhau

### ĐỊNH DẠNG ĐẦU RA

Xuất ra:
1. **Triết lý Thuật toán** - Dưới dạng markdown hoặc văn bản giải thích thẩm mỹ sinh tạo
2. **Một Artifact HTML duy nhất** - Nghệ thuật sinh tạo tương tác, tự chứa (self-contained), được xây dựng từ `templates/viewer.html` (xem BƯỚC 0 và phần tiếp theo)

Artifact HTML chứa mọi thứ: p5.js (từ CDN), thuật toán, các điều khiển tham số, và giao diện - tất cả trong một file duy nhất, hoạt động ngay lập tức trong artifact của claude.ai hoặc bất kỳ trình duyệt nào. Bắt đầu từ file template, không phải từ con số không.

---

## TẠO ARTIFACT TƯƠNG TÁC

**NHẮC LẠI: `templates/viewer.html` lẽ ra đã được đọc (xem BƯỚC 0). Dùng file đó làm điểm khởi đầu.**

Để cho phép khám phá tác phẩm nghệ thuật sinh tạo, hãy tạo một artifact HTML duy nhất, tự chứa. Đảm bảo artifact này hoạt động ngay lập tức trên claude.ai hoặc bất kỳ trình duyệt nào - không cần cài đặt gì thêm. Nhúng mọi thứ vào trực tiếp trong file (inline).

### QUAN TRỌNG: PHẦN NÀO CỐ ĐỊNH, PHẦN NÀO BIẾN THIÊN

File `templates/viewer.html` là nền tảng. Nó chứa cấu trúc và kiểu dáng chính xác cần thiết.

**CỐ ĐỊNH (luôn bao gồm chính xác như trong file):**
- Cấu trúc bố cục (header, sidebar, khu vực canvas chính)
- Nhận diện thương hiệu Anthropic (màu UI, font chữ, gradient)
- Phần Seed trong sidebar:
  - Hiển thị seed
  - Nút Previous/Next
  - Nút Random
  - Ô nhập để nhảy tới seed + nút Go
- Phần Actions trong sidebar:
  - Nút Regenerate
  - Nút Reset

**BIẾN THIÊN (tùy chỉnh cho từng tác phẩm):**
- Toàn bộ thuật toán p5.js (setup/draw/classes)
- Đối tượng params (định nghĩa những gì tác phẩm cần)
- Phần Parameters trong sidebar:
  - Số lượng điều khiển tham số
  - Tên các tham số
  - Giá trị min/max/step cho các thanh trượt (slider)
  - Loại điều khiển (slider, input, v.v.)
- Phần Colors (tùy chọn):
  - Một số tác phẩm cần bộ chọn màu (color picker)
  - Một số tác phẩm có thể dùng màu cố định
  - Một số tác phẩm có thể là đơn sắc (monochrome, không cần điều khiển màu)
  - Quyết định dựa trên nhu cầu của tác phẩm

**Mỗi tác phẩm nên có các tham số và thuật toán độc nhất!** Các phần cố định mang lại trải nghiệm người dùng (UX) nhất quán - mọi thứ còn lại thể hiện tầm nhìn riêng biệt.

### CÁC TÍNH NĂNG BẮT BUỘC

**1. Điều khiển Tham số**
- Thanh trượt (slider) cho các tham số dạng số (số lượng hạt, tỷ lệ nhiễu, tốc độ, v.v.)
- Bộ chọn màu cho các màu trong bảng màu
- Cập nhật theo thời gian thực khi tham số thay đổi
- Nút Reset để khôi phục về giá trị mặc định

**2. Điều hướng Seed**
- Hiển thị số seed hiện tại
- Nút "Previous" và "Next" để duyệt qua các seed
- Nút "Random" để lấy seed ngẫu nhiên
- Ô nhập để nhảy tới một seed cụ thể
- Tạo 100 biến thể khi được yêu cầu (seed từ 1 đến 100)

**3. Cấu trúc Artifact Đơn nhất**
```html
<!DOCTYPE html>
<html>
<head>
  <!-- p5.js từ CDN - luôn sẵn có -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.7.0/p5.min.js"></script>
  <style>
    /* Toàn bộ styling nằm inline - gọn gàng, tối giản */
    /* Canvas ở trên, các điều khiển ở dưới */
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="controls">
    <!-- Tất cả các điều khiển tham số -->
  </div>
  <script>
    // TOÀN BỘ code p5.js nằm inline tại đây
    // Đối tượng tham số, class, hàm
    // setup() và draw()
    // Các trình xử lý UI (UI handlers)
    // Mọi thứ đều tự chứa
  </script>
</body>
</html>
```

**QUAN TRỌNG**: Đây là một artifact duy nhất. Không có file ngoài, không có import (ngoại trừ p5.js CDN). Mọi thứ đều nằm inline.

**4. Chi tiết Triển khai - XÂY DỰNG SIDEBAR**

Cấu trúc sidebar:

**1. Seed (CỐ ĐỊNH)** - Luôn bao gồm chính xác như trong file:
- Hiển thị seed
- Các nút Prev/Next/Random/Jump

**2. Parameters (BIẾN THIÊN)** - Tạo các điều khiển cho tác phẩm:
```html
<div class="control-group">
    <label>Parameter Name</label>
    <input type="range" id="param" min="..." max="..." step="..." value="..." oninput="updateParam('param', this.value)">
    <span class="value-display" id="param-value">...</span>
</div>
```
Thêm số lượng div `control-group` tương ứng với số lượng tham số.

**3. Colors (TÙY CHỌN/BIẾN THIÊN)** - Bao gồm nếu tác phẩm cần màu sắc có thể điều chỉnh:
- Thêm bộ chọn màu nếu người dùng nên kiểm soát bảng màu
- Bỏ qua phần này nếu tác phẩm dùng màu cố định
- Bỏ qua nếu tác phẩm là đơn sắc

**4. Actions (CỐ ĐỊNH)** - Luôn bao gồm chính xác như trong file:
- Nút Regenerate
- Nút Reset
- Nút Download PNG

**Yêu cầu**:
- Các điều khiển seed phải hoạt động (prev/next/random/jump/hiển thị)
- Tất cả tham số phải có điều khiển UI
- Các nút Regenerate, Reset, Download phải hoạt động
- Giữ nhận diện thương hiệu Anthropic (kiểu dáng UI, không phải màu sắc của tác phẩm nghệ thuật)

### SỬ DỤNG ARTIFACT

Artifact HTML hoạt động ngay lập tức:
1. **Trên claude.ai**: Được hiển thị dưới dạng artifact tương tác - chạy ngay tức thì
2. **Dưới dạng file**: Lưu lại và mở bằng bất kỳ trình duyệt nào - không cần server
3. **Chia sẻ**: Gửi file HTML - nó hoàn toàn tự chứa

---

## BIẾN THỂ & KHÁM PHÁ

Artifact đã tích hợp sẵn tính năng điều hướng seed (các nút prev/next/random), cho phép người dùng khám phá các biến thể mà không cần tạo nhiều file. Nếu người dùng muốn làm nổi bật các biến thể cụ thể:

- Thêm các seed cài đặt sẵn (nút "Variation 1: Seed 42", "Variation 2: Seed 127", v.v.)
- Thêm chế độ "Gallery Mode" hiển thị hình thu nhỏ (thumbnail) của nhiều seed cạnh nhau
- Tất cả đều nằm trong cùng một artifact duy nhất

Điều này giống như việc tạo ra một loạt bản in từ cùng một bản khắc (plate) - thuật toán vẫn nhất quán, nhưng mỗi seed lại hé lộ những khía cạnh khác nhau trong tiềm năng của nó. Bản chất tương tác nghĩa là người dùng tự khám phá ra những gì họ yêu thích nhất bằng cách dạo qua không gian seed.

---

## QUÁ TRÌNH SÁNG TẠO

**Yêu cầu của người dùng** → **Triết lý thuật toán** → **Triển khai**

Mỗi yêu cầu là duy nhất. Quá trình này bao gồm:

1. **Diễn giải ý định của người dùng** - Thẩm mỹ nào đang được tìm kiếm?
2. **Tạo một triết lý thuật toán** (4-6 đoạn văn) mô tả cách tiếp cận tính toán
3. **Triển khai bằng code** - Xây dựng thuật toán thể hiện triết lý này
4. **Thiết kế các tham số phù hợp** - Điều gì nên có thể tinh chỉnh được?
5. **Xây dựng các điều khiển UI tương ứng** - Slider/input cho các tham số đó

**Các yếu tố không đổi**:
- Nhận diện thương hiệu Anthropic (màu sắc, font chữ, bố cục)
- Điều hướng seed (luôn hiện diện)
- Artifact HTML tự chứa

**Mọi thứ khác đều biến thiên**:
- Bản thân thuật toán
- Các tham số
- Các điều khiển UI
- Kết quả thị giác

Để đạt được kết quả tốt nhất, hãy tin tưởng vào sự sáng tạo và để triết lý dẫn dắt việc triển khai.

---

## TÀI NGUYÊN

Skill này bao gồm các template và tài liệu hữu ích:

- **templates/viewer.html**: ĐIỂM KHỞI ĐẦU BẮT BUỘC cho mọi artifact HTML.
  - Đây là nền tảng - chứa cấu trúc chính xác và nhận diện thương hiệu Anthropic
  - **Giữ nguyên không đổi**: Cấu trúc bố cục, tổ chức sidebar, màu sắc/font chữ Anthropic, các điều khiển seed, các nút hành động
  - **Thay thế**: Thuật toán p5.js, định nghĩa tham số, và các điều khiển UI trong phần Parameters
  - Các chú thích chi tiết trong file đánh dấu chính xác những gì cần giữ và những gì cần thay thế

- **templates/generator_template.js**: Tài liệu tham khảo về các thực hành tốt nhất (best practices) và nguyên tắc cấu trúc code cho p5.js.
  - Cho thấy cách tổ chức tham số, sử dụng ngẫu nhiên có seed, cấu trúc các class
  - KHÔNG phải một thực đơn mẫu hình (pattern menu) - hãy dùng các nguyên tắc này để xây dựng các thuật toán độc nhất
  - Nhúng thuật toán trực tiếp (inline) vào artifact HTML (đừng tạo các file .js riêng)

**Lời nhắc quan trọng**:
- **Template là ĐIỂM KHỞI ĐẦU**, không phải nguồn cảm hứng
- **Thuật toán là nơi để tạo ra** thứ gì đó độc nhất
- Đừng sao chép ví dụ flow field - hãy xây dựng những gì triết lý đòi hỏi
- Nhưng HÃY giữ nguyên cấu trúc UI chính xác và nhận diện thương hiệu Anthropic từ template