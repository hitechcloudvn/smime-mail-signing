<p align="center"><img src="images/banner-vi.png" alt="S/MIME Mail Signing"></p>

# Showcase: S/MIME Mail Signing

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Ký số S/MIME cho thư mà WHMCS và HostBill gửi tới khách hàng.

Tải về: [PowerPoint](smime-mail-signing-vi.pptx) · [PDF](smime-mail-signing-vi.pdf)

## Từ chứng chỉ tới lá thư đã ký

| Trước đây | Với dự án này |
| --- | --- |
| WHMCS không ký được thư, hook lại chạy quá sớm | Module gửi thư ký trên lá thư đã dựng xong |
| CA gửi về một gói tệp chưa dùng ngay được | Một script đổi thành ba tệp đã kiểm tra |
| Chứng chỉ hết hạn mà không ai hay | Báo trước 30, 14, 7, 3 và 1 ngày |

## Trong gói có gì

<img src="images/features-vi.png" alt="Ký khi gửi; Đúng người gửi; Báo hết hạn; Nhật ký ký số; Chẩn đoán; Script thiết lập">

## Một lá thư được ký ra sao

<img src="images/flow-vi.png" alt="Chứng chỉ → Chuẩn bị → Cài đặt → Gửi">

## Vai trò từng phần

| Thành phần | Nhiệm vụ |
| --- | --- |
| modules/mail/smimesmtp | Module gửi thư WHMCS: SMTP kèm ký số |
| modules/addons/smimemonitor | Addon WHMCS: báo hết hạn và nhật ký |
| scripts/ | Chuẩn bị và kiểm tra tệp chứng chỉ |
| docs/en, docs/vi | Chứng chỉ, WHMCS, HostBill, xử lý lỗi |

## Thứ tự làm

1. Xin chứng chỉ S/MIME cho địa chỉ gửi thư
2. Chạy smime-setup.sh, để tệp ngoài web root
3. Cài module WHMCS hoặc bật plugin HostBill
4. Gửi thư thử và tìm dòng multipart/signed

```bash
gh repo clone hitechcloudvn/smime-mail-signing
cd smime-mail-signing

# turn the CA's files into smime.crt, ca-chain.pem, smime-hb.key
./scripts/smime-setup.sh -p cert.p7b -k private.key \
  -w '<passphrase>'

# WHMCS modules
cp -r src/whmcs/modules/* <whmcs>/modules/

./scripts/smime-check.sh /etc/smime
```

## Cần nhớ

- **Ký không phải mã hoá.** Nội dung vẫn đọc được trên đường đi, chỉ là không sửa lén được
- **Mỗi chứng chỉ một địa chỉ.** Thư từ người gửi khác đi ra không có chữ ký
- **HostBill không có giám sát.** Kiểm tra hết hạn ở đó cần thêm cron, xem hướng dẫn
- **Giữ kỹ khoá riêng.** Khoá nằm trong web root thì ai cũng tải được

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](smime-mail-signing-vi.pdf)
