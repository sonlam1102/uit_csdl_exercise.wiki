# Cơ sở dữ liệu quản lý bán hàng:
  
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
11. Ngày mua hàng (NGHD) của một khách hàng thành viên sẽ lớn hơn hoặc bằng ngày khách hàng đó đăng ký thành viên (NGDK).   
12. Ngày bán hàng (NGHD) của một nhân viên phải lớn hơn hoặc bằng ngày nhân viên đó vào làm.   
13. Mỗi một hóa đơn phải có ít nhất một chi tiết hóa đơn.   
14. Trị giá của một hóa đơn là tổng thành tiền (số lượng*đơn giá) của các chi tiết thuộc hóa đơn đó.   
15. Doanh số của một khách hàng là tổng trị giá các hóa đơn mà khách hàng thành viên đó đã mua.   

# II. Ngôn ngữ thao tác dữ liệu (Data Manipulation Language):    
1. Nhập dữ liệu cho các quan hệ trên.    
2. Tạo quan hệ SANPHAM1 chứa toàn bộ dữ liệu của quan hệ SANPHAM. Tạo quan hệ KHACHHANG1 chứa toàn bộ dữ liệu của quan hệ KHACHHANG.    
3. Cập nhật giá tăng 5% đối với những sản phẩm do “Thai Lan” sản xuất (cho quan hệ SANPHAM1)    
4. Cập nhật giá giảm 5% đối với những sản phẩm do “Trung Quoc” sản xuất có giá từ 10.000 trở xuống (cho quan hệ SANPHAM1).    
5. Cập nhật giá trị LOAIKH là “Vip” đối với những khách hàng đăng ký thành viên trước ngày 1/1/2007 có doanh số từ 10.000.000 trở lên hoặc khách hàng đăng ký thành viên từ 1/1/2007 trở về sau có doanh số từ 2.000.000 trở lên (cho quan hệ KHACHHANG1).    

