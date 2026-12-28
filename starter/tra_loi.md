

## 1. Chiều cao phần đầu trang

| Bề rộng | Cách xếp | Chiều cao |
| ------: | :------- | --------: |
| 390 px  | 3 hàng   | 168 px    |
| 768 px  | 2 hàng   | 113,6 px  |
| 1024 px | 1 hàng   | 72 px     |
| 1280 px | 1 hàng   | 72 px     |

## 2. Bề rộng nhỏ nhất để ba khối nằm gọn một hàng

**Kết quả: 807 px** (ở 806 px, phần đầu trang vẫn cao 113,6 px).

### Vì sao khác 768 px?

768 px chỉ là điểm ngắt để chuyển sang xếp ngang (`flex-direction: row`).

| Thành phần                  |       Bề rộng  |
| :-------------------------- | -------------: |
| Tên trang (`.site-name`)    |        92,6 px |
| Ô tìm kiếm (`.search-form`) |       357,7 px |
| Liên kết (`.site-nav`)      |       292,1 px |
| Hai khoảng `gap`            |          32 px |
| `padding` hai bên           |          32 px |
| **Tổng**                    | **≈ 806,4 px** |

Làm tròn được **807 px**. Từ 768 px đến 806 px không đủ chỗ, nên do có `flex-wrap: wrap`, khối liên kết bị đẩy xuống hàng thứ hai.