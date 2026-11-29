# 14 — Trang chủ howlslab.com (2026-11-29)

**Cập nhật lần cuối:** 2026-11-29 (Asia/Saigon, UTC+7)
**Mục đích:** Ghi một quyết định đã kiểm chứng về homepage `howlslab.com`. Bản cập nhật riêng, không recap lại từ tháng 10.

---

## 1. Repo

- Portfolio / showcase: [PNCTriet/howlslab-site](https://github.com/PNCTriet/howlslab-site).
- Live: https://howlslab.com (`www.howlslab.com` redirect 308 về apex). Vercel project `howlslab-site`, team `howlstudios-projects`. Đã kiểm domain production trên Vercel ngày 2026-11-29.

## 2. Homepage từ 2026-10-07

- [PR #2](https://github.com/PNCTriet/howlslab-site/pull/2) merge ngày 2026-10-07, merge commit `28d24b6`. Từ đó `/` là landing Fitting Lab.
- Bản nháp homepage cũ giữ tại `/demo`, `/demo/grid`, `/demo/dock`. `/demo` là trang tổng hợp sản phẩm, tiêu đề **Những sản phẩm đã làm ra.**
- Kiểm live 2026-11-29: https://howlslab.com vẫn là Fitting Lab; `/demo`, `/demo/grid`, `/demo/dock` còn nội dung; `/fitting-lab` trả 404.

## 3. Quyết định 2026-11-29 và PR đang chờ

- **Chưa xác minh độc lập:** brief giao việc ngày 2026-11-29 ghi rằng anh Triết yêu cầu đưa trang tổng hợp sản phẩm trở lại làm homepage. Không thấy transcript chat riêng ngoài brief đó.
- Đã kiểm trên GitHub: [PR #5](https://github.com/PNCTriet/howlslab-site/pull/5), nhánh `howlslab/portfolio-homepage`, commit `7636f20` (2026-11-29T09:37:45Z). PR đang mở, chưa merge.
- Theo commit và mô tả PR: `/` dùng lại trang tổng hợp sản phẩm; Fitting Lab chuyển sang `/fitting-lab`; `/demo`, `/demo/grid`, `/demo/dock` giữ nguyên.
- Trạng thái: chờ anh Triết duyệt merge vào `main`. Production https://howlslab.com vẫn hiện Fitting Lab cho đến khi merge đó.

## 4. Quy tắc đang áp dụng

- Không merge và không push vào `main` nếu chưa có lệnh duyệt rõ của anh Triết. Quy tắc này đã có trong `13-cap-nhat-2026-10-27.md` và README; PR #5 cũng ghi chờ duyệt trước khi merge.