# III. Ngôn ngữ truy vấn dữ liệu có cấu trúc:
1. In ra danh sách các sản phẩm (MASP,TENSP) do “Trung Quoc” sản xuất.   
2. In ra danh sách các sản phẩm (MASP, TENSP) có đơn vị tính là “cay”, ”quyen”.   
3. In ra danh sách các sản phẩm (MASP,TENSP) có mã sản phẩm bắt đầu là “B” và kết thúc là “01”.   
4. In ra danh sách các sản phẩm (MASP,TENSP) do “Trung Quốc” sản xuất có giá từ 30.000 đến 40.000.   
5. In ra danh sách các sản phẩm (MASP,TENSP) do “Trung Quoc” hoặc “Thai Lan” sản xuất có giá từ 30.000 đến 40.000.   
6. In ra các số hóa đơn, trị giá hóa đơn bán ra trong ngày 1/1/2007 và ngày 2/1/2007.   
7. In ra các số hóa đơn, trị giá hóa đơn trong tháng 1/2007, sắp xếp theo ngày (tăng dần) và trị giá của hóa đơn (giảm dần).   
8. In ra danh sách các khách hàng (MAKH, HOTEN) đã mua hàng trong ngày 1/1/2007.   
9. In ra số hóa đơn, trị giá các hóa đơn do nhân viên có tên “Nguyen Van B” lập trong ngày 28/10/2006.   
10. In ra danh sách các sản phẩm (MASP,TENSP) được khách hàng có tên “Nguyen Van A” mua trong tháng 10/2006.   
11. Tìm các số hóa đơn đã mua sản phẩm có mã số “BB01” hoặc “BB02”.   
12. Tìm các số hóa đơn đã mua sản phẩm có mã số “BB01” hoặc “BB02”, mỗi sản phẩm mua với số lượng từ 10 đến 20.   
13. Tìm các số hóa đơn mua cùng lúc 2 sản phẩm có mã số “BB01” và “BB02”, mỗi sản phẩm mua với số lượng từ 10 đến 20.   
14. In ra danh sách các sản phẩm (MASP,TENSP) do “Trung Quoc” sản xuất hoặc các sản phẩm được bán ra trong ngày 1/1/2007.   
15. In ra danh sách các sản phẩm (MASP,TENSP) không bán được.   
16. In ra danh sách các sản phẩm (MASP,TENSP) không bán được trong năm 2006.   
17. In ra danh sách các sản phẩm (MASP,TENSP) do “Trung Quoc” sản xuất không bán được trong năm 2006.   
18. Tìm số hóa đơn đã mua tất cả các sản phẩm do Singapore sản xuất. 19. Tìm số hóa đơn trong năm 2006 đã mua ít nhất tất cả các sản phẩm do Singapore     
19. Tìm số hóa đơn trong năm 2006 đã mua ít nhất tất cả các sản phẩm do Singapore sản xuất.   
20. Có bao nhiêu hóa đơn không phải của khách hàng đăng ký thành viên mua?   
21. Có bao nhiêu sản phẩm khác nhau được bán ra trong năm 2006.   
22. Cho biết trị giá hóa đơn cao nhất, thấp nhất là bao nhiêu ?   
23. Trị giá trung bình của tất cả các hóa đơn được bán ra trong năm 2006 là bao nhiêu?   
24. Tính doanh thu bán hàng trong năm 2006.   
25. Tìm số hóa đơn có trị giá cao nhất trong năm 2006.   
26. Tìm họ tên khách hàng đã mua hóa đơn có trị giá cao nhất trong năm 2006.   
27. In ra danh sách 3 khách hàng (MAKH, HOTEN) có doanh số cao nhất.   
28. In ra danh sách các sản phẩm (MASP, TENSP) có giá bán bằng 1 trong 3 mức giá cao nhất.   
29. In ra danh sách các sản phẩm (MASP, TENSP) do “Thai Lan” sản xuất có giá bằng 1 trong 3 mức giá cao nhất (của tất cả các sản phẩm).   
30. In ra danh sách các sản phẩm (MASP, TENSP) do “Trung Quoc” sản xuất có giá bằng 1 trong 3 mức giá cao nhất (của sản phẩm do “Trung Quoc” sản xuất).   
31. * In ra danh sách 3 khách hàng có doanh số cao nhất (sắp xếp theo kiểu xếp hạng).   
32. Tính tổng số sản phẩm do “Trung Quoc” sản xuất.   
33. Tính tổng số sản phẩm của từng nước sản xuất.   
34. Với từng nước sản xuất, tìm giá bán cao nhất, thấp nhất, trung bình của các sản phẩm.   
35. Tính doanh thu bán hàng mỗi ngày.   
36. Tính tổng số lượng của từng sản phẩm bán ra trong tháng 10/2006.   
37. Tính doanh thu bán hàng của từng tháng trong năm 2006.   
38. Tìm hóa đơn có mua ít nhất 4 sản phẩm khác nhau.   
39. Tìm hóa đơn có mua 3 sản phẩm do “Viet Nam” sản xuất (3 sản phẩm khác nhau).   
40. Tìm khách hàng (MAKH, HOTEN) có số lần mua hàng nhiều nhất.   
41. Tháng mấy trong năm 2006, doanh số bán hàng cao nhất ?   
42. Tìm sản phẩm (MASP, TENSP) có tổng số lượng bán ra thấp nhất trong năm 2006.   
43. *Mỗi nước sản xuất, tìm sản phẩm (MASP,TENSP) có giá bán cao nhất.   
44. Tìm nước sản xuất sản xuất ít nhất 3 sản phẩm có giá bán khác nhau.   
45. *Trong 10 khách hàng có doanh số cao nhất, tìm khách hàng có số lần mua hàng nhiều nhất.   

