
# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)
- Smoke test (make sim): PASS, 206/206 phép nhân đúng.
- tb_mul16 (make sim TB_TOP=tb_mul16), dòng LOI đầu tiên: phép nhân 13 × 11, p=0x00000000, mong đợi 0x0000008f.
- Trên dạng sóng: tại cạnh handshake, a=000d, b=000b; sau đó a, b đổi thành 0000. mplier=000b rồi dịch phải; acc không cộng ở chu kỳ CALC đầu dù mplier[0]=1
- Vì sao smoke test không chạy thấy lỗi này: smoke test giữ a, b ổn định sau khi gửi yêu cầu.
- Dòng RTL sai và cách sửa: đổi `if (b[cnt]) acc <= acc + mcand;` thành `if (mplier[0]) acc <= acc + mcand;`.


## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           |                                          |
| 2   | PASS                           |                                          |
| 3   | FAIL                           |                                          |
| 4   | FAIL                           |                                          |
| 5   | PASS                           |                                          |
Smoke test khong thu: (1) resp_ready = 0 (backpressure), (2) gui yeu cau moi khi bo nhan con ban (moi phep nhan xong het roi moi gui phep sau).
## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:
Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
