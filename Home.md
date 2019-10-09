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


NHANVIEN
MANV
HOTEN
DTHOAI
NGVL
NV01
Nguyen Nhu Nhut
0927345678
13/4/2006
NV02
Le Thi Phi Yen
0987567390
21/4/2006
NV03
Nguyen Van B
0997047382
27/4/2006
NV04
Ngo Thanh Tuan
0913758498
24/6/2006
NV05
Nguyen Thi Truc Thanh
0918590387
20/7/2006