# Cơ sở dữ liệu quản lý giáo vụ   
**HOCVIEN** (_MAHV_, HO, TEN, NGSINH, GIOITINH, NOISINH, MALOP)   
**LOP** (_MALOP_, TENLOP, TRGLOP, SISO, MAGVCN)   
**KHOA** (_MAKHOA_, TENKHOA, NGTLAP, TRGKHOA)   
**MONHOC** (_MAMH_, TENMH, TCLT, TCTH, MAKHOA)  
**DIEUKIEN** (_MAMH, MAMH_TRUOC_)   
**GIAOVIEN** (_MAGV_, HOTEN, HOCVI,HOCHAM,GIOITINH, NGSINH, NGVL,HESO, MUCLUONG, MAKHOA)   
**GIANGDAY** (_MALOP_, MAMH, MAGV, HOCKY, NAM, TUNGAY, DENNGAY)   
**KETQUATHI** (_MAHV, MAMH, LANTHI_, NGTHI, DIEM, KQUA)   
# I. Ngôn ngữ định nghĩa dữ liệu 
1. Tạo quan hệ và khai báo tất cả các ràng buộc khóa chính, khóa ngoại. Thêm vào 3 thuộc tính GHICHU, DIEMTB, XEPLOAI cho quan hệ HOCVIEN.
2. Mã học viên là một chuỗi 5 ký tự, 3 ký tự đầu là mã lớp, 2 ký tự cuối cùng là số thứ tự học viên trong lớp. VD: “K1101”
3. Thuộc tính GIOITINH chỉ có giá trị là “Nam” hoặc “Nu”.
4. Điểm số của một lần thi có giá trị từ 0 đến 10 và cần lưu đến 2 số lẽ (VD: 6.22).
5. Kết quả thi là “Dat” nếu điểm từ 5 đến 10 và “Khong dat” nếu điểm nhỏ hơn 5.
6. Học viên thi một môn tối đa 3 lần.
7. Học kỳ chỉ có giá trị từ 1 đến 3.
8. Học vị của giáo viên chỉ có thể là “CN”, “KS”, “Ths”, ”TS”, ”PTS”.
9. Lớp trưởng của một lớp phải là học viên của lớp đó. 10. Trưởng khoa phải là giáo viên thuộc khoa và có học vị “TS” hoặc “PTS”.
11. Học viên ít nhất là 18 tuổi.   
12. Giảng dạy một môn học ngày bắt đầu (TUNGAY) phải nhỏ hơn ngày kết thúc (DENNGAY).    
13. Giáo viên khi vào làm ít nhất là 22 tuổi.   
14. Tất cả các môn học đều có số tín chỉ lý thuyết và tín chỉ thực hành chênh lệch nhau không quá 3. 15. Học viên chỉ được thi một môn học nào đó khi lớp của học viên đã học xong môn học này.   
16. Mỗi học kỳ của một năm học, một lớp chỉ được học tối đa 3 môn.   
17. Sỉ số của một lớp bằng với số lượng học viên thuộc lớp đó.   
18. Trong quan hệ DIEUKIEN giá trị của thuộc tính MAMH và MAMH_TRUOC trong cùng một bộ không được giống nhau (“A”,”A”) và cũng không tồn tại hai bộ (“A”,”B”) và (“B”,”A”).   
19. Các giáo viên có cùng học vị, học hàm, hệ số lương thì mức lương bằng nhau.   
20. Học viên chỉ được thi lại (lần thi >1) khi điểm của lần thi trước đó dưới 5.   
21. Ngày thi của lần thi sau phải lớn hơn ngày thi của lần thi trước (cùng học viên, cùng môn học).   
22. Học viên chỉ được thi những môn mà lớp của học viên đó đã học xong.   
23. Khi phân công giảng dạy một môn học, phải xét đến thứ tự trước sau giữa các môn học (sau khi học xong những môn học phải học trước mới được học những môn liền sau).   
24. Giáo viên chỉ được phân công dạy những môn thuộc khoa giáo viên đó phụ trách.    

# II. Ngôn ngữ thao tác dữ liệu   
1. Tăng hệ số lương thêm 0.2 cho những giáo viên là trưởng khoa.    
2. Cập nhật giá trị điểm trung bình tất cả các môn học (DIEMTB) của mỗi học viên (tất cả các môn học đều có hệ số 1 và nếu học viên thi một môn nhiều lần, chỉ lấy điểm của lần thi sau cùng).     
3. Cập nhật giá trị cho cột GHICHU là “Cam thi” đối với trường hợp: học viên có một môn bất kỳ thi lần thứ 3 dưới 5 điểm.    
4. Cập nhật giá trị cho cột XEPLOAI trong quan hệ HOCVIEN như sau:   
o Nếu DIEMTB >= 9 thì XEPLOAI =”XS”   
o Nếu 8 >= DIEMTB < 9 thì XEPLOAI = “G”   
o Nếu 6.5 >= DIEMTB < 8 thì XEPLOAI = “K”   
o Nếu 5 >= DIEMTB < 6.5 thì XEPLOAI = “TB”   
o Nếu DIEMTB < 5 thì XEPLOAI = ”Y”    

