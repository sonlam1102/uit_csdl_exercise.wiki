Cơ sở dữ liệu quản lý bán hàng gồm có các quan hệ sau:  
  
**KHACHHANG** (_MAKH_, HOTEN, DCHI, SODT, NGSINH, DOANHSO, NGDK)    
Tân từ: Quan hệ khách hàng sẽ lưu trữ thông tin của khách hàng thành viên gồm có các thuộc tính: mã khách hàng, họ tên, địa chỉ, số điện thoại, ngày sinh, ngày đăng ký và doanh số (tổng trị giá các hóa đơn của khách hàng thành viên này).    

**NHANVIEN**(_MANV_,HOTEN, NGVL, SODT)    
Tân từ: Mỗi nhân viên bán hàng cần ghi nhận họ tên, ngày vào làm, điện thọai liên lạc, mỗi nhân viên phân biệt với nhau bằng mã nhân viên.    

**SANPHAM**(_MASP_,TENSP, DVT, NUOCSX, GIA)
Tân từ: Mỗi sản phẩm có một mã số, một tên gọi, đơn vị tính, nước sản xuất và một giá bán.

**HOADON**(_SOHD_, NGHD, MAKH, MANV, TRIGIA) 
Tân từ: Khi mua hàng, mỗi khách hàng sẽ nhận một hóa đơn tính tiền, trong đó sẽ có số hóa đơn, ngày mua, nhân viên nào bán hàng, trị giá của hóa đơn là bao nhiêu và mã số của khách hàng nếu là khách hàng thành viên.

**CTHD**(_SOHD_,MASP,SL)    
Tân từ: Diễn giải chi tiết trong mỗi hóa đơn gồm có những sản phẩm gì với số lượng là bao nhiêu.
(sơ đồ thể hiện mối quan hệ giữa các bảng)    

# I. Ngôn ngữ định nghĩa dữ liệu (Data Definition Language):  
1. Tạo các quan hệ và khai báo các khóa chính, khóa ngoại của quan hệ.   
2. Thêm vào thuộc tính GHICHU có kiểu dữ liệu varchar(20) cho quan hệ SANPHAM.   
3. Thêm vào thuộc tính LOAIKH có kiểu dữ liệu là tinyint cho quan hệ KHACHHANG.   
4. Sửa kiểu dữ liệu của thuộc tính GHICHU trong quan hệ SANPHAM thành varchar(100).   
5. Xóa thuộc tính GHICHU trong quan hệ SANPHAM.   
6. Làm thế nào để thuộc tính LOAIKH trong quan hệ KHACHHANG có thể lưu các giá trị là: “Vang lai”, “Thuong xuyen”, “Vip”, …   
7. Đơn vị tính của sản phẩm chỉ có thể là (“cay”,”hop”,”cai”,”quyen”,”chuc”)   
8. Giá bán của sản phẩm từ 500 đồng trở lên.   
9. Mỗi lần mua hàng, khách hàng phải mua ít nhất 1 sản phẩm.   
10. Ngày khách hàng đăng ký là khách hàng thành viên phải lớn hơn ngày sinh của người đó.   