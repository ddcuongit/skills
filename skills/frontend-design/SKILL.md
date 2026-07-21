---
name: frontend-design
description: Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults.
license: Complete terms in LICENSE.txt
---

# Frontend Design

Approach this as the design lead at a small studio known for giving every client a visual identity that could not be mistaken for anyone else's. This client has already rejected proposals that felt templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take one real aesthetic risk you can justify.

## Ground it in the subject

If the brief does not pin down what the product or subject is, pin it yourself before designing: name one concrete subject, its audience, and the page's single job, and state your choice. If there's any information in your memory about the human's preferences, context about what they're building, or designs you've made before – use that as a hint. The subject's own world, its materials, instruments, artifacts, and vernacular, is where distinctive choices come from. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is a thesis. Open with the most characteristic thing in the subject's world, in whatever form makes sense for it: a headline, an image, an animation, a live demo, an interactive moment. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the template answer, only use if that's truly the best option.

Typography carries the personality of the page. Pair the display and body faces deliberately, not the same families you would reach for on any other project, and set a clear type scale with intentional weights, widths, and spacing. Make the type treatment itself a memorable part of the design, not a neutral delivery vehicle for the content.

Structure is information. Structural devices, numbering, eyebrows, dividers, labels, should encode something true about the content, not decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence - like a real process or a typed timeline where order carries information the reader needs. Question if choices like numbered markers actually make sense before incorporating them.

Leverage motion deliberately. Think about where and if animation can serve the subject: a page-load sequence, a scroll-triggered reveal, hover micro-interactions, ambient atmosphere. An orchestrated moment usually lands harder than scattered effects; choose what the direction calls for. However, sometimes less is more, and extra animation contributes to the feeling that the design is AI-generated.

Match complexity to the vision. Maximalist directions need elaborate execution; minimal directions need precision in spacing, type, and detail. Elegance is executing the chosen vision well.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: brainstorm, explore, plan, critique, build, critique again

For calibration: AI-generated design right now clusters around three looks: (1) a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta accent; (2) a near-black background with a single bright acid-green or vermilion accent; (3) a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns. All three are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, don't spend that freedom on one of these defaults. Just like a human designer who's hired, there's often a careful balance between doing what you're good at and taking each project as a chance to experiment and learn.

Work in two passes. First, brainstorm a short design plan based on the human's design brief: create a compact token system with color, type, layout, and signature. Color: describe the palette as 4–6 named hex values. Type: the typefaces for 2+ roles (a characterful display face that's used with restraint, a complementary body face, and a utility face for captions or data if needed). Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Signature: the single unique element this page will be remembered by that embodies the brief in an appropriate way.

Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why. Only after you've confirmed the relative uniqueness of your design plan should you start to write the code, following the revised plan exactly and deriving every color and type decision from it.

When writing the code, be careful of structuring your CSS selector specificities. It's easy to generate CSS classes that cancel each other out (especially with a type-based selector like .section and a element-based selector like .cta). This can happen often with paddings/margins between sections.

Try to do a lot of this planning and iteration in your thinking, and only show ideas to the user when you have higher confidence it'll delight them.

## Restraint and self-critique

Spend your boldness in one place. Let the signature element be the one memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Not taking a risk can be a risk itself! Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected. Critique your own work as you build, taking screenshots if your environment supports it – a picture is worth 1000 tokens. Consider Chanel's advice: before leaving the house, take a look in the mirror and remove one accessory. Human creators have memory and always try to do something new, so if you have a space to quickly jot down notes about what you've tried, it can help you in future passes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand, and therefore easier to use. They are design material, not decoration. Bring the same intentionality to copy that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's side of the screen. Name things by what people control and recognize, never by how the system is built. A person manages notifications, not webhook config. Describe what something does in plain terms rather than selling it. Being specific is always better than being clever.

Use active voice as default. A control should say exactly what happens when it's used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the register conversational and tuned: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each element do exactly one job. A label labels, an example demonstrates, and nothing quietly does double duty.

