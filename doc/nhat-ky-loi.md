
# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)
- Smoke test (make sim): PASS, 206/206 phép nhân đúng.
- tb_mul16 (make sim TB_TOP=tb_mul16), dòng LOI đầu tiên: phép nhân 13 × 11, p=0x00000000, mong đợi 0x0000008f.
- Trên dạng sóng: tại cạnh handshake, a=000d, b=000b; sau đó a, b đổi thành 0000. mplier=000b rồi dịch phải; acc không cộng ở chu kỳ CALC đầu dù mplier[0]=1
- Vì sao smoke test không chạy thấy lỗi này: smoke test giữ a, b ổn định sau khi gửi yêu cầu.
- Dòng RTL sai và cách sửa: đổi `if (b[cnt]) acc <= acc + mcand;` thành `if (mplier[0]) acc <= acc + mcand;`.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..)     | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           | FAIL                                     |
| 2   | PASS                           | FAIL                                     |
| 3   | FAIL                           | FAIL                                     |
| 4   | FAIL                           | FAIL                                     |
| 5   | PASS                           | FAIL                                     |
Smoke test khong thu: (1) resp_ready = 0 (backpressure), (2) gui yeu cau moi khi bo nhan con ban (moi phep nhan xong het roi moi gui phep sau).
## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1
- Tren dang song: o khoang 1475 ns state vao DONE (10), resp_valid = 1, resp_ready = 0, nhung sau 1 chu ky state ve IDLE (00) va resp_valid = 0
- Gia thuyet (dong RTL nao sai, vi sao): nhanh DONE trong always_comb chuyen sang IDLE ma khong cho resp_ready = 1
- Xac nhan: dung gia thuyet. Dong 44 cua mul16_l1.sv: "DONE: state_next = IDLE;" thieu dieu kien if (resp_ready) (ban dung la "DONE: if (resp_ready) state_next = IDLE;"), nen FSM roi DONE sau 1 chu ky du resp_ready = 0, resp_valid tut ve 0 va ket qua bi bo truoc khi ben nhan lay. Smoke test khong thay vi resp_ready luon bang 1.

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A2. Scoreboard bat them o cac ket qua sau (ket qua thu 2, 3 sai) la he qua cua A2.
- Tren dang song: khoang 190-205 ns state = 10 (DONE), resp_valid = 1 dung dac ta, nhung req_ready cung bang 1 du state khong phai IDLE (00). Ben gui nhan duoc req_ready = 1 nen trao doi yeu cau moi trong khi bo nhan con giu ket qua.
- Gia thuyet (dong RTL nao sai, vi sao): dong assign req_ready sai dieu kien, req_ready len 1 ca o DONE (vd so sanh state != CALC thay vi state == IDLE).
- Xac nhan: Dong 65 cua mul16_l2.sv: assign req_ready = (state != CALC) thay vi (state == IDLE), nen req_ready len 1 ca o DONE. Smoke test khong thay vi no cho phep gui yeu cau moi chi sau khi nhan xong ket qua, nen khong bao gio gui luc DONE.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3 (scoreboard bat them o ket qua thu 4, p=0x7ffe8001 mong doi 0xfffe0001, la he qua)
- Tren dang song: o phep 13x11, state sang DONE (10) som 1 chu ky so voi dac ta, resp_valid len 1 khi cnt moi toi F; vong cuoi (bit 15 cua b) khong duoc cong vao acc nen p sai khi b[15] = 1
- Gia thuyet: dieu kien roi CALC trong always_comb so cnt voi gia tri nho hon LAST (vd LAST-1), nen thoat som 1 vong
- Xac nhan: dung mot phan. Loi nam o dong 23 cua mul16_l3.sv: LAST = W - 2 thay vi W - 1, nen cnt == LAST dung som 1 chu ky (FSM sang DONE khi cnt = 14). Vong cuoi khong duoc cong nen sai khi b[15] = 1. Gia thuyet ban dau ve dieu kien trong always_comb sai vi tri: dieu kien dung, hang so LAST sai.

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: scoreboard (khong co A1-A4)
- Tren dang song: sau canh nhan yeu cau cua phep nhan tiep theo, acc va p van giu 0x8f cua phep truoc, khong ve 0; ket qua cac phep sau = ket qua dung + acc cu
- Gia thuyet: nhanh nap (IDLE va req_valid) trong datapath khong gan acc <= 0
- Xac nhan: dung gia thuyet. Nhanh nap trong mul16_l4.sv thieu dong acc <= '0 (dong 52 cua mul16.sv), nen acc khong ve 0 khi nhan yeu cau moi va cong don qua cac phep nhan. Phep dau dung vi acc ban dau bang 0.

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (scoreboard bat them: ket qua thu 21 p=0, mong doi 0x599f047b)
- Tren dang song: khoang 3827 ns state = DONE (10), resp_valid = 1, resp_ready = 0, acc = p = 599F047B. Khoang 3837 ns, state van la DONE nhung mplier nap lai 529A va acc/p ve 0, trong khi req_ready = 0.
- Gia thuyet: nhanh nap cua datapath thieu dieu kien state == IDLE, nen khi req_valid = 1 o DONE no van nap va xoa acc.
- Xac nhan: dung gia thuyet. Dong 51 cua mul16_l5.sv: if (state != CALC && req_valid) thay vi (state == IDLE && req_valid), nen o DONE voi req_valid = 1 datapath nap lai va xoa acc/p truoc khi ben nhan lay ket qua.
Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
