---
chu_de: git-nhanh
cap_nhat: 2026-12-02
---
# Git - Nhánh

## Mô tả

**Tác dụng:** thống nhất có những nhánh nào, thay đổi đi theo chiều nào, nhánh việc đặt tên và sống chết ra sao, dọn nhánh mà không mất commit.

**Dùng khi:** chọn mô hình nhánh cho dự án; bắt đầu một việc; cập nhật nhánh; dọn nhánh. Ai được làm gì trên từng nhánh: [[Git - Bảo vệ nhánh và quyền#Ai được làm gì trên nhánh nào]].

## Quy ước

### Nhánh dài hạn

Chọn **một** mô hình cho dự án (tuỳ chọn *Mô hình nhánh*):

| Mô hình | Nhánh dài hạn | Dùng khi |
|---|---|---|
| A. Một nhánh | `main` | Dự án cá nhân / nhỏ, triển khai liên tục, có cờ tính năng |
| B. Tích hợp + chính | `dev` → `main` | Phát hành theo đợt, một môi trường thử |
| C. Theo môi trường | `dev` → `stg` → `trial` → `main` | Mỗi môi trường một nhánh, triển khai theo nhánh |

| Nhánh | Vai trò | Triển khai tới |
|---|---|---|
| `dev` | Gom việc đã xong, kiểm tra tích hợp | Môi trường dev |
| `stg` | Bản sắp phát hành, kiểm thử nghiệm thu nội bộ | Staging |
| `trial` | Cho khách / người dùng thử (UAT) | Trial |
| `main` | **Production**, nhánh mặc định của repo | Production |

- Chỉ **một** nhánh đóng vai production. Nhóm đã có nhánh `prod` → `prod` là production, ghi rõ trong bản ghi thiết lập; không để `main` và `prod` cùng vai trò.
- Không cần `trial` → bỏ, `stg` → `main`.

### Chiều đi của thay đổi

```
nhánh việc ──PR──► dev ──PR──► stg ──PR──► trial ──PR──► main
                                                          │
hotfix/* ◄──────────── tách từ main ──────────────────────┘
   └──PR──► main ──► đưa ngược về trial, stg, dev
```

- **Một chiều** từ trái sang phải. Không merge nhánh phía phải vào nhánh việc, không tách nhánh việc từ `stg` / `trial` / `main`.
- Đưa lên nhánh kế tiếp bằng PR (ví dụ PR `dev` → `stg`), kiểu merge theo [[Git - Merge và xung đột]].
- **Hotfix** là ngoại lệ duy nhất: tách từ `main`, PR vào `main`, sau đó **đưa ngược** về mọi nhánh dài hạn còn lại (PR `main` → `trial`, `stg`, `dev`), để lần phát hành sau không làm mất bản sửa. Phiên bản và phát hành của hotfix: [[Git - Tag, phiên bản và release]].

### Tên nhánh việc

```
<loại>/<MÃ-TICKET>-<mô-tả-ngắn>
<loại>/<mô-tả-ngắn>              ← khi không có ticket
```

- `<loại>`: dùng **đúng danh sách loại của commit** ([[Git - Commit#Loại commit]]) + `hotfix`. Một danh sách cho cả commit và nhánh.
- Mô tả: chữ thường không dấu, số, gạch ngang; ngắn gọn; cả tên ≤ ~50 ký tự.
- Ví dụ: `feat/SHOP-123-checkout-coupon`, `fix/login-redirect-loop`, `hotfix/SHOP-130-payment-timeout`.
- Regex (dùng cho hook và kiểm tra):

```
^(feat|fix|perf|refactor|test|docs|style|build|ci|chore|revert|hotfix)/([A-Z][A-Z0-9]+-[0-9]+-)?[a-z0-9]+(-[a-z0-9]+)*$
```

Chặn tên sai: trên GitHub bằng ruleset R4 ([[Git - Bảo vệ nhánh và quyền#R4 — Tên nhánh theo mẫu]]); trên máy bằng hook ([[Git - Hook local]]).

### Nhánh việc

- Một việc một nhánh; một nhánh một người (trừ khi thống nhất làm chung).
- Tách từ **nhánh tích hợp mới nhất** (`dev`; mô hình A: `main`), không tách từ nhánh việc khác. Bắt buộc phụ thuộc nhánh khác chưa merge → ghi rõ trong PR, merge nhánh kia trước.
- Sống ngắn: vài giờ đến vài ngày. Việc lớn → chia nhỏ, hoặc merge dần sau cờ tính năng.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Mô hình nhánh | C (theo môi trường) | Dự án nhỏ → A; một môi trường thử → B | Quy ước nhóm |
| Danh sách nhánh dài hạn thật của dự án | Theo mô hình | Bỏ `trial` khi không có môi trường thử cho khách | Quy ước nhóm + GitHub |
| Nhánh đóng vai production | `main` | Nhóm đã dùng `prod` | Quy ước nhóm |
| Tiền tố nhánh việc | Theo loại commit (`feat/`, `fix/`…) | Nhóm đã quen `feature/`, `bugfix/` → giữ của nhóm, sửa regex | Quy ước nhóm |
| Bắt buộc mã ticket trong tên | Không bắt buộc | Nhóm dùng hệ thống ticket cho mọi việc | Quy ước nhóm |
| Định dạng mã ticket | `ABC-123` | Hệ thống khác (ví dụ `#123`) → sửa regex | Quy ước nhóm |
| Cách cập nhật nhánh việc từ nhánh tích hợp | rebase | Nhánh có nhiều người cùng làm → merge | Máy |
| Thời gian sống tối đa của nhánh việc | ~1 tuần | — | Quy ước nhóm |
| Hotfix đưa ngược về nhánh dài hạn bằng | PR `main` → từng nhánh | Nhóm dùng cherry-pick | Quy ước nhóm |
| Dọn nhánh remote cũ chưa merge | Hỏi chủ nhánh sau ~4 tuần | — | GitHub |

Các tuỳ chọn từ *Danh sách nhánh dài hạn thật của dự án* tới *Định dạng mã ticket* phải khớp với ruleset ([[Git - Bảo vệ nhánh và quyền]]) và hook ([[Git - Hook local]]).

## Cách dùng

### Bắt đầu một việc

```bash
git switch dev
git pull
git switch -c feat/SHOP-123-checkout-coupon
# ... làm và commit ...
git push                    # lần đầu tự tạo nhánh trên GitHub (push.autoSetupRemote)
```

Commit theo [[Git - Commit]]; xong thì mở PR theo [[Git - Pull request]].

### Cập nhật nhánh việc từ nhánh tích hợp

Làm khi nhánh tích hợp có thay đổi liên quan, và trước khi nhờ review.

```bash
git fetch origin
git rebase origin/dev                 # nhánh chỉ mình dùng (tuỳ chọn "Cách cập nhật nhánh việc từ nhánh tích hợp")
git push --force-with-lease           # chỉ trên nhánh việc của mình

# hoặc, nhánh có người khác cùng làm:
git merge origin/dev
git push
```

- `--force-with-lease` từ chối ghi đè nếu trên GitHub có commit mình chưa có. **Không bao giờ** dùng `--force` trần, **không bao giờ** force push nhánh dài hạn.
- Gặp xung đột: [[Git - Merge và xung đột]].

### Dọn nhánh

**Nhánh trên GitHub:** đã merge → tự xoá ([[Git - Khởi tạo repo#Cài đặt chung của repo]]). Chưa merge, lâu không đổi (trang Branches → Stale) → hỏi chủ nhánh rồi mới xoá.

**Nhánh local:** xoá an toàn bằng `-d`, git tự từ chối nếu nhánh chưa được merge:

```bash
git fetch --prune
git branch --merged origin/dev      # nhánh đã merge kiểu merge commit / rebase
git branch -d <nhánh>
```

Nhánh **squash merge** thì `-d` luôn từ chối (commit sau squash khác mã), nên phải kiểm trước khi dùng `-D`:

```bash
git branch -vv | grep ': gone]'                       # nhánh mà GitHub đã xoá
gh pr view <nhánh> --json state,headRefOid            # PR của nhánh: trạng thái + commit cuối đã push
git rev-parse <nhánh>                                 # commit cuối ở máy
```

| Kết quả | Làm |
|---|---|
| `state` = `MERGED` và `headRefOid` **trùng** commit ở máy | Mọi commit đã vào PR → `git branch -D <nhánh>` |
| `headRefOid` **khác** commit ở máy | Máy có commit **chưa push** (ví dụ đang sửa thêm sau khi merge) → **không xoá**; push, mở PR mới |
| Không có PR | Hỏi lại, không xoá |

AI không tự chạy `git branch -D`: [[Git - AI và git]].

## Checklist

- [ ] Mô hình nhánh và danh sách nhánh dài hạn đã ghi trong bản ghi thiết lập; khớp target ruleset R1.
- [ ] Nhánh việc tách từ nhánh tích hợp mới nhất, tên khớp regex.
- [ ] Không commit trực tiếp trên nhánh dài hạn ở máy.
- [ ] Hotfix đã đưa ngược về mọi nhánh dài hạn.
- [ ] Trước khi `git branch -D`: đã so `headRefOid` với commit ở máy.

## Bẫy

- Lỡ commit trên `dev` ở máy (push bị chặn) → chuyển commit sang nhánh việc: [[Git - Sửa sai và khôi phục]].
- Tách nhánh từ nhánh việc khác → PR kéo theo commit của nhánh kia, người duyệt rối.
- Nhánh sống vài tuần → xung đột lớn, review khó → chia nhỏ.
- Hotfix chỉ merge vào `main`, quên đưa về `dev` → lần phát hành sau lỗi quay lại.
- Rebase nhánh có người khác đang dùng → lịch sử của họ lệch, mất commit khi họ push.
- Tên nhánh có dấu, khoảng trắng, chữ hoa lẫn lộn → lệnh và công cụ xử lý sai; bị R4 chặn.

## Công cụ

- GitHub CLI: `gh pr view`, `gh pr list --head <nhánh>`.
- Trang Branches của repo: lọc Stale / Merged.

## Nguồn

- [Git — git-branch](https://git-scm.com/docs/git-branch)
- [Git — git-push `--force-with-lease`](https://git-scm.com/docs/git-push#Documentation/git-push.txt---force-with-leaseltrefnamegt)
- [GitHub CLI — gh pr view](https://cli.github.com/manual/gh_pr_view)
