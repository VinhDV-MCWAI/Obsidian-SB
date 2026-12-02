---
chu_de: git-common-thuat-ngu
cap_nhat: 2026-12-02
---
# Git common - Thuật ngữ

## Mô tả

**Tác dụng:** nghĩa thống nhất của các từ dùng trong mọi file phần git.

**Dùng khi:** gặp từ chưa rõ nghĩa.

| Từ | Nghĩa trong playbook này |
|---|---|
| Nhánh chính | `main`: đại diện cho production, nhánh mặc định của repo |
| Nhánh dài hạn | Nhánh sống lâu, chỉ nhận thay đổi qua PR. Danh sách: [[Git - Nhánh#Nhánh dài hạn]] |
| Nhánh việc | Nhánh ngắn cho một việc, xoá sau khi merge |
| Nhánh đích | Nhánh mà PR sẽ merge vào |
| `origin` | Remote chính trên GitHub |
| Tham chiếu remote | `origin/<nhánh>` trong máy: bản ghi nhánh trên remote ở lần fetch gần nhất, **không phải** nhánh local |
| Luật repo | Ruleset / branch protection trên GitHub: [[Git - Bảo vệ nhánh và quyền]] |
| Required check | Job CI bắt buộc xanh mới merge được: [[Git - Bảo vệ nhánh và quyền#R1 — Bảo vệ nhánh dài hạn]] |
