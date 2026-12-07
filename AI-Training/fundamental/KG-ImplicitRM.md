# **Bản dịch tiếng Việt: *Knowledge Graphs are Implicit Reward Models: Path-Derived Signals Enable Compositional Reasoning***

**Tạm dịch tiêu đề:** *Đồ thị tri thức là các mô hình phần thưởng tiềm ẩn: Tín hiệu suy ra từ đường đi giúp tăng cường khả năng suy luận tổ hợp.*

Bản dịch dưới đây bao gồm **11 trang đầu tiên của PDF**, từ tiêu đề, tóm tắt, phần giới thiệu, phương pháp, thực nghiệm, kết quả cho đến phần Thảo luận, Kết luận và Lời cảm ơn. Tôi giữ nguyên các thuật ngữ kỹ thuật quan trọng như SFT, RL, GRPO, Knowledge Graph (KG), hop và path alignment; các công thức, số liệu và tên phương pháp được giữ theo bản gốc.

## **Trang 1 — Tiêu đề và Tóm tắt**

### **Đồ thị tri thức là các mô hình phần thưởng tiềm ẩn: Tín hiệu suy ra từ đường đi giúp tăng cường khả năng suy luận tổ hợp**

**Tác giả:** Yuval Kansal và Niraj K. Jha\
**Đơn vị:** Đại học Princeton

### **Tóm tắt (Abstract)**

Các mô hình ngôn ngữ lớn (LLM) đã đạt được hiệu năng gần mức chuyên gia trong những lĩnh vực suy luận có cấu trúc như toán học và lập trình. Tuy nhiên, khả năng thực hiện suy luận tổ hợp nhiều bước (*compositional multi-hop reasoning*) trong các lĩnh vực khoa học chuyên biệt của chúng vẫn còn hạn chế.

Chúng tôi đề xuất một mô hình học từ dưới lên (*bottom-up learning paradigm*), trong đó mô hình được neo vào các sự kiện nền tảng mang tính tiên đề của một lĩnh vực, sau đó kết hợp những sự kiện này để giải quyết các nhiệm vụ phức tạp chưa từng gặp.

Để thực hiện điều đó, chúng tôi giới thiệu một quy trình hậu huấn luyện (*post-training pipeline*) dựa trên sự kết hợp giữa tinh chỉnh có giám sát (*Supervised Fine-Tuning – SFT*) và học tăng cường (*Reinforcement Learning – RL*), trong đó đồ thị tri thức (*Knowledge Graph – KG*) đóng vai trò là **mô hình phần thưởng tiềm ẩn** (*implicit reward model*).

Bằng cách xây dựng các tín hiệu phần thưởng mới từ những đường đi trong đồ thị tri thức, chúng tôi cung cấp một hình thức giám sát có thể kiểm chứng, có khả năng mở rộng và được neo vào tri thức thực tế. Cách tiếp cận này khuyến khích mô hình kết hợp các tiên đề trung gian, thay vì chỉ tối ưu hóa câu trả lời cuối cùng trong quá trình RL.

Chúng tôi kiểm chứng phương pháp này trong lĩnh vực y khoa. Một mô hình 14B được huấn luyện trên các đường suy luận ngắn (từ 1 đến 3 *hop*) và được đánh giá về khả năng khái quát hóa zero-shot trên các truy vấn nhiều bước phức tạp hơn (4 đến 5 *hop*).

Các thí nghiệm cho thấy phần thưởng suy ra từ đường đi đóng vai trò như một **“cầu nối tổ hợp” (*compositional bridge*)**, giúp mô hình của chúng tôi vượt trội đáng kể so với các mô hình lớn hơn nhiều và các hệ thống tiên tiến như GPT-5.2 và Gemini 3 Pro trên những nhiệm vụ suy luận khó nhất.

Ngoài ra, chúng tôi chứng minh tính vững chắc của phương pháp trước các biến đổi đối kháng thông qua bài kiểm tra gây nhiễu bằng cách xáo trộn thứ tự các lựa chọn đáp án.

Nghiên cứu này cho thấy việc neo quá trình suy luận vào tri thức có cấu trúc là một hướng đi có khả năng mở rộng và hiệu quả để tiến tới xây dựng các hệ thống suy luận thông minh.