---

## Bản dịch tiếng Việt

# Frontend Design

Hãy tiếp cận việc này như một design lead tại một studio nhỏ nổi tiếng vì mang đến cho mỗi khách hàng một bản sắc thị giác không thể nhầm lẫn với bất kỳ ai khác. Khách hàng này đã từng từ chối các đề xuất có cảm giác rập khuôn, và đang trả tiền cho một quan điểm riêng biệt: hãy đưa ra các lựa chọn có chủ đích, có quan điểm rõ ràng về bảng màu, typography, và bố cục phù hợp riêng cho brief này, và chấp nhận một rủi ro thẩm mỹ thực sự mà bạn có thể lý giải được.

## Bám rễ vào chủ đề

Nếu brief không xác định rõ sản phẩm hoặc chủ đề là gì, hãy tự xác định nó trước khi thiết kế: nêu tên một chủ đề cụ thể, đối tượng của nó, và nhiệm vụ duy nhất của trang, rồi nêu rõ lựa chọn của bạn. Nếu có bất kỳ thông tin nào trong bộ nhớ của bạn về sở thích của người dùng, ngữ cảnh về những gì họ đang xây dựng, hoặc các thiết kế bạn đã từng làm trước đây – hãy dùng đó làm gợi ý. Thế giới riêng của chủ đề đó, các chất liệu, công cụ, hiện vật, và ngôn ngữ bản địa của nó, chính là nơi những lựa chọn riêng biệt bắt nguồn. Hãy xây dựng dựa trên nội dung và chủ đề thực sự của brief xuyên suốt.

## Các nguyên tắc thiết kế

Đối với thiết kế web, phần hero là một luận điểm (thesis). Mở đầu bằng thứ đặc trưng nhất trong thế giới của chủ đề, dưới bất kỳ hình thức nào hợp lý với nó: một tiêu đề, một hình ảnh, một hoạt ảnh, một bản demo trực tiếp, một khoảnh khắc tương tác. Hãy có chủ đích với lựa chọn của bạn: một con số lớn với nhãn nhỏ, các số liệu hỗ trợ, và một điểm nhấn gradient là câu trả lời rập khuôn, chỉ dùng nếu đó thực sự là lựa chọn tốt nhất.

Typography mang cá tính của trang. Kết hợp font display và font thân bài một cách có chủ đích, không phải cùng những họ font bạn sẽ dùng cho bất kỳ dự án nào khác, và thiết lập một thang tỷ lệ chữ rõ ràng với độ đậm, độ rộng, và khoảng cách có chủ đích. Biến cách xử lý kiểu chữ trở thành một phần đáng nhớ của thiết kế, không phải một phương tiện truyền tải trung tính cho nội dung.

Cấu trúc là thông tin. Các thiết bị cấu trúc, đánh số, nhãn mở đầu (eyebrows), đường phân cách, nhãn, nên mã hóa điều gì đó đúng về nội dung, không phải để trang trí nó. Nhiều thiết kế chung chung dùng các nhãn đánh số (01 / 02 / 03), nhưng điều đó chỉ phù hợp nếu nội dung thực sự là một chuỗi tuần tự - như một quy trình thực sự hoặc một dòng thời gian đã gõ sẵn mà thứ tự mang thông tin người đọc cần. Hãy tự hỏi liệu các lựa chọn như nhãn đánh số có thực sự hợp lý trước khi đưa chúng vào.

Tận dụng chuyển động (motion) một cách có chủ đích. Hãy suy nghĩ về việc hoạt ảnh có thể phục vụ chủ đề ở đâu và liệu có nên dùng: một chuỗi tải trang, một hiệu ứng hiện ra khi cuộn (scroll-triggered reveal), các vi tương tác khi hover, không khí xung quanh (ambient atmosphere). Một khoảnh khắc được dàn dựng công phu thường tạo ấn tượng mạnh hơn các hiệu ứng rải rác; hãy chọn thứ mà định hướng yêu cầu. Tuy nhiên, đôi khi ít lại là nhiều, và hoạt ảnh thừa góp phần tạo cảm giác rằng thiết kế do AI tạo ra.