# III. Ngôn ngữ truy vấn dữ liệu   
1. In ra danh sách (mã học viên, họ tên, ngày sinh, mã lớp) lớp trưởng của các lớp.    
2. In ra bảng điểm khi thi (mã học viên, họ tên , lần thi, điểm số) môn CTRR của lớp “K12”, sắp xếp theo tên, họ học viên.   
3. In ra danh sách những học viên (mã học viên, họ tên) và những môn học mà học viên đó thi lần thứ nhất đã đạt.   
4. In ra danh sách học viên (mã học viên, họ tên) của lớp “K11” thi môn CTRR không đạt (ở lần thi 1).  
5. * Danh sách học viên (mã học viên, họ tên) của lớp “K” thi môn CTRR không đạt (ở tất cả các lần thi).  
6. Tìm tên những môn học mà giáo viên có tên “Tran Tam Thanh” dạy trong học kỳ 1 năm 2006.  
7. Tìm những môn học (mã môn học, tên môn học) mà giáo viên chủ nhiệm lớp “K11” dạy trong học kỳ 1 năm 2006.  
8. Tìm họ tên lớp trưởng của các lớp mà giáo viên có tên “Nguyen To Lan” dạy môn “Co So Du Lieu”.  
9. In ra danh sách những môn học (mã môn học, tên môn học) phải học liền trước môn “Co So Du Lieu”.  
10. Môn “Cau Truc Roi Rac” là môn bắt buộc phải học liền trước những môn học (mã môn học, tên môn học) nào.   
11. Tìm họ tên giáo viên dạy môn CTRR cho cả hai lớp “K11” và “K12” trong cùng học kỳ 1 năm 2006.   
12. Tìm những học viên (mã học viên, họ tên) thi không đạt môn CSDL ở lần thi thứ 1 nhưng chưa thi lại môn này.   
13. Tìm giáo viên (mã giáo viên, họ tên) không được phân công giảng dạy bất kỳ môn học nào.   
14. Tìm giáo viên (mã giáo viên, họ tên) không được phân công giảng dạy bất kỳ môn học nào thuộc khoa giáo viên đó phụ trách.   
15. Tìm họ tên các học viên thuộc lớp “K11” thi một môn bất kỳ quá 3 lần vẫn “Khong dat” hoặc thi lần thứ 2 môn CTRR được 5 điểm.   
16. Tìm họ tên giáo viên dạy môn CTRR cho ít nhất hai lớp trong cùng một học kỳ của một năm học.  
17. Danh sách học viên và điểm thi môn CSDL (chỉ lấy điểm của lần thi sau cùng).  
18. Danh sách học viên và điểm thi môn “Co So Du Lieu” (chỉ lấy điểm cao nhất của các lần thi).  
19. Khoa nào (mã khoa, tên khoa) được thành lập sớm nhất.  
20. Có bao nhiêu giáo viên có học hàm là “GS” hoặc “PGS”.  
21. Thống kê có bao nhiêu giáo viên có học vị là “CN”, “KS”, “Ths”, “TS”, “PTS” trong mỗi khoa.  
22. Mỗi môn học thống kê số lượng học viên theo kết quả (đạt và không đạt).   
23. Tìm giáo viên (mã giáo viên, họ tên) là giáo viên chủ nhiệm của một lớp, đồng thời dạy cho lớp đó ít nhất một môn học.   
24. Tìm họ tên lớp trưởng của lớp có sỉ số cao nhất.   
25. * Tìm họ tên những LOPTRG thi không đạt quá 3 môn (mỗi môn đều thi không đạt ở tất cả các lần thi).   
26. Tìm học viên (mã học viên, họ tên) có số môn đạt điểm 9,10 nhiều nhất.   
27. Trong từng lớp, tìm học viên (mã học viên, họ tên) có số môn đạt điểm 9,10 nhiều nhất.   
28. Trong từng học kỳ của từng năm, mỗi giáo viên phân công dạy bao nhiêu môn học, bao nhiêu lớp.   
29. Trong từng học kỳ của từng năm, tìm giáo viên (mã giáo viên, họ tên) giảng dạy nhiều nhất.   
30. Tìm môn học (mã môn học, tên môn học) có nhiều học viên thi không đạt (ở lần thi thứ 1) nhất.  
31. Tìm học viên (mã học viên, họ tên) thi môn nào cũng đạt (chỉ xét lần thi thứ 1).  
32. * Tìm học viên (mã học viên, họ tên) thi môn nào cũng đạt (chỉ xét lần thi sau cùng).  
33. * Tìm học viên (mã học viên, họ tên) đã thi tất cả các môn đều đạt (chỉ xét lần thi thứ 1).  
34. * Tìm học viên (mã học viên, họ tên) đã thi tất cả các môn đều đạt (chỉ xét lần thi sau cùng).  
35. ** Tìm học viên (mã học viên, họ tên) có điểm thi cao nhất trong từng môn (lấy điểm ở lần thi sau cùng).   
25. * Tìm họ tên những LOPTRG thi không đạt quá 3 môn (mỗi môn đều thi không đạt ở tất cả các lần thi).
26. Tìm học viên (mã học viên, họ tên) có số môn đạt điểm 9,10 nhiều nhất.
27. Trong từng lớp, tìm học viên (mã học viên, họ tên) có số môn đạt điểm 9,10 nhiều nhất.
28. Trong từng học kỳ của từng năm, mỗi giáo viên phân công dạy bao nhiêu môn học, bao nhiêu lớp.
29. Trong từng học kỳ của từng năm, tìm giáo viên (mã giáo