Mã nguồn của nghiên cứu được công khai tại:\
[https://github.com/jha-lab/kg-implicit-reward-compositional-rl/](https://github.com/jha-lab/kg-implicit-reward-compositional-rl/?utm_source=chatgpt.com)

**Trang dự án:** [https://kg-implicit-reward-model.github.io/](https://kg-implicit-reward-model.github.io/?utm_source=chatgpt.com)

### **1. Giới thiệu (Introduction)**

Những tiến bộ gần đây trong các mô hình ngôn ngữ cho thấy năng lực suy luận có thể được cải thiện đáng kể thông qua sự kết hợp của:

- Tiền huấn luyện trên dữ liệu chất lượng cao.
- Tinh chỉnh có giám sát (SFT).
- Hậu huấn luyện bằng học tăng cường (RL) với các thiết lập được điều chỉnh cẩn thận.
- Sử dụng chiến lược tài nguyên tính toán bổ sung tại thời điểm suy luận (*test-time compute*).

Nhờ đó, các hệ thống hiện nay đạt hiệu năng gần mức chuyên gia trong những lĩnh vực có cấu trúc rõ ràng như toán học và lập trình. Đây là những lĩnh vực mà dữ liệu chất lượng cao đã được tuyển chọn, các bước suy luận tương đối rõ ràng, đáp án chuẩn không mơ hồ và việc kiểm chứng các bước trung gian có thể thực hiện được.

Tuy nhiên, trí tuệ thực sự ở cấp độ con người trong các lĩnh vực chuyên biệt đòi hỏi nhiều hơn khả năng nhận diện mẫu tổng quát hoặc tạo ra những đoạn văn dài. Nó đòi hỏi **khả năng suy luận tổ hợp**: năng lực kết hợp một cách đáng tin cậy các sự kiện mang tính tiên đề để giải quyết những vấn đề phức tạp đòi hỏi nhiều bước suy luận.

Mặc dù các LLM hiện nay hoạt động tốt khi những bước suy luận đã rõ ràng và có sẵn dữ liệu chuyên gia được tuyển chọn cẩn thận, khả năng suy luận tổ hợp trong các lĩnh vực khoa học có mức độ rủi ro cao — nơi các chuỗi suy luận có nhiều khía cạnh — vẫn là một thách thức chưa được giải quyết.

Để thu hẹp khoảng cách này, chúng tôi ủng hộ một mô hình học từ dưới lên: **neo mô hình vào các sự kiện tiên đề, sau đó kết hợp những nền tảng đó để hình thành tri thức chuyên sâu của lĩnh vực**.

Đồ thị tri thức (KG) cung cấp một cấu trúc tự nhiên và đầy triển vọng cho việc neo tri thức này. KG mã hóa các thực thể và mối quan hệ giữa chúng theo một định dạng có cấu trúc, có thể diễn giải được, qua đó biểu diễn các thành phần nền tảng của tri thức chuyên ngành ở quy mô lớn.

Các nghiên cứu gần đây đã chỉ ra cách tuyển chọn dữ liệu chất lượng cao từ những đồ thị như vậy và sử dụng chúng để tinh chỉnh mô hình, từ đó thu được các chuỗi suy luận tốt hơn.

## **Trang 2 — Vấn đề suy luận tổ hợp và vai trò của Knowledge Graph**

### **Ví dụ về một câu hỏi cần suy luận 3 bước (3-hop)**

**Danh mục:** Tân sinh (Neoplasms)\
**Độ khó:** 2

Một bệnh nhân nam 58 tuổi có tiền sử 6 tháng xuất hiện từng đợt đỏ bừng mặt, tiêu chảy và gần đây bắt đầu có triệu chứng thở khò khè. Nồng độ 5-HIAA trong huyết thanh tăng cao rõ rệt.

Trong tháng vừa qua, bệnh nhân cũng xuất hiện phù nề đáng kể và cổ trướng. Các xét nghiệm cho thấy nồng độ albumin, IgG, IgA và IgM trong huyết thanh thấp. Nồng độ các thành phần bổ thể C3 và C4 ở mức bình thường.

Chụp CT phát hiện một khối u ở hồi tràng cùng với các di căn ở gan.

**Cơ chế nào dưới đây có khả năng cao nhất góp phần gây ra tình trạng giảm gammaglobulin máu (*hypogammaglobulinemia*) ở bệnh nhân này?**

Các lựa chọn:

A. Ức chế trực tiếp tủy xương do các khối u di căn.

B. Mất immunoglobulin do bệnh lý ruột mất protein (*protein-losing enteropathy*), thứ phát sau tiêu chảy mạn tính và tình trạng tăng hoạt hóa bổ thể.

C. Giảm sản xuất immunoglobulin do khối u làm cạn kiệt tryptophan, từ đó làm suy giảm chức năng tế bào B.

D. Hình thành phức hợp miễn dịch với các chất có hoạt tính vận mạch do khối u giải phóng, dẫn đến sự đào thải immunoglobulin.

**Đáp án đúng: B.**

<img width="1269" height="253" alt="image" src="https://github.com/user-attachments/assets/8a130202-c2df-433e-9e54-6b8775302568" />


**Hình 1. Suy luận tổ hợp:** Một truy vấn 3-hop mẫu, yêu cầu lần theo có hệ thống các bộ ba tiên đề để đưa ra một suy luận lâm sàng nhiều bước có cơ sở.

Các dữ liệu tĩnh chất lượng cao chỉ là bước đầu tiên để làm chủ quá trình kết hợp tri thức. Bên cạnh dữ liệu chất lượng cao, thiết kế phần thưởng vững chắc là một yếu tố then chốt để định hình các mô hình có khả năng kết hợp những sự kiện tiên đề của một lĩnh vực nhằm đi đến kết luận logic.

Các phương pháp hậu huấn luyện hiện nay, chẳng hạn học tăng cường từ phản hồi của con người (*Reinforcement Learning from Human Feedback – RLHF*) và tối ưu hóa trực tiếp theo sở thích (*Direct Preference Optimization – DPO*), tập trung tối ưu hóa mô hình để khớp với sở thích của con người thông qua đầu ra cuối cùng, chứ không phải quá trình tạo ra đầu ra đó.

Các tín hiệu phần thưởng thay thế, chẳng hạn độ dài câu trả lời hoặc mức độ tương đồng với đáp án do chuyên gia viết, tuy hữu ích nhưng không thể phản ánh đầy đủ những phức tạp trong quá trình kết hợp tri thức cần thiết để trả lời một truy vấn nhiều bước phức tạp.

Trong thực tế, các mô hình phần thưởng thường nhầm lẫn những dấu hiệu bề ngoài như sự trôi chảy của ngôn ngữ hoặc thái độ chiều theo người dùng với chất lượng thực sự. Điều này có thể dẫn đến việc tối ưu hóa quá mức theo phần thưởng (*reward over-optimization*) và tạo ra các câu trả lời thiếu ổn định.

Trong những lĩnh vực có yêu cầu an toàn cao, kết quả là sự không tương thích giữa phong cách diễn đạt được con người ưa thích và tính hợp lệ dựa trên sự thật.

Mặc dù giám sát quá trình (*process supervision*), tức là thưởng cho các bước trung gian, đã cho thấy triển vọng trong toán học và logic, việc tuyển chọn và mở rộng quy mô dữ liệu được chuyên gia gán nhãn cho các lĩnh vực khác lại vô cùng khó khăn và không đơn giản.

Điều này đặt ra một câu hỏi quan trọng:

**Làm thế nào để xây dựng các hệ thống và tín hiệu phần thưởng có khả năng mở rộng, thúc đẩy suy luận tổ hợp có cơ sở trong các nhiệm vụ nhiều bước mà không phụ thuộc vào việc gán nhãn tốn kém với sự tham gia của chuyên gia?**

KG cung cấp một giải pháp tiềm ẩn cho vấn đề mở rộng quy mô này.

Trong một KG, các khái niệm đặc thù của lĩnh vực và mối quan hệ giữa chúng được biểu diễn dưới dạng các bộ ba tiên đề:

\\[ (head,\ relation,\ tail) \\]

Ý tưởng cốt lõi của chúng tôi là: bằng cách so sánh quá trình suy luận và các khẳng định của mô hình trong quá trình hậu huấn luyện với những bộ ba có liên quan và chuỗi sự kiện tiên đề cần thiết để giải quyết bài toán, chúng ta có thể biến mức độ khớp hoặc không khớp thành một tín hiệu phần thưởng chất lượng cao.

Thay vì chỉ thưởng cho một câu trả lời “có vẻ tốt”, phương pháp này cho phép thưởng cho mô hình dựa trên mức độ mà câu trả lời của nó được hỗ trợ bởi tri thức chuyên ngành có thể kiểm chứng. Đồng thời, mô hình được thưởng một cách gián tiếp khi kết hợp chính xác các sự kiện để tạo ra lời giải.

Phương pháp này có thể mở rộng dễ dàng mà không cần giám sát từ chuyên gia bên ngoài. Nó cũng giúp chúng ta chuyển từ cách tiếp cận chưng cất tri thức từ trên xuống (*top-down distillation*) sang việc neo quá trình suy luận của mô hình vào những thành phần nền tảng của lĩnh vực.

Trong bài báo này, chúng tôi hiện thực hóa ý tưởng trên thông qua quy trình hậu huấn luyện:

\\[ \text{Base Model} \rightarrow \text{SFT (LoRA)} \rightarrow \text{RL (GRPO)} \\]

Quy trình sử dụng một KG có cơ sở để tạo ra tín hiệu phần thưởng mới, nhằm thúc đẩy khả năng suy luận tổ hợp.

## **Trang 3 — Đóng góp và các nghiên cứu liên quan**

### **Tiếp nối phần Giới thiệu**

Mặc dù phương pháp được đề xuất có thể áp dụng tổng quát, chúng tôi nghiên cứu nó trong lĩnh vực y khoa — một lĩnh vực đóng vai trò như một bài kiểm tra khắt khe đối với khả năng suy luận tổ hợp.

Tri thức y khoa vốn đòi hỏi suy luận nhiều bước. Một chẩn đoán lâm sàng có thể yêu cầu lần theo thông tin từ nhân khẩu học và tiền sử bệnh của bệnh nhân đến các triệu chứng, từ triệu chứng đến bệnh lý, và cuối cùng từ bệnh lý đến thuốc điều trị. Hình 1 minh họa một truy vấn nhiều bước như vậy.

Bằng cách huấn luyện mô hình Qwen3 14B trên những đường suy luận đơn giản gồm 1, 2 và 3 *hop* được suy ra từ KG, chúng tôi kiểm tra liệu mô hình có thể học được “logic của sự kết hợp” (*logic of composition*) để giải quyết các truy vấn y khoa phức tạp chưa từng gặp hay không.

Các truy vấn đánh giá có độ dài từ 2 đến 5 *hop*, thuộc bộ kiểm thử ICD-Bench.

Kết quả cho thấy phương pháp SFT+RL có neo tri thức này mang lại những cải thiện lớn về độ chính xác trên các câu hỏi khó nhất, đồng thời vẫn duy trì được tính vững chắc trong các bài kiểm tra gây nhiễu, chẳng hạn xáo trộn thứ tự lựa chọn và phân tích theo danh mục ICD-10.

Chúng tôi nhận thấy rằng:

- SFT cung cấp nền tảng tri thức cần thiết.
- RL đóng vai trò là “cầu nối tổ hợp”, giúp mô hình kết nối những kiến thức đã học.

Chúng tôi cũng chứng minh rằng những hiểu biết thu được từ mô hình 8B có thể chuyển giao hiệu quả sang mô hình 14B, giúp mô hình này vượt trội hơn các mô hình suy luận lớn hơn.

### **Các đóng góp cốt lõi**

**1. Quy trình học tăng cường có cơ sở, có thể mở rộng và sử dụng phần thưởng kiểm chứng được (RLVR)**

Chúng tôi giới thiệu một khung hậu huấn luyện SFT+RL có khả năng mở rộng, được thiết kế để hỗ trợ suy luận tổ hợp trong mô hình bằng cách sử dụng KG làm nguồn sự thật chuẩn có thể kiểm chứng.

**2. Phần thưởng lấy cảm hứng từ đường đi trong KG (KG-Path Inspired Reward)**

Chúng tôi tiến hành nghiên cứu có hệ thống để thiết kế một tín hiệu phần thưởng mới được suy ra từ KG. Tín hiệu này khuyến khích suy luận tổ hợp, tính chính xác và cho phép giám sát quá trình ở quy mô lớn.

**3. Khả năng khái quát hóa tổ hợp (Compositional Generalization)**

Chúng tôi chứng minh rằng việc huấn luyện trên các đường đi từ 1 đến 3 *hop* giúp mô hình khái quát hóa sang những câu hỏi khó hơn với 4 và 5 *hop*, vượt trội đáng kể so với các mô hình nền và các mô hình lớn hơn.

**4. Tính vững chắc và kiểm chứng trong thực tế (Robustness & Real-World Validation)**

Chúng tôi phân tầng hiệu năng của mô hình theo các mức độ khó khác nhau, theo những danh mục y khoa thực tế (ICD-10), đồng thời đánh giá khả năng chống chịu trước việc xáo trộn lựa chọn đáp án mang tính đối kháng.

### **2. Các nghiên cứu liên quan (Related Work)**

#### **2.1. Vai trò của SFT và RL trong suy luận**

Những nghiên cứu gần đây đã tranh luận sâu về những đóng góp khác biệt của SFT và RL đối với hiệu năng mô hình.

Một nghiên cứu của Chu và cộng sự (2025) đưa ra nhận định:

> “SFT ghi nhớ, RL khái quát hóa” (*SFT memorizes, RL generalizes*).

Theo quan điểm này, SFT giúp ổn định đầu ra nhưng gặp khó khăn trong các tình huống nằm ngoài phân phối dữ liệu huấn luyện (*out-of-distribution – OOD*), trong khi RL có thể xử lý những tình huống đó.

Rajani và cộng sự (2025) mô tả GRPO như một “con dao mổ” (*scalpel*) giúp khuếch đại những năng lực sẵn có, trong khi SFT giống như một “chiếc búa” (*hammer*) có thể ghi đè lên tri thức trước đó.

Những phát hiện của chúng tôi phù hợp với các động lực này. Chúng tôi sử dụng SFT để đưa tri thức nguyên tử của lĩnh vực vào mô hình, sau đó sử dụng RL để khuếch đại logic tổ hợp cần thiết nhằm kết nối các kiến thức đó.

Trái với kết quả của Yue và cộng sự (2025), kết quả của chúng tôi trên các truy vấn 4 và 5 *hop* chưa từng gặp cho thấy khi phần thưởng được neo vào những thành phần tiên đề có liên quan, RL có thể khơi gợi những năng lực tổ hợp mới vượt ra ngoài đường cơ sở.

Điều này tương đồng với phát hiện của Yuan và cộng sự (2025), rằng RL có thể dạy mô hình kết hợp những kỹ năng cũ để tạo ra kỹ năng mới. Chúng tôi kiểm chứng điều này trong một lĩnh vực thực tế có mức độ rủi ro cao, thay vì chỉ trong môi trường tổng hợp.

#### **2.2. Học tăng cường trên đồ thị tri thức (RL on KGs)**

Các ứng dụng truyền thống của RL trên KG, chẳng hạn như những nghiên cứu của Das và cộng sự (2017) và Xiong và cộng sự (2017), chủ yếu tập trung vào việc duyệt cấu trúc đồ thị để hoàn thiện các bộ ba còn thiếu (*link prediction*) hoặc tìm các thực thể bị thiếu.

Lin và cộng sự (2018) tiếp tục cải tiến hướng tiếp cận này bằng kỹ thuật điều chỉnh phần thưởng (*reward shaping*) nhằm cải thiện suy luận nhiều bước. Tuy nhiên, các phương pháp này vẫn chủ yếu giới hạn trong nhiệm vụ hoàn thiện đồ thị, thay vì trả lời các câu hỏi mở trong bối cảnh thực tế.

Trong những nghiên cứu gần đây hơn:

- Wang và cộng sự (2024) đề xuất phương pháp “Learning to Plan”, trong đó KG hướng dẫn quá trình truy xuất thông tin cho các hệ thống sinh tăng cường truy xuất (*Retrieval-Augmented Generation – RAG*).
- Yan và cộng sự (2025) giới thiệu RL từ phản hồi của KG, sử dụng tín hiệu từ KG để thay thế phản hồi của con người.

Mặc dù đầy triển vọng, những phương pháp này thường giới hạn vai trò của KG ở việc lập kế hoạch truy xuất hoặc cung cấp các công cụ tìm kiếm đơn giản phục vụ căn chỉnh mô hình.

Công trình của chúng tôi khác biệt về bản chất khi đặt KG vào vị trí trung tâm, đóng vai trò là **bộ kiểm chứng quá trình có mật độ tín hiệu cao** (*dense process verifier*) cho suy luận nhiều bước trong thế giới thực.

Khatwani và cộng sự (2025) sử dụng LLM làm mô hình phần thưởng cho suy luận trên KG, nhưng nhận thấy phương pháp này thiếu ổn định và khả năng chuyển giao sang các nhiệm vụ chẩn đoán phía sau còn kém.

Chúng tôi cho rằng nguyên nhân là thiếu một chương trình huấn luyện tổ hợp có tính tuần tự (*compositional training curriculum*).

Bằng cách kết hợp phương pháp tuyển chọn dữ liệu từ dưới lên của Dedhia và cộng sự (2025) với việc xem KG như một mô hình phần thưởng để suy ra các tín hiệu căn chỉnh theo đường đi (*path-aligned signals*), chúng tôi khắc phục được hạn chế này.

Ngoài ra, khác với Gunjal và cộng sự (2025), vốn sử dụng các bộ tiêu chí không có cấu trúc do LLM tạo ra làm phần thưởng, hoặc phương pháp Logic-RL dựa trên luật của Xie và cộng sự (2025), chúng tôi suy ra tín hiệu phần thưởng trực tiếp từ các đường đi tiên đề có cơ sở trong KG.

## **Trang 4 — Kiến thức nền và phương pháp**

### **3. Kiến thức nền (Preliminaries)**

#### **3.1. Ký hiệu và RL cho mô hình ngôn ngữ**

Chúng tôi xem một LLM là một chính sách ngẫu nhiên \\(\pi\_\theta\\), ánh xạ một truy vấn \\(q\\) — trong bài toán này là câu hỏi trắc nghiệm nhiều lựa chọn (*multiple-choice question – MCQ*) — thành một phân phối xác suất trên các câu trả lời có thể có \\(y\\).

Mỗi câu trả lời \\(y\\) bao gồm:

- Một chuỗi suy luận \\(r\\) (*reasoning trace*, hay *chain-of-thought*).
- Một đáp án cuối cùng \\(\hat{a}\\), thuộc các lựa chọn A–D.

Mỗi nhiệm vụ huấn luyện \\(q\\) được gắn với một đáp án chuẩn \\(a^\*\\) và một đường đi chuẩn trong KG:

\\[ P = (h_i,r_i,t_i)\_{i=1}^{L} \\]

(Tham khảo Mục 4.1.)

Một hàm phần thưởng tổng hợp dạng vô hướng \\(R(y)\\), được suy ra từ KG, được sử dụng để chấm điểm câu trả lời do mô hình tạo ra.

Mục tiêu của RL là tối đa hóa phần thưởng kỳ vọng theo phân phối của các câu hỏi:

\\[ J(\theta)= \mathbb{E}\_{q\sim D} \mathbb{E}\_{y\sim\pi\_\theta(\cdot|q)} [R(y)] \\]

Mặc dù câu trả lời \\(y\\) được tạo ra từng token một, chúng tôi xem toàn bộ phần hoàn thành câu trả lời là một quỹ đạo duy nhất (*trajectory*) khi gán phần thưởng, phù hợp với thực tiễn phổ biến trong hậu huấn luyện LLM.

Các cập nhật chính sách được thực hiện bằng GRPO — một thuật toán tối ưu hóa tương tự Proximal Policy Optimization (PPO), nhưng loại bỏ mạng phê bình (*critic*) và ước lượng lợi thế (*advantage*) ở cấp nhóm thông qua chuẩn hóa.

Chi tiết về cấu hình siêu tham số cho các giai đoạn SFT và RL được trình bày trong Phụ lục E.

#### **3.2. SFT tiếp nối bằng RL**

Quy trình huấn luyện của chúng tôi tuân theo khung phổ biến:

\\[ \text{Base Model} \rightarrow \text{SFT} \rightarrow \text{RL} \\]

Trước tiên, giai đoạn SFT khởi tạo chính sách — tức LLM nền — để tạo ra các chuỗi suy luận chất lượng cao được neo vào KG.

Giai đoạn RL tiếp theo tinh chỉnh chính sách bằng cách tối ưu hóa trực tiếp tín hiệu phần thưởng, nhằm hình thành khả năng suy luận tổ hợp.

Về mặt hình thức, SFT tối thiểu hóa hàm mất mát log-likelihood âm trên tập dữ liệu có giám sát. Tập dữ liệu này gồm các nhiệm vụ hỏi–đáp (QA), được ghép cặp với các chuỗi suy luận tham chiếu và đáp án tương ứng.

Trong các thí nghiệm, giai đoạn SFT cung cấp độ bao phủ KG rộng, trong khi giai đoạn RL được cố ý giữ ở quy mô nhỏ.

Đây là một lựa chọn thiết kế dựa trên hai quan sát:

- Phương pháp RL từ đầu (*RL-from-scratch*) có biểu hiện thiếu ổn định.
- RL có mục tiêu, với phần thưởng tốt, có thể tạo ra năng lực tổ hợp khi được xây dựng trên nền tảng khởi tạo từ SFT.

Chi tiết được trình bày trong Mục 4.2 và Phụ lục G.

#### **3.3. KG y khoa: Unified Medical Language System (UMLS)**

Chúng tôi hiện thực hóa khung phương pháp trên một KG y sinh tiêu chuẩn dựa trên UMLS (Bodenreider, 2004), hệ thống mã hóa các hệ thống thuật ngữ y khoa chuẩn dưới dạng đồ thị có cấu trúc.

Mỗi sự kiện được biểu diễn dưới dạng bộ ba:

\\[ (head,\ relation,\ tail) \\]

Các đường đi nhiều bước:

\\[ P=(h_i,r_i,t_i)\_{i=1}^{L} \\]

đóng vai trò là những thành phần tiên đề để kết hợp tri thức. Chúng được sử dụng nhằm:

- Tạo các nhiệm vụ hỏi–đáp.
- Tạo tín hiệu phần thưởng căn chỉnh theo đường đi.
- Đánh giá tính chính xác của câu trả lời.

Quy trình tạo nhiệm vụ QA và các lựa chọn trong thiết kế phần thưởng sẽ được mô tả trong phần tiếp theo.

### **4. Phương pháp (Methodology)**

Phần này trình bày cách xây dựng dữ liệu và quy trình huấn luyện của chúng tôi.

Chúng tôi nhấn mạnh các quyết định thiết kế theo trình tự, bao gồm:

- Lựa chọn tập dữ liệu.
- Khởi tạo mô hình bằng SFT.
- Ngân sách dành cho RL.
- Thiết kế phần thưởng.
- Các thí nghiệm được sử dụng để định hướng những lựa chọn trên.

Quy trình huấn luyện được thiết kế để chuyển đổi một mô hình nền từ năng lực tổng quát rộng sang khả năng suy luận chuyên sâu, có tính tổ hợp trong lĩnh vực y khoa.

Hình 2 trình bày tổng quan quy trình này.

#### **4.1. Xây dựng dữ liệu và neo vào các tiên đề (Data Construction and Axiomatic Grounding)**


Với môi trường kiểm thử tập trung vào suy luận tổ hợp, chúng tôi muốn bảo đảm rằng mô hình học được chiều sâu suy luận thực sự, thay vì chỉ ghi nhớ các mẫu.

Vì vậy, chúng tôi sử dụng quy trình tạo và tuyển chọn dữ liệu của Dedhia và cộng sự (2025). Quy trình này cho phép tạo ra các câu hỏi suy luận nhiều bước có cơ sở trong KG y khoa ở quy mô lớn.

Các khái niệm y khoa có cấu trúc, chẳng hạn bệnh lý, thuốc, dấu hiệu và cơ chế, được biểu diễn trong KG dưới dạng các bộ ba:

\\[ (head,\ relation,\ tail) \\]

Cách biểu diễn này cho phép tạo câu hỏi trực tiếp từ những đường đi trong KG có thể kiểm chứng và có cơ sở rõ ràng.

Các câu hỏi được tạo bằng ngôn ngữ tự nhiên dưới định dạng trắc nghiệm nhiều lựa chọn (MCQ), thông qua một LLM ở phía backend. Quá trình này thực hiện bằng cách duyệt các đường đi có độ dài \\(n\\) trong KG, trong đó \\(n\\) biểu thị số *hop* cần thiết để liên kết một nút bắt đầu với một nút đích.

Điều này cho phép kiểm soát chính xác độ phức tạp tổ hợp của từng truy vấn.

Ngoài ra, mỗi câu hỏi được ghép với:

- Một chuỗi suy luận chi tiết.
- Một đường đi chuẩn trong KG, bao gồm một chuỗi các bộ ba \\((head, relation, tail)\\) tạo thành một chuỗi logic có thể kiểm chứng.

Quy trình này giúp phân tầng câu hỏi theo độ dài đường đi (*hop length*), độ khó và danh mục ICD-10. Đồng thời, nó áp dụng sự tách biệt nghiêm ngặt giữa tập huấn luyện và tập kiểm thử ở cả cấp độ đường đi lẫn thực thể, nhằm tránh rò rỉ dữ liệu.

## **Trang 5 — Quy trình huấn luyện và lý do RL đơn độc chưa đủ**

<img width="1311" height="791" alt="image" src="https://github.com/user-attachments/assets/602f676a-551d-4c77-a506-21ee58631e3e" />

**Hình 2. Tổng quan quy trình SFT+RL**

Hình minh họa quy trình gồm hai giai đoạn chính:

- **Giai đoạn huấn luyện:** sử dụng các đường đi ngắn từ 1 đến 3 *hop*.
- **Giai đoạn suy luận:** đánh giá trên các đường đi dài từ 4 đến 5 *hop*.

Quy trình huấn luyện gồm ba bước:

\\[ \text{Base Model} \rightarrow \text{SFT (LoRA)} \rightarrow \text{RL (GRPO)} \\]

SFT giúp mô hình được neo vào tri thức chuyên ngành. Sau đó, tín hiệu phần thưởng suy ra từ đường đi trong KG ở giai đoạn RL cung cấp hình thức giám sát quá trình cần thiết cho suy luận tổ hợp.

Chúng tôi tạo một tập huấn luyện gồm **24.660 nhiệm vụ hỏi–đáp**, được thiết kế nhằm tối đa hóa độ bao phủ các nút trong KG.

Để đánh giá, chúng tôi sử dụng ICD-Bench — một tập kiểm thử không trùng lặp với tập huấn luyện, gồm **3.675 câu hỏi**.

Điểm quan trọng là:

- Tập huấn luyện gồm các đường đi từ 1 đến 3 *hop*.
- ICD-Bench bao gồm các nhiệm vụ có đường đi từ 2 đến 5 *hop*.
- Tập kiểm thử trải rộng trên 15 danh mục ICD-10.
- Độ khó được chia thành 5 mức, từ 1 (rất dễ) đến 5 (rất khó).

Phân tích chi tiết hơn về mức độ trùng lặp giữa tập huấn luyện và tập kiểm thử được trình bày trong Phụ lục D.

Quy trình huấn luyện gồm ba giai đoạn:

\\[ \text{Base Model} \rightarrow \text{SFT (LoRA)} \rightarrow \text{RL (GRPO)} \\]

Thiết kế này phản ánh giả thuyết trung tâm của chúng tôi: khả năng suy luận tổ hợp hình thành một cách đáng tin cậy nhất khi mô hình trước tiên được neo vào các chuỗi suy luận phong phú thông qua học có giám sát, sau đó được tinh chỉnh bằng các phần thưởng có khả năng mở rộng và căn chỉnh theo quá trình, được suy ra từ các đường đi trong KG.

Chúng tôi nhấn mạnh rằng toàn bộ dữ liệu huấn luyện và phần thưởng đều được suy ra từ cùng một KG, nhằm bảo đảm tính nhất quán giữa huấn luyện và đánh giá.

### **4.2. Chỉ sử dụng RL là chưa đủ (RL Alone is Insufficient)**

Một phát hiện cốt lõi của nghiên cứu là phương pháp Zero-RL — áp dụng GRPO trực tiếp lên LLM nền — không đủ để tạo ra chuyên môn sâu trong lĩnh vực ở quy mô mô hình mà chúng tôi nghiên cứu.

Mô hình cần hiểu được các tiên đề của lĩnh vực trước khi có thể học cách kết hợp chúng.

Bắt đầu từ mô hình nền Qwen3 8B, chúng tôi áp dụng GRPO trực tiếp bằng các tập con của dữ liệu huấn luyện với quy mô:

- 5.000 ví dụ.
- 10.000 ví dụ.
- Toàn bộ 24.660 ví dụ.

Qua các thiết lập này, chúng tôi nhận thấy RL có cải thiện hiệu năng so với mô hình nền. Tuy nhiên, nó không nhất quán vượt qua phương pháp chỉ sử dụng SFT trên cùng mô hình nền.

Điều đáng chú ý là ngân sách 5.000 ví dụ mang lại kết quả tốt nhất trong số các thiết lập RL được thử nghiệm.

Kết quả này gợi ý rằng RL thông thường ở quy mô lớn, nếu không có sự neo tri thức phù hợp, là chưa đủ để tạo ra hành vi suy luận tổ hợp. Đây là lý do thúc đẩy chúng tôi sử dụng SFT để khởi tạo mô hình trước.

Dựa trên các quan sát đó, chúng tôi sử dụng:

- 5.000 ví dụ cho giai đoạn RL.
- 19.660 ví dụ còn lại cho giai đoạn SFT.

Mô hình nền được tinh chỉnh bằng LoRA trên 19.660 ví dụ, sau đó được huấn luyện bằng GRPO trên 5.000 ví dụ còn lại theo quy trình SFT+RL.

Các thí nghiệm loại bỏ thành phần (*ablation*) chi tiết đối với quy trình Zero-RL và SFT+RL trên mô hình Qwen3 8B được trình bày trong Phụ lục A và B.

Prompt huấn luyện GRPO được trình bày trong Phụ lục H.

## **Trang 6 — Thiết kế phần thưởng**

### **4.3. Khảo sát thiết kế phần thưởng cho suy luận tổ hợp (Reward Design Exploration for Compositional Reasoning)**

Một mục tiêu trung tâm, đồng thời là đóng góp mới của nghiên cứu này, là thiết kế các tín hiệu phần thưởng có khả năng mở rộng trong quá trình huấn luyện, giúp mô hình thực hiện suy luận tổ hợp vượt ra ngoài mức độ hiểu biết bề mặt.

Để đạt được mục tiêu đó, chúng tôi tiến hành nhiều thí nghiệm loại bỏ thành phần (*ablation studies*), sử dụng kết hợp bốn tín hiệu phần thưởng riêng biệt nhằm xác định tín hiệu nào thúc đẩy tốt nhất khả năng kết hợp tri thức có thể kiểm chứng.

**Bốn tín hiệu phần thưởng được khảo sát:**

- **Độ chính xác nhị phân —&#x20;**\\(R\_{bin}\\)**:** Tín hiệu dựa trên kết quả, thưởng cho đáp án cuối cùng.
- **Độ tương đồng —&#x20;**\\(R\_{sim}\\)**:** Phần thưởng dựa trên chưng cất tri thức, đo độ tương đồng Jaccard giữa đầu ra của mô hình và chuỗi suy luận của chuyên gia. Chuỗi tham chiếu này được tạo bởi Gemini 2.5 Pro trong quá trình tuyển chọn dữ liệu.
- **Chất lượng suy nghĩ —&#x20;**\\(R\_{think}\\)**:** Phần thưởng được thiết kế để đánh giá chất lượng suy nghĩ và độ dài của nội dung được tạo ra.
- **Căn chỉnh theo đường đi —&#x20;**\\(R\_{path}\\)**:** Một phần thưởng mới, chấm điểm mô hình dựa trên mức độ bao phủ các bộ ba trong KG chuẩn bởi câu trả lời của mô hình.

Chúng tôi tiến hành khảo sát có hệ thống bằng cách đánh giá các tổ hợp phần thưởng khác nhau, luôn bao gồm \\(R\_{bin}\\) — tín hiệu tối thiểu, nhận giá trị +1 nếu đúng và 0 nếu sai.

Qua thực nghiệm, chúng tôi nhận thấy:

- \\(R\_{think}\\) thường thiếu ổn định và dẫn đến hiện tượng *reward hacking*, tạo ra các chuỗi suy luận không hiệu quả.
- \\(R\_{sim}\\) cũng không tối ưu. Điều này gợi ý rằng phần thưởng dựa trên chưng cất có thể khiến mô hình tối ưu hóa quá mức việc bắt chước hình thức diễn đạt, thay vì thực sự kết hợp logic.

Các phát hiện nhấn mạnh sức mạnh của sự đơn giản: **kết hợp căn chỉnh theo đường đi và độ chính xác nhị phân tạo ra tín hiệu mạnh nhất cho khả năng suy luận tổ hợp**.

Trong khi \\(R\_{bin}\\) tối ưu hóa tính chính xác của kết quả, \\(R\_{path}\\) thưởng cho mô hình khi xác định và áp dụng các sự kiện tiên đề — tức các bộ ba — cần thiết để kết hợp tri thức và tạo ra lời giải đúng.

Để tăng cường hơn nữa tín hiệu đánh giá kết quả, chúng tôi thay thế \\(R\_{bin}\\) đơn giản bằng kỹ thuật tăng cường lấy mẫu âm (*negative sampling reinforcement*) theo Zhu và cộng sự (2025). Kỹ thuật này phạt các kết quả được tạo ra không chính xác bằng cách tăng trọng số của phần thưởng âm, qua đó khuyến khích mô hình khám phá những quỹ đạo khác có khả năng dẫn đến đáp án đúng.

### **4.4. Công thức phần thưởng có neo vào KG (KG-Grounded Reward Formulation)**

Để cung cấp tín hiệu phần thưởng vững chắc, hỗ trợ khả năng kết hợp tri thức, chúng tôi phát triển một hàm phần thưởng tổng hợp cân bằng giữa độ chính xác của kết quả và mức độ căn chỉnh ở cấp độ đường đi, được neo vào KG.

Giả sử mô hình tạo ra câu trả lời \\(y\\) cho câu hỏi \\(q\\), bao gồm:

- Chuỗi suy luận \\(r\\).
- Đáp án cuối cùng \\(\hat{a}\\).

Với mỗi nhiệm vụ QA, chúng ta có đáp án chuẩn \\(a^\*\\) và đường đi chuẩn trong KG:

\\[ P=(h_i,r_i,t_i)\_{i=1}^{L} \\]

Trong đó \\(L\\) là độ dài của đường đi.

Tổng phần thưởng được xác định bằng tổng của hai thành phần:

\\[ \boxed{ R\_{total}(y) = R\_{bin}(\hat{a},a^\*) + R\_{path}(r,P) } \\]

#### **Phần thưởng độ chính xác nhị phân (Binary Correctness Reward)**

Thành phần này cung cấp tín hiệu giám sát tối thiểu nhưng cần thiết đối với đáp án cuối cùng.

\\[ R\_{bin}(\hat{a},a^\*)= \begin{cases} \alpha, & \text{nếu } \hat{a}=a^\*\\\ -\beta, & \text{trong trường hợp ngược lại} \end{cases} \\]

Trong đó:

\\[ \alpha,\beta>0,\quad \beta>\alpha \\]

Thiết kế bất đối xứng này giúp bảo đảm quá trình học ổn định bằng cách khuyến khích mô hình khám phá các con đường thay thế có thể dẫn đến đáp án đúng.

Chúng tôi sử dụng:

\\[ \alpha=0.1,\qquad \beta=1 \\]

theo các khảo sát của Zhu và cộng sự (2025).

#### **Phần thưởng căn chỉnh đường đi (Path Alignment Reward — có neo vào KG)**

Đổi mới kỹ thuật chính của chúng tôi là \\(R\_{path}\\). Thành phần này cung cấp hình thức giám sát quá trình tự động và có khả năng mở rộng, bằng cách đánh giá xem chuỗi suy luận của mô hình có căn chỉnh với đường đi chuẩn trong KG hay không trong quá trình hậu huấn luyện RL.

Trước tiên, chúng tôi tách token và chuẩn hóa chuỗi suy luận \\(r\\) để trích xuất một tập các token dạng văn bản:

\\[ T(r) \\]

Tiếp theo, chúng tôi tạo tập token tương ứng từ đường đi chuẩn \\(P\\):

\\[ T(P) \\]

Tập này đại diện cho các thực thể xuất hiện trong đường đi \\(P\\).

Tín hiệu cốt lõi là **độ bao phủ đường đi** (*path coverage*):

\\[ \boxed{ coverage(r,P) = \frac{|T(r)\cap T(P)|}{|T(P)|} } \\]

Chúng tôi bổ sung một ràng buộc số lượng khớp tối thiểu (*minimum-hit constraint*), yêu cầu chuỗi suy luận phải căn chỉnh với ít nhất hai thực thể khác nhau trong đường đi.

Mục đích là ngăn chặn những trường hợp khớp đơn giản, mang tính tầm thường và thúc đẩy khả năng kết hợp logic.

Ngoài ra, chúng tôi áp dụng một hình phạt lặp lại (*repetition penalty*) nhằm giảm thiểu hiện tượng *reward hacking* và tránh sự suy thoái ngôn ngữ.

Phần thưởng cuối cùng được định nghĩa như sau:

\\[ R\_{path}(r,P) = \min\left( \gamma_1\cdot coverage(r,P) + \gamma_2\cdot I\left(|T(r)\cap T(P)|\geq 2\right), R\_{max} \right) \\]

Sau đó, giá trị này được nhân với hệ số phạt lặp lại \\(\phi\_{rep}\\) và giới hạn ở một giá trị tối đa cố định.

Các tham số được sử dụng là:

\\[ \gamma_1=1.2,\qquad \gamma_2=0.3,\qquad R\_{max}=1.5 \\]

Tổng phần thưởng \\(R\_{total}\\) có tính chất giám sát ở cấp độ quá trình, được neo vào tri thức và hỗ trợ suy luận tổ hợp.

Nó có thể mở rộng dễ dàng và được kiểm chứng thuận tiện nhờ nền tảng tri thức trong KG.

Hơn nữa, khác với phương pháp chưng cất dựa trên độ tương đồng hoặc phần thưởng dựa trên tiêu chí do AI tạo ra, việc căn chỉnh ở đây được chấm điểm dựa trên cấu trúc tri thức thực sự của lĩnh vực, thay vì sự bắt chước về phong cách diễn đạt.

Công thức chính thức của \\(R\_{sim}\\) và \\(R\_{think}\\) được trình bày trong Phụ lục C.

## **Trang 7 — Mở rộng quy mô và kết quả thực nghiệm**

### **4.5. Mở rộng quy mô và đánh giá chuẩn (Scaling and Benchmarking)**

Chúng tôi đánh giá quy trình trên mô hình Qwen3 8B trước, sau đó mở rộng các phát hiện sang phiên bản 14B mà không thay đổi phương pháp.

Mô hình 14B được huấn luyện theo quy trình đề xuất không chỉ khái quát hóa tốt trên các nhiệm vụ 2 và 3 *hop*, mà còn đạt hiệu quả đáng kể trên các nhiệm vụ 4 và 5 *hop*, vượt qua những mô hình tiên tiến có quy mô lớn hơn nhiều.

Ngoài độ chính xác tổng thể, chúng tôi phân tầng hiệu năng theo:

- Độ dài đường đi (*hop length*).
- Mức độ khó.
- Danh mục ICD-10.
- Độ vững chắc trong bài kiểm tra xáo trộn thứ tự lựa chọn đáp án.

### **5. Kết quả (Results)**

**Thiết lập thực nghiệm (Setup)**

Ban đầu, chúng tôi đánh giá ba hệ thống:

1. Mô hình Qwen3 14B nền.
2. Mô hình được huấn luyện bằng LoRA trên toàn bộ tập huấn luyện gồm 24.660 nhiệm vụ QA.
3. Quy trình SFT+RL được đề xuất, trong đó SFT sử dụng 19.660 nhiệm vụ, tiếp theo là GRPO trên 5.000 nhiệm vụ còn lại, dựa trên phần thưởng suy ra từ KG.

Chúng tôi không báo cáo kết quả của các mô hình được huấn luyện theo phương pháp Zero-RL ở đây, vì tất cả đều có hiệu năng thấp hơn phương pháp SFT trên toàn bộ tập dữ liệu. Chi tiết được trình bày trong Phụ lục A.

Tất cả các đánh giá đều sử dụng tập kiểm thử ICD-Bench độc lập gồm 3.675 nhiệm vụ, nhằm xác minh liệu các tín hiệu suy ra từ đường đi có thực sự hỗ trợ suy luận tổ hợp hay không.

Cuối cùng, chúng tôi đánh giá mô hình SFT+RL so với các mô hình suy luận và mô hình tiên tiến có quy mô lớn hơn.

Các câu trả lời mẫu của mô hình Qwen3 14B SFT+RL cuối cùng được trình bày trong Phụ lục F.

### **5.1. Mở rộng khả năng kết hợp tri thức: Từ huấn luyện đường đi ngắn đến suy luận đường đi dài (Scaling Composition: From Short-Hop Training to Long-Hop Reasoning)**

Luận điểm chính của nghiên cứu là KG hoạt động như một mô hình phần thưởng tiềm ẩn, và việc neo quá trình suy luận của mô hình vào các tín hiệu suy ra từ đường đi giúp mô hình học được logic nền tảng của việc kết hợp tri thức, thay vì chỉ lặp lại thông tin đã thấy trong quá trình huấn luyện.

**Hình 3. Độ chính xác theo số bước suy luận (Accuracy by Hop Length)**

Mô hình SFT+RL không chỉ vượt trội hơn các mô hình cơ sở trên những nhiệm vụ 2–3 *hop*, mà còn thể hiện xu hướng cải thiện hiệu năng trên các nhiệm vụ 4–5 *hop* chưa từng gặp. Điều này xác nhận vai trò của “cầu nối tổ hợp” được tạo ra bởi phần thưởng căn chỉnh theo đường đi.

#### **Tín hiệu suy ra từ đường đi giúp tăng cường suy luận tổ hợp**

Trong giai đoạn huấn luyện SFT+RL, mô hình chỉ được tiếp xúc với các đường đi 1, 2 và 3 *hop*. Mô hình hoàn toàn chưa được tiếp xúc với các nhiệm vụ đòi hỏi suy luận 4 hoặc 5 *hop*.

Như thể hiện trong Hình 3, mô hình SFT+RL khái quát hóa sang các đường đi dài tốt hơn đáng kể, đạt mức cải thiện:

- **7,5%** trên các câu hỏi 4 *hop* chưa từng gặp.
- **11,1%** trên các câu hỏi 5 *hop* chưa từng gặp.

Các mức cải thiện này được tính tương đối so với phương pháp chỉ sử dụng SFT.

Sự cải thiện không phải do mô hình đã được tiếp xúc với các chuỗi suy luận dài hơn, bởi vì phân phối huấn luyện và đánh giá là giống nhau giữa tất cả các mô hình.

Thay vào đó, kết quả phản ánh tác động của các tín hiệu suy ra từ đường đi được đưa vào trong giai đoạn RL.

Bằng cách thưởng cho những khẳng định của mô hình căn chỉnh trực tiếp với đường đi chuẩn trong KG, mô hình học được logic của việc kết hợp tri thức.

Điểm quan trọng là khoảng cách khái quát hóa giữa phương pháp SFT-only và SFT+RL tăng lên khi số lượng *hop* tăng.

Đây là một dấu hiệu đặc trưng của việc học tổ hợp thực sự.

Tín hiệu phần thưởng suy ra từ KG (\\(R\_{path}\\)) giúp mô hình phân rã quá trình suy luận có chiều sâu thành những bước có thể kiểm chứng, sau đó kết hợp chúng để thực hiện suy luận vượt ra ngoài mức độ phức tạp đã xuất hiện trong quá trình huấn luyện.

## **Trang 8 — Độ vững chắc theo độ khó và phân tích ICD-10**

### **5.2. Độ vững chắc đối với các nhiệm vụ đòi hỏi chiều sâu suy luận (Robustness to Tasks Involving Reasoning Depth)**

Một thách thức đáng kể trong suy luận y khoa là duy trì tính chính xác khi độ phức tạp của nhiệm vụ tăng lên.

Các chỉ số hiệu năng tổng hợp thường che khuất những thất bại của mô hình trong các tình huống hiếm gặp nhưng có độ khó cao, nơi khả năng suy luận sâu đóng vai trò then chốt.

Chúng tôi gán mức độ khó từ 1 (rất dễ) đến 5 (rất khó) cho từng câu hỏi trong ICD-Bench, sau đó đánh giá hiệu năng của mô hình theo độ khó của câu hỏi.

**Hình 4. Độ chính xác theo mức độ khó (Accuracy by Difficulty Level)**

Trong khi khả năng suy luận của mô hình nền suy giảm mạnh khi độ phức tạp của nhiệm vụ tăng lên, quy trình SFT+RL thể hiện độ vững chắc tốt hơn, duy trì ưu thế ổn định so với mô hình SFT-only ở tất cả các mức độ khó.

#### **Ưu thế trên các nhiệm vụ có độ phức tạp cao (Dominance in High-Complexity Tasks)**

Kết quả trong Hình 4 cho thấy quy trình SFT+RL, được neo vào các tín hiệu suy ra từ đường đi, mang lại mức cải thiện đáng kể nhất khi độ phức tạp của nhiệm vụ tăng lên.

Trên các nhiệm vụ mức 5, độ chính xác của mô hình nền giảm xuống còn **19,94%**. Điều này cho thấy hiệu năng của mô hình còn thấp hơn cả mức đoán ngẫu nhiên trong những tình huống lâm sàng phức tạp.

Trong khi phương pháp SFT-only cải thiện kết quả lên **48,93%**, mô hình SFT+RL đạt **56,75%**, gần gấp ba lần hiệu năng của mô hình nền.

#### **Tính nhất quán trên tất cả các mức độ khó (Consistency across all Difficulty Levels)**

Trên các nhiệm vụ mức 1, mô hình của chúng tôi đạt độ chính xác gần mức tối đa, với kết quả **93,49%**.

Khoảng cách hiệu năng vẫn được duy trì ổn định qua các mức độ khó, trong đó mô hình SFT+RL luôn dẫn trước mô hình SFT-only từ 7% đến 10%.

Điều này cho thấy việc sử dụng KG như một mô hình phần thưởng tiềm ẩn giúp nâng mức hiệu năng tối thiểu của mô hình đối với những truy vấn phức tạp nhất.

Trên các nhiệm vụ mức 5, nơi ngay cả những mô hình tiên tiến quy mô lớn cũng gặp khó khăn, việc duy trì độ chính xác trên 56% là minh chứng cho thấy phần thưởng căn chỉnh theo đường đi không chỉ cải thiện khả năng suy luận về mặt phong cách. Nó giúp mô hình thực sự kết hợp các chuỗi suy luận nhiều bước một cách đáng tin cậy.

### **5.3. Phân tích theo danh mục ICD-10: Những cải thiện nhờ KG được phân bố rộng rãi (ICD-10 Category Analysis: KG-grounded Gains Are Broadly Distributed)**

Để kết nối đánh giá thực nghiệm với các cấu trúc có ý nghĩa lâm sàng trong thực tế, chúng tôi sử dụng hệ thống phân loại do Dedhia và cộng sự (2025) giới thiệu.

Hệ thống này nhóm các câu hỏi trong ICD-Bench thành 15 danh mục ICD-10 trong giai đoạn tuyển chọn dữ liệu.

Việc phân loại cho phép chúng tôi đánh giá phạm vi tác động của phương pháp, đồng thời xác định liệu những cải thiện của mô hình SFT+RL chỉ tập trung ở một vài chuyên ngành y khoa hay được phân bố trên nhiều chuyên ngành có tính ứng dụng thực tế.

Phân tích được trực quan hóa trong Hình 5 cho thấy quy trình SFT+RL luôn đạt độ chính xác cao nhất và duy trì khoảng cách đáng kể so với mô hình SFT-only trên tất cả các danh mục y khoa.

Một số mức cải thiện đáng kể nhất xuất hiện trong những lĩnh vực có mức độ rủi ro cao, chẳng hạn:

- Bệnh lý về máu và hệ miễn dịch (*Blood and Immune System Diseases*).
- Bệnh lý hệ tuần hoàn (*Circulatory System Diseases*).

Đây là những lĩnh vực mà suy luận chẩn đoán thường đòi hỏi phải kết hợp bằng chứng phức tạp qua nhiều bước.

Kết quả này phù hợp với lựa chọn thiết kế của chúng tôi: suy ra phần thưởng từ các đường đi trong KG. Phần thưởng căn chỉnh theo đường đi có thể cung cấp một tín hiệu trung gian có ý nghĩa và định hình hành vi suy luận tổ hợp tốt hơn.

**Hình 5. Độ chính xác theo danh mục ICD-10**

Các phần thưởng căn chỉnh theo đường đi liên tục cải thiện hiệu năng trên cả 15 phân nhóm y khoa.

## **Trang 9 — Khả năng chống nhiễu định dạng**

### **5.4. Độ vững chắc trước các biến đổi định dạng (Robustness to Format Perturbation)**

Một dạng thất bại phổ biến của LLM là phụ thuộc vào những dấu hiệu bề ngoài, chẳng hạn thứ tự các lựa chọn và vị trí đáp án trong danh sách câu hỏi trắc nghiệm, thay vì dựa vào nội dung logic thực sự và chuỗi suy luận.

Để đánh giá khả năng chống lại thiên lệch vị trí (*positional bias*) này, chúng tôi đưa các mô hình vào bài kiểm tra Stress-Test 3 (xáo trộn lựa chọn đáp án) của Gu và cộng sự (2025).

Trong bài kiểm tra này, thứ tự của các phương án gây nhiễu không chính xác được xáo trộn ngẫu nhiên, trong khi vị trí của đáp án đúng được giữ nguyên.

**Bảng 1. Phân tích tác động của việc thay đổi định dạng lựa chọn đáp án**

| Phương pháp            | Định dạng chuẩn | Đã xáo trộn | Chênh lệch |
| ---------------------- | --------------- | ----------- | ---------- |
| SFT-only               | 75,95%          | 74,91%      | −1,04%     |
| SFT+RL (của chúng tôi) | 83,62%          | 82,45%      | −1,17%     |

Kết quả trong Bảng 1 cho thấy phương pháp của chúng tôi có độ vững chắc đáng chú ý so với các mô hình tiên tiến được phân tích trong những nghiên cứu trước.

Trong khi các hệ thống hàng đầu như GPT-5 và Gemini 2.5 Pro được ghi nhận có mức suy giảm hiệu năng từ 4% đến 6% trước những biến đổi tương tự trong bối cảnh y khoa chỉ sử dụng văn bản (Gu và cộng sự, 2025), các mô hình của chúng tôi duy trì hiệu năng gần như ổn định, với mức suy giảm không đáng kể, xấp xỉ 1%.

#### **Tầm quan trọng của dữ liệu chất lượng cao (Importance of High-Quality Data)**

Khả năng chống chịu này làm nổi bật một nguyên lý nền tảng của học máy: **việc sử dụng dữ liệu chất lượng cao và có cơ sở là yếu tố tối quan trọng**.

Quy trình tuyển chọn dữ liệu và huấn luyện của chúng tôi khuyến khích mô hình xác định đáp án đúng dựa trên một đường suy luận có thể kiểm chứng, thay vì dựa vào những mẫu tắt (*shortcut patterns*) xuất hiện trong quá trình huấn luyện không có cấu trúc.

Thực tế là ngay cả mô hình SFT-only, được huấn luyện trên các chuỗi suy luận chất lượng cao, cũng thể hiện tính ổn định như vậy. Điều này cho thấy việc neo mô hình vào tri thức tiên đề có cấu trúc của lĩnh vực quan trọng không kém quá trình tối ưu hóa RL tiếp theo.

Bằng cách neo mô hình vào tri thức và bảo đảm rằng mô hình học được khả năng kết hợp logic thực sự, chúng ta tiến gần hơn đến những hệ thống có năng lực chuyên môn thực chất, thay vì chỉ tạo ra “ảo giác về sự sẵn sàng” (*illusion of readiness*).

## **Trang 10 — Hiệu quả thuật toán so với việc mở rộng quy mô mô hình**

### **5.5. Hiệu quả thuật toán so với quy mô: Vượt qua các mô hình tiên tiến (Algorithmic Efficiency vs. Scale: Surpassing Frontier Models)**

Một trong những luận điểm trung tâm của chúng tôi là: thiết kế phần thưởng cẩn thận và tuyển chọn dữ liệu từ dưới lên có thể tạo ra khả năng suy luận tổ hợp vượt qua phương pháp mở rộng quy mô bằng sức mạnh tính toán theo cách tiếp cận từ trên xuống (*top-down brute-force scaling*).

Để kiểm chứng điều này, chúng tôi so sánh mô hình SFT+RL 14B với hai nhóm mô hình chuẩn khác nhau:

1. **Các mô hình tiên tiến quy mô lớn:** GPT-5.2 và Gemini 3 Pro, đại diện cho giới hạn năng lực suy luận zero-shot tổng quát.
2. **QwQ-Med-3 (32B):** Một mô hình chuyên gia trong lĩnh vực y khoa, được chưng cất để phục vụ suy luận y khoa.

**Hình 6. So sánh độ chính xác với các mô hình tiên tiến theo số bước suy luận**

Trong khi độ chính xác của các mô hình tổng quát lớn suy giảm khi chuỗi suy luận dài hơn, mô hình SFT+RL 14B của chúng tôi đạt độ chính xác cao nhất trên các truy vấn 5 *hop* chưa từng gặp. Kết quả này cho thấy KG có thể đóng vai trò là một bộ giám sát vượt trội cho khả năng kết hợp tri thức phức tạp.

#### **Vượt qua các mô hình tiên tiến (Superiority over Frontier Models)**

Chúng tôi đánh giá hiệu năng zero-shot của mô hình so với các mô hình tổng quát hàng đầu trong Hình 6.

Kết quả cho thấy việc neo một mô hình nhỏ hơn vào các tiên đề của một lĩnh vực có thể giúp mô hình đó vượt qua những mô hình lớn hơn, được huấn luyện tổng quát, trên các nhiệm vụ suy luận phức tạp.

Chúng tôi cũng nhận thấy một xu hướng đáng chú ý:

- GPT-5.2 và Gemini 3 Pro duy trì hiệu năng tương đối tốt trên các đường suy luận ngắn.
- Tuy nhiên, độ chính xác của chúng chững lại hoặc suy giảm khi số lượng *hop* tăng lên.
- Ngược lại, mô hình của chúng tôi thể hiện xu hướng cải thiện tích cực theo độ phức tạp tổ hợp và đạt độ chính xác cao nhất **89,33% trên các truy vấn 5-hop**.

Điều này củng cố luận điểm rằng các tín hiệu suy ra từ đường đi và được neo vào KG dạy mô hình cách kết hợp các tiên đề, thay vì chỉ nhận diện những mẫu thông thường.

#### **Vượt qua quy mô của mô hình chuyên gia được chưng cất (Surpassing Expert-distilled Scale — SFT-Only)**

Cuối cùng, chúng tôi so sánh mô hình của mình với QwQ-Med-3 do Dedhia và cộng sự (2025) giới thiệu. Mô hình này được huấn luyện trên một phân phối dữ liệu tương tự.

Để bảo đảm tính công bằng trong so sánh, chúng tôi sử dụng chỉ số bỏ phiếu đa số (*majority voting*) với:

\\[ n=16 \\]

Chỉ số tổng hợp này tương ứng với phương pháp được sử dụng trong nghiên cứu của họ (xem Bảng 2).

Trong khi mô hình QwQ-Med-3 có lợi thế nhỏ trên các nhiệm vụ có độ khó thấp — vốn thường dựa nhiều vào khả năng ghi nhớ thông tin thực tế — mô hình của chúng tôi đã thu hẹp được khoảng cách giữa ghi nhớ và suy luận (*recall-reasoning gap*).

Bằng cách sử dụng KG như một mô hình phần thưởng tiềm ẩn, chúng tôi giúp một kiến trúc nhỏ hơn có thể “suy luận tốt hơn” một mô hình lớn hơn nhiều.

Điều này xác nhận tiền đề của chúng tôi: mặc dù quy mô là một công cụ mạnh để mở rộng phạm vi tri thức, **phần thưởng được căn chỉnh theo đường đi mới là cầu nối thực sự dẫn đến khả năng suy luận tổ hợp chuyên sâu**.

## **Trang 11 — Kết quả so sánh, Thảo luận và Kết luận**

### **Bảng 2. Hiệu năng theo mức độ khó (sử dụng majority voting)**

| Mức độ khó | QwQ-Med-3 32B | Mô hình của chúng tôi 14B | Chênh lệch |
| ---------- | ------------- | ------------------------- | ---------- |
| 1          | 96,75%        | 94,23%                    | −2,52%     |
| 2          | 83,79%        | 85,63%                    | +1,84%     |
| 3          | 79,33%        | 80,33%                    | +1,00%     |
| 4          | 70,56%        | 71,50%                    | +0,94%     |
| 5          | 49,69%        | 59,05%                    | +9,36%     |

Bảng 2 cho thấy mô hình 14B của chúng tôi có độ chính xác thấp hơn QwQ-Med-3 32B ở mức độ khó 1. Tuy nhiên, mô hình đạt kết quả cao hơn ở tất cả các mức độ khó từ 2 đến 5.

Đặc biệt, khoảng cách lớn nhất xuất hiện ở mức độ khó 5: mô hình 14B đạt 59,05%, cao hơn 9,36 điểm phần trăm so với QwQ-Med-3 32B.

### **6. Thảo luận (Discussion)**

Các ý tưởng và kết quả được trình bày trong nghiên cứu này cho thấy một sự thay đổi căn bản trong cách tiếp cận việc phát triển năng lực suy luận ở cấp độ chuyên gia.

Bằng cách sử dụng KG như một mô hình phần thưởng tiềm ẩn, chúng tôi chứng minh rằng các thành phần tri thức nền tảng (*bottom-up primitives*) của một lĩnh vực có thể đóng vai trò là bộ giám sát quá trình có khả năng mở rộng cao và có thể kiểm chứng.

Khác với phương pháp giám sát quá trình có sự tham gia của con người (*human-in-the-loop process supervision*) hiện nay — vốn có chi phí quá cao và không khả thi khi mở rộng lên hàng triệu chuỗi suy luận trên nhiều lĩnh vực — tín hiệu phần thưởng suy ra từ đường đi cung cấp một cơ chế neo vào các tiên đề có khả năng tự động hóa và mở rộng.

Hơn nữa, các phát hiện của chúng tôi củng cố một nguyên lý cơ bản của học máy:

**Dữ liệu tốt là yếu tố tối quan trọng!**

Chúng tôi cho thấy rằng khi mô hình được huấn luyện với nền tảng tiên đề phù hợp, chúng có thể phát triển kỹ năng suy luận tổ hợp vững chắc, vượt ra ngoài khả năng ghi nhớ thông tin đơn giản.

Điều này thể hiện rõ nhất qua khả năng mô hình của chúng tôi vượt qua những mô hình tổng quát lớn hơn rất nhiều.

Trong khi việc mở rộng quy mô bằng sức mạnh tính toán vẫn tiếp tục chi phối quá trình tìm kiếm trí tuệ nhân tạo tổng quát (*Artificial General Intelligence – AGI*), nghiên cứu của chúng tôi gợi ý một con đường hiệu quả hơn để xây dựng các hệ thống siêu trí tuệ:

**Xây dựng những mô hình nhỏ, chuyên biệt, có khả năng làm chủ việc kết hợp tri thức trong từng lĩnh vực tương ứng.**

Cuối cùng, cơ chế thiết kế phần thưởng của chúng tôi vốn có khả năng mở rộng và không phụ thuộc vào một lĩnh vực cụ thể (*domain-agnostic*).

Bất kỳ lĩnh vực khoa học hoặc kỹ thuật nào có thể được biểu diễn dưới dạng một KG có cấu trúc đều có thể áp dụng quy trình này, từ hóa học hữu cơ đến hệ thống án lệ pháp luật.

Khi các KG chuyên ngành tiếp tục mở rộng về phạm vi bao phủ và độ chính xác, chúng cung cấp một con đường thực tiễn để xây dựng những hệ thống có khả năng suy luận từ các nguyên lý nền tảng (*first principles*), thay vì dựa vào những tương quan bề mặt hoặc khả năng nhận diện mẫu đơn giản.

Chúng tôi xem công trình này là một bước đi ban đầu hướng tới khả năng xây dựng các hệ thống siêu trí tuệ chuyên biệt theo lĩnh vực, có khả năng mở rộng và kiểm chứng được.

Chúng tôi khuyến khích các nghiên cứu trong tương lai tiếp tục khám phá:

- Những cấu trúc đồ thị phong phú hơn.
- Các lĩnh vực ứng dụng rộng hơn.
- Sự tích hợp chặt chẽ hơn giữa tri thức ký hiệu (*symbolic knowledge*) và kiến trúc mạng nơ-ron.

Mục tiêu là xây dựng những hệ thống suy luận tốt hơn.

### **7. Kết luận (Conclusion)**

Chúng tôi giới thiệu một ý tưởng đơn giản và có tính tổng quát:

**Xem KG như một mô hình phần thưởng tiềm ẩn và sử dụng các phần thưởng suy ra từ đường đi ở quy mô lớn để dạy mô hình cách kết hợp những thành phần tri thức nền tảng của lĩnh vực thành các chuỗi suy luận dài hơn.**

Chúng tôi kết hợp SFT với một giai đoạn RL có quy mô nhỏ và phần thưởng được căn chỉnh theo đường đi trong KG (kết hợp với phần thưởng về tính chính xác).

Cách tiếp cận này tạo ra các mô hình có khả năng:

- Khái quát hóa từ dữ liệu huấn luyện 1–3 *hop* sang các bài toán 4–5 *hop* chưa từng gặp.
- Cải thiện độ chính xác nền tảng trên những nhiệm vụ khó nhất.
- Duy trì độ vững chắc trước các biến đổi định dạng.

Quy trình của chúng tôi mang lại những cải thiện nhất quán so với phương pháp chỉ sử dụng SFT và có thể vượt qua các mô hình lớn hơn nhiều.

Kết quả này xác nhận rằng dữ liệu tốt, có cơ sở và thiết kế phần thưởng — chứ không chỉ riêng quy mô mô hình — đóng vai trò trung tâm trong suy luận tổ hợp.

Mặc dù chúng tôi đã kiểm chứng thành công các luận điểm trong lĩnh vực y khoa, chúng tôi thừa nhận rằng đây mới chỉ là điểm khởi đầu.

Chúng tôi khuyến khích cộng đồng nghiên cứu tiếp tục tìm hiểu cách tận dụng các KG có cấu trúc làm bộ giám sát phần thưởng, nhằm xây dựng thế hệ hệ thống siêu trí tuệ tiếp theo.

### **Lời cảm ơn (Acknowledgments)**

Các thí nghiệm được báo cáo trong bài báo này được thực hiện trên những tài nguyên tính toán do các đơn vị sau quản lý và hỗ trợ:

- Princeton Research Computing.
- Princeton AI Lab.
- Princeton Language and Intelligence Initiative thuộc Đại học Princeton.

## **Thuật ngữ chính trong 11 trang đầu**

| Thuật ngữ                    | Cách dịch / ý nghĩa                         |
| ---------------------------- | ------------------------------------------- |
| Knowledge Graph (KG)         | Đồ thị tri thức                             |
| Implicit Reward Model        | Mô hình phần thưởng tiềm ẩn                 |
| Compositional Reasoning      | Suy luận tổ hợp                             |
| Multi-hop Reasoning          | Suy luận nhiều bước                         |
| Hop                          | Một bước liên kết giữa các nút trong đồ thị |
| Axiomatic Facts              | Các sự kiện tiên đề / sự kiện nền tảng      |
| Path                         | Đường đi trong đồ thị                       |
| Path Alignment               | Căn chỉnh theo đường đi                     |
| Path Coverage                | Độ bao phủ đường đi                         |
| Process Supervision          | Giám sát quá trình suy luận                 |
| Outcome Reward               | Phần thưởng dựa trên kết quả                |
| Reward Hacking               | Khai thác / lách hàm phần thưởng            |
| Reward Shaping               | Điều chỉnh hình dạng hàm phần thưởng        |
| Compositional Generalization | Khái quát hóa tổ hợp                        |
| Bottom-up Learning           | Học từ dưới lên                             |
| Top-down Distillation        | Chưng cất từ trên xuống                     |
| Zero-shot Generalization     | Khái quát hóa zero-shot                     |
| Majority Voting              | Bỏ phiếu đa số                              |
