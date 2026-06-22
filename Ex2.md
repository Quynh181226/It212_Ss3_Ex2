# SESSION 3 - BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Nội dung Prompt sau khi tối ưu

```text
Bạn hãy đóng vai là một Giảng viên Java giàu kinh nghiệm, có khả năng giải thích kiến thức lập trình theo hướng trực quan và dễ ghi nhớ.

Hãy giúp tôi tóm tắt và hệ thống hóa nội dung về Garbage Collection (GC) trong Java từ tài liệu được cung cấp.

Yêu cầu:
- Không chỉ tóm tắt dạng đoạn văn thông thường.
- Hãy trình bày kiến thức dưới dạng bảng so sánh giữa Young Generation và Old Generation.
- Bảng cần có các tiêu chí:
  + Các vùng con bên trong.
  + Loại đối tượng lưu trữ.
  + Điều kiện kích hoạt GC.
  + Tốc độ thực thi của GC.

Ngoài ra, hãy tạo thêm một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng:
new object → Eden Space → Survivor → Old Generation.

Mục tiêu là giúp sinh viên Java dễ học, dễ nhớ và hiểu được cơ chế hoạt động của Garbage Collection.

Hãy trình bày câu trả lời rõ ràng, có cấu trúc.
```

---

# 2. Phản hồi từ AI sau khi chạy thử prompt tối ưu

```text
## Tổng quan về Garbage Collection trong Java

Garbage Collection (GC) là cơ chế tự động quản lý bộ nhớ trong Java.

GC có nhiệm vụ tìm các đối tượng không còn được sử dụng và giải phóng bộ nhớ Heap để tránh lãng phí tài nguyên.

Bộ nhớ Heap được chia thành hai vùng chính:

- Young Generation
- Old Generation


| Tiêu chí | Young Generation | Old Generation |
|---|---|---|
| Các vùng con bên trong | Gồm Eden Space và hai vùng Survivor (S0, S1) | Là vùng lưu trữ các đối tượng có thời gian tồn tại lâu dài |
| Loại đối tượng lưu trữ | Chứa các đối tượng mới được tạo bằng từ khóa new | Chứa các đối tượng đã tồn tại lâu sau nhiều lần GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy sẽ xảy ra Minor GC | Khi Old Generation đầy sẽ xảy ra Major GC hoặc Full GC |
| Tốc độ thực thi của GC | Nhanh hơn vì chỉ xử lý một phần nhỏ Heap | Chậm hơn vì phải kiểm tra nhiều vùng nhớ hơn |

---

## Sơ đồ đường đi của một đối tượng trong Heap

```
          Tạo đối tượng mới
                |
                v
          Object = new
                |
                v
          +-------------+
          | Eden Space  |
          +-------------+
                |
          Eden đầy
                |
                v
          Minor GC chạy
                |
                v
       +----------------+
       | Survivor S0/S1 |
       +----------------+
                |
      Sống sót qua nhiều lần GC
                |
                v
        Đạt ngưỡng tuổi
                |
                v
       +----------------+
       | Old Generation |
       +----------------+
                |
                v
          Major / Full GC
```

---

## Giải thích ngắn gọn

Young Generation:

- Là nơi chứa đối tượng mới tạo.
- Thường xuyên xảy ra Minor GC.
- Do phạm vi xử lý nhỏ nên GC nhanh.

Old Generation:

- Chứa các đối tượng sống lâu.
- Ít bị dọn dẹp hơn.
- Khi Full GC xảy ra có thể làm chương trình tạm dừng (Stop-the-world).

Vì vậy Java chia Heap thành nhiều vùng để tối ưu hiệu suất quản lý bộ nhớ.
```