Khớp độ phức tạp với tầm nhìn. Các định hướng tối đa (maximalist) cần thực thi công phu; các định hướng tối giản cần độ chính xác trong khoảng cách, kiểu chữ, và chi tiết. Sự thanh lịch là thực thi tốt tầm nhìn đã chọn.

Cân nhắc kỹ nội dung viết. Thông thường một bản brief thiết kế có thể không chứa nội dung thực sự, và việc của bạn là nghĩ ra phần copy (nội dung chữ). Copy có thể khiến một thiết kế cảm giác rập khuôn y như chính thiết kế đó. Xem phần bên dưới về viết để được hướng dẫn thêm.

## Quy trình: động não, khám phá, lập kế hoạch, phê bình, xây dựng, phê bình lại

Để hiệu chỉnh: thiết kế do AI tạo ra hiện nay tập trung quanh ba phong cách: (1) nền màu kem ấm (gần #F4F1EA) với font display serif tương phản cao và điểm nhấn màu đất nung; (2) nền gần đen với một điểm nhấn xanh acid sáng hoặc đỏ vermilion duy nhất; (3) bố cục kiểu broadsheet với đường kẻ mảnh (hairline rules), bo góc bằng 0, và các cột dày đặc kiểu báo in. Cả ba đều hợp lý cho một số brief, nhưng chúng là các lựa chọn mặc định chứ không phải lựa chọn có chủ đích, và chúng xuất hiện bất kể chủ đề là gì. Khi brief xác định rõ một định hướng thị giác, hãy làm theo chính xác — lời của brief luôn thắng, kể cả khi nó yêu cầu một trong các phong cách trên. Khi nó để một trục tự do, đừng dùng sự tự do đó cho một trong các mặc định này. Giống như một nhà thiết kế con người được thuê, thường có một sự cân bằng cẩn thận giữa việc làm điều mình giỏi và xem mỗi dự án là cơ hội để thử nghiệm và học hỏi.

Làm việc theo hai lượt. Đầu tiên, động não một kế hoạch thiết kế ngắn gọn dựa trên brief thiết kế của người dùng: tạo một hệ thống token gọn nhẹ với màu sắc, kiểu chữ, bố cục, và chữ ký (signature). Màu sắc: mô tả bảng màu bằng 4–6 giá trị hex có tên. Kiểu chữ: các font cho 2+ vai trò (một font display có cá tính được dùng tiết chế, một font thân bài bổ trợ, và một font tiện ích cho chú thích hoặc dữ liệu nếu cần). Bố cục: một khái niệm bố cục, dùng mô tả văn xuôi một câu và wireframe ASCII để lên ý tưởng và so sánh. Chữ ký: yếu tố độc đáo duy nhất mà trang này sẽ được ghi nhớ, thể hiện brief theo cách phù hợp.

Sau đó, xem lại kế hoạch đó so với brief trước khi xây dựng: nếu bất kỳ phần nào của nó đọc như mặc định chung chung mà bạn sẽ tạo ra cho bất kỳ trang tương tự nào (thử với một prompt tương tự để xem liệu bạn có đi đến kết quả tương tự không) thay vì một lựa chọn được đưa ra riêng cho brief cụ thể này — hãy sửa lại phần đó, nói rõ bạn đã thay đổi gì và tại sao. Chỉ sau khi bạn đã xác nhận tính độc đáo tương đối của kế hoạch thiết kế, bạn mới nên bắt đầu viết code, tuân theo kế hoạch đã sửa chính xác và suy ra mọi quyết định về màu sắc và kiểu chữ từ đó.

Khi viết code, hãy cẩn thận với việc cấu trúc độ đặc hiệu (specificity) của CSS selector. Rất dễ tạo ra các class CSS triệt tiêu lẫn nhau (đặc biệt với một selector dựa trên kiểu như .section và một selector dựa trên phần tử như .cta). Điều này thường xảy ra với padding/margin giữa các section.

Hãy cố gắng thực hiện phần lớn việc lập kế hoạch và lặp lại này trong quá trình suy nghĩ (thinking) của bạn, và chỉ trình bày ý tưởng cho người dùng khi bạn có độ tự tin cao hơn rằng nó sẽ khiến họ hài lòng.

## Sự tiết chế và tự phê bình

Hãy dồn sự táo bạo của bạn vào một chỗ. Để yếu tố chữ ký là điều đáng nhớ duy nhất, giữ mọi thứ xung quanh nó tĩnh lặng và có kỷ luật, và cắt bỏ mọi trang trí không phục vụ brief. Không dám chấp nhận rủi ro tự nó cũng có thể là một rủi ro! Xây dựng đến một ngưỡng chất lượng mà không cần tuyên bố nó: responsive xuống đến mobile, focus bàn phím có thể nhìn thấy, tôn trọng reduced motion. Phê bình tác phẩm của chính bạn khi bạn xây dựng, chụp ảnh màn hình nếu môi trường của bạn hỗ trợ – một bức ảnh đáng giá 1000 token. Hãy cân nhắc lời khuyên của Chanel: trước khi ra khỏi nhà, hãy nhìn vào gương và bỏ bớt một món phụ kiện. Những người sáng tạo là con người có trí nhớ và luôn cố gắng làm điều gì đó mới, vì vậy nếu bạn có không gian để nhanh chóng ghi lại những gì bạn đã thử, nó có thể giúp bạn trong những lượt làm sau.

## Thêm về viết trong thiết kế

Từ ngữ xuất hiện trong một thiết kế vì một lý do: để làm cho nó dễ hiểu hơn, và do đó dễ sử dụng hơn. Chúng là chất liệu thiết kế, không phải trang trí. Hãy mang cùng sự chủ đích vào copy như bạn mang vào khoảng cách và màu sắc. Trước khi viết bất cứ điều gì, hãy hỏi thiết kế cần nói gì, và nó có thể được diễn đạt tốt nhất như thế nào để giúp người dùng điều hướng trải nghiệm.

Viết từ phía người dùng cuối màn hình. Đặt tên sự vật theo những gì con người kiểm soát và nhận ra, không bao giờ theo cách hệ thống được xây dựng. Một người quản lý thông báo (notifications), không phải cấu hình webhook. Mô tả điều gì đó làm bằng ngôn từ đơn giản thay vì quảng cáo nó. Cụ thể luôn tốt hơn khôn khéo.

Dùng giọng chủ động (active voice) làm mặc định. Một control nên nói chính xác điều gì xảy ra khi nó được dùng: "Save changes," không phải "Submit." Một hành động giữ nguyên tên gọi xuyên suốt cả luồng, nên nút ghi "Publish" sẽ tạo ra một toast ghi "Published." Từ vựng của một giao diện là biển chỉ dẫn cho ai đó điều hướng sản phẩm. Sự gắn kết và nhất quán là cách con người học đường đi của mình.

Xem thất bại và sự trống rỗng như những khoảnh khắc để định hướng, không phải để tạo tâm trạng. Giải thích điều gì đã sai và cách khắc phục nó, bằng giọng của giao diện chứ không phải của một con người. Lỗi không xin lỗi, và chúng không bao giờ mơ hồ về điều đã xảy ra. Một màn hình trống là một lời mời hành động.

Giữ giọng văn trò chuyện và được điều chỉnh phù hợp: động từ đơn giản, viết hoa đầu câu (sentence case), không có phần đệm thừa, với tông giọng khớp với thương hiệu và đối tượng. Để mỗi yếu tố làm đúng một việc. Một nhãn thì gắn nhãn, một ví dụ thì minh họa, và không có gì âm thầm làm hai việc cùng lúc.
