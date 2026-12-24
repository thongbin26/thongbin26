![Nguyễn Thái Minh Thông · Data Science & AI · DUT, Da Nang, Vietnam](./assets/profile.svg)

I'm **Thông**, a Data Science and AI student at the University of Danang – University of Science and Technology (DUT). I work with Python, from retrieving university notices to testing how well models predict prices for new phone families.

## Selected projects

### [UniTrust AI](https://github.com/thongbin26/UniTrust) · University notice verification

A forwarded message says registration closes on **September 25**. The university notice says **September 18**. In this demo, UniTrust flags the conflicting date and shows the official source.

I helped prepare the demo release. UniTrust combines BM25 and multilingual embeddings to find current notices. It checks claims against human-reviewed evidence and flags cases where the evidence is insufficient.

[Demo cases](https://github.com/thongbin26/UniTrust/blob/main/docs/COMPETITION_DEMO_INPUTS.md) · [Architecture](https://github.com/thongbin26/UniTrust#3-kiến-trúc-hệ-thống) · [My pull request](https://github.com/thongbin26/UniTrust/pull/1)

### [SmartPrice](https://github.com/thongbin26/SmartPrice/tree/develop) · Smartphone price prediction

I led a team of four and integrated our ML pipeline for **943 listings from 8 Vietnamese retailers**. We grouped variants by phone family so that each validation fold contained only families the model hadn’t seen.

In five-fold cross-validation on the pilot training set, Random Forest achieved a mean absolute error of **3.55 million VND**, compared with **10.47 million VND** for the median baseline.

[Evaluation method](https://github.com/thongbin26/SmartPrice/blob/develop/docs/CHECKPOINT.md) · [Model comparison](https://github.com/thongbin26/SmartPrice/blob/develop/results/metrics/checkpoint_pilot/model_comparison.csv) · [My integration work](https://github.com/thongbin26/SmartPrice/pull/8)

### [Ride dispatch simulator](https://github.com/Long-bit-lang/Module1) · Algorithms and data structures

I implemented the request queue, dispatcher and cancellation logic for a simulation of Da Nang's road network. If a rider cancels, the driver becomes available again at the same location and the cancelled request stays out of the queue.

[Dispatcher code](https://github.com/Long-bit-lang/Module1/blob/main/src/core/dispatcher.py) · [Tests](https://github.com/Long-bit-lang/Module1/blob/main/tests/test_dispatcher.py) · [My pull request](https://github.com/Long-bit-lang/Module1/pull/3)

<details>
<summary><strong>Giới thiệu bằng tiếng Việt</strong></summary>

Mình là **Nguyễn Thái Minh Thông**, sinh viên ngành Công nghệ thông tin, chuyên ngành Khoa học dữ liệu và Trí tuệ nhân tạo tại Trường Đại học Bách khoa – Đại học Đà Nẵng. Mình quan tâm đến cách tìm đúng nguồn thông tin và đánh giá mô hình trên dữ liệu mới.

- **UniTrust AI** · Mình tham gia chuẩn bị bản demo giúp sinh viên kiểm tra thông báo được chuyển tiếp, đối chiếu thời hạn với nguồn chính thức và nhận biết khi chưa đủ bằng chứng để kết luận.
- **SmartPrice** · Mình phụ trách nhóm 4 thành viên và tích hợp quy trình xử lý dữ liệu, huấn luyện, đánh giá mô hình dự đoán giá điện thoại. Nhóm tách dữ liệu theo dòng máy để tránh việc các biến thể gần giống nhau xuất hiện ở cả tập huấn luyện và tập đánh giá.
- **Mô phỏng điều phối xe** · Mình xây dựng hàng đợi yêu cầu, bộ điều phối và chức năng hủy chuyến trên mô hình mạng lưới đường phố Đà Nẵng.

</details>
