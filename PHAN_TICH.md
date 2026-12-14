
# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau play_first(), current trỏ tới node ZM001. Sau next_song(), current trỏ tới node ZM002. Nhưng prev_song() hiện tại lại dùng current.next nên nó đi theo liên kết next, từ ZM002 tới ZM003, tức là đi tới bài sau.

## 2. Dòng lệnh cần sửa trong prev_song

Sửa dòng self.current = self.current.next thành self.current = self.current.prev để current lùi về node đứng trước.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Sau play_first(), current là ZM001. Sau next_song(), current là ZM002. Lần prev_song() thứ nhất của code cũ lại đi theo next nên current thành ZM003. Lần prev_song() thứ hai, current.next là None nên lệnh gán làm current thành None. Dòng return tiếp theo truy cập self.current.value, nhưng None không có thuộc tính value nên phát sinh AttributeError: 'NoneType' object has no attribute 'value'.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Khi current đang ở node cuối, current.next là None. Nếu gán current = current.next thì current mất tham chiếu tới bài đang phát. Tương tự, ở node đầu thì current.prev là None. Vì vậy phải kiểm tra trước; nếu không thể đi tiếp hoặc lùi thì trả thông báo và giữ nguyên current.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Đang ở bài cuối khi current.next is None. Đang ở bài đầu khi current.prev is None.

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Trình phát mới mở có current là None. Code cũ chạy self.current.next nên báo AttributeError: 'NoneType' object has no attribute 'next' tại dòng self.current = self.current.next.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách trống, head là None. Code cũ gán current = head, tức current là None, rồi truy cập current.value nên báo AttributeError: 'NoneType' object has no attribute 'value'. Cần kiểm tra head is None trước; nếu đúng thì đặt current = None và trả về "Danh sách phát đang trống.". Nếu có bài thì gán current = head và trả về thông báo bài đang phát.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi, mỗi lần bấm nút chỉ kiểm tra current, kiểm tra prev hoặc next rồi di chuyển một liên kết nên có độ phức tạp O(1), không phụ thuộc danh sách có 3 hay 3.000 bài. Với danh sách liên kết đơn, node không có prev. Muốn tìm bài trước phải đi từ head để tìm node đứng ngay trước current, có thể phải duyệt gần hết danh sách nên tốn O(n) bước.

## Bảng trạng thái (nên điền)

| Thao tác            | current trước | current sau | Thông báo trả về                           |
| -------------------- | --------------- | ----------- | ---------------------------------------------- |
| play_first()         | None            | ZM001       | Đang phát: ZM001                             |
| next_song()          | ZM001           | ZM002       | Đang phát: ZM002                             |
| prev_song()          | ZM002           | ZM001       | Đang phát: ZM001                             |
| prev_song()          | ZM001           | ZM001       | Đã ở bài đầu, không thể lùi.          |
| next_song() ở ZM003 | ZM003           | ZM003       | Đã ở bài cuối, không thể chuyển tiếp. |
