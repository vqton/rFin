# P0 - Xac nhan boi canh va bien du an

## 1. Vai tro va muc dich
- San pham rFin la phan mem ke toan danh cho doanh nghiep cung cap dich vu ke toan, quan tri nhieu cong ty khach hang.
- Tai lieu nay la Business Requirements Document (BRD) cho cac nha phat trien, QA, kiem toan noi bo va kiem toan ben ngoai.
- Moi yeu cau phai tach ro diem giua: ke toan; thue; va quan diem quan tri.

## 2. Muc tieu du an
- Ho tro van hanh ke toan cho doanh nghiep va cong ty dich vu ke toan voi khoang 10 khach hang moi nhan vien.
- Mot cong ty khach hang duoc xem la mot tenancy; du lieu phai duoc cach ly hoan toan giua cac tenancy.
- Chuan bi go-live cho ngay 01/01/2028.
- Xay dung tren nen tang on-premise, kich hoat khi Internet gioi han va khong co exposure cong khai vinh vien.

## 3. Pham vi nghiep vu
- Nganh muc tieu: thuong mai va dich vu.
- Owner confirmed 2026-12-04: baseline client companies are engaged in general trading or provision of services. Do not enable Decree 254 Article 9 conditional industry profiles unless a client activity is identified and the profile is approved; those profiles remain conditional, not silently included or excluded.
- Ngoai pham vi: che do kinh doanh sieu nho; ho kinh doanh; ngan hang; bao hiem; chung khoan.
- Khong thu hep lua chon quy dinh cua cong ty theo nam tai chinh va hinh thuc kinh doanh cho den khi duoc nguon phap ly xac nhan.

## 4. Che do ke toan
- Che do mac dinh de lua chon: Thong tu 99/2025 va Thong tu 133/2016.
- Lua chon phai xac dinh theo tung cong ty va tung nam tai chinh.
- Co cau hinh ngay hieu luc; giao dich co ngay giua cac moc thay doi phai xu ly tran giao dich va ngay hach toan rieng tung phan.
- Ngay hieu luc, dieu khoan ap dung va cac he thong gia tri khac se duoc [VERIFY] cho den khi co van ban cung cap.

## 5. Kieu he thong va thong so quan trong
- PRODUCT_NAME: rFin.
- TARGET: {{accounting service firms with many client companies}} - can xac nhan ten va phan tich nhom nguoi dung.
- Deployment: on-premise, limited internet, no permanent public exposure.
- Tenancy: mot cong ty khach hang = mot tenancy; mot nhan vien xu ly khoang 10 cong ty.
- Go-live: 01/01/2028.
- Benchmarks: MISA AMIS; MISA SME; Fast Accounting; Fast Business Online; Bravo ERP; va cac san pham khac neu duoc cung cap.
- Owner confirmed 2026-12-04: rFin integrates with a third-party e-invoice provider and is not itself the regulated service provider under the current scope. Provider identity, contract and technical interface remain [VERIFY].

## 6. Nguyen tac viet yeu cau
- Moi requirement co ID BR-<MODULE>-nnn, cau lenh MUST/SHOULD/COULD, rationale, legal source, priority, acceptance criteria va dependencies.
- Yeu cau nghiep vu chi mo ta cai gi va vi sao; khong mo ta framework hay thiet ke database.
- Acceptance criteria dung Given/When/Then va co so lieu kiem tra.
- Draft va proposal duoc ghi la watch item, khong phai requirement.

## 7. Nguyen tac phap ly
- Chi su dung cac van ban trong baseline va phan phu luc duoc cung cap.
- Moi yeu cau phap ly phai co so van ban, so, dieu, khoan va ngay hieu luc.
- Neu khong the xac nhan tu nguon cung cap: ghi [VERIFY] va neu ro van ban can co de ket thuc.
- Khong duoc danh trich Thong tu 200/2014, Nghi dinh 123/2020, Nghi dinh 70/2025, Nghi dinh 13/2023 la dang hien hanh; chi co the tham chieu lich su/chuyen doi neu can.
- Ty gia, ty le thue, nguong, han, mau bieu va account mapping la cau hinh co ngay hieu luc, khong hard-code.

## 8. Cach phan tich nghiep vu
- Moi truong hop tach Accounting treatment, Tax treatment va Management view.
- Ghi ro temporary difference va permanent difference giua Accounting treatment va Tax treatment.
- But toan duoc trinh bay bang bang: event; debit; credit; amount basis; VAT/CIT effect; source document.

## 9. Dieu kien bat dau P1
- P1 chi duoc viet khi baseline phap ly va cac van ban can thiet da duoc attach hoac duong dan nguon duoc xac minh.
- Cho den luc do, moi yeu cau phap ly su dung [VERIFY], khong duoc dien gia tri hoac account code.

## 10. Tai lieu van ban con thieu
- Baseline phap ly va danh muc van ban da duoc phe duyet cho san pham.
- Thong tu 99/2025 ban hien hanh va phu luc lien quan.
- Thong tu 133/2016 ban hien hanh, ban cong bo dieu chinh va phu luc lien quan.
- Danh sach tai khoan theo ngay hieu luc cho tung che do va phien ban.
- Quy dinh VAT/CIT/hien hanh trong du lieu baseline, bao gom ty le, nguong va ngay ap dung.
- Quy dinh hoa don dien tu, chung tu, chu ky so va luu tru chung tu can xet nghiem trong pham vi.
- Quy dinh ve bao cao ke toan/thue/so sach va mau bieu can su dung.
- Quy tac va lich trinh chuyen doi tu du lieu lich su sang regime moi.
- Danh sach cac quy dinh ket thuc hieu luc chi can su dung cho lich su/chuyen doi.
- Tieu chuan nghiep vu noi bo cua doanh nghiep khach hang va phan quyen.

