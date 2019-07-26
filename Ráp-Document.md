1. ZoneDescription MÔ tả trang


CHUYEN Muc check box xem mobule cấu hình là  issubcatergory


Tạo cấu trúc trang ở trang chủ link tới trang con



	Tao module: cấu trúc trang 
	Tạo FiLE XSLT
	Mở file Settting trong mục ZONe
	<add name=' Tên Cấu trúc trang'>
	
	
File ảnh lỗi 500
	lấy link từ thư mục media  
	/Data/......
	
	
	
	
	Bài viết trang chủ là bài viết đăc biệt




Ráp MEGA Menu  làm như menu thường cấu trúc trang cẩn thận lỗi chính tả và nhớ vào vòng lặp






Tạo bộ lọc tạo file xslt 
tạo thuộc tính sản phẩm 
Chọn trang lạo thuôc kiểu dự liệu 
nếu sử dụng thẻ a là check box 
kiểu lọc cho lọc 1 hay nhiều giá trị
Hiển thị









Tạo custom script đóng thẻ chi tiết sản phẩm


Chọn sửa mẫu danh sách sản phẩm



tạo 1 Custom JavaScript wrapp phần top
tạo 1 Custom JavaScript wrapp phần bottom
	bottom cộng thêm 1 thẻ </div> đóng



Cấu hình custom script và danh sách sản phẩm
-Danh sách sản phẩm
	Cấu hình sản phẩm
		Ẩn nội dung khác ở cột giữa trang chi tiết check +

-Wrapper Top
	Script Url Position
		trong thẻ body
	Vị trí đặt Raw Script
		tại vị trí đặt module
	Thẻ Script bao Raw Script x unchecked
	Nội dung raw Script 
		<div class="col-lg-">
-Wrapper Bottom
	Script Url Position
		trong thẻ body
	Vị trí đặt Raw Script
		tại vị trí đặt module
	Thẻ Script bao Raw Script x unchecked
	Nội dung raw Script 
		Thêm 1 thẻ đóng </div>
	
	




-How to set style for div  in XSLT



`	<xsl:attribute name="style">`
				`<xsl:text disable-output-escaping="yes">`
					`background-color:`
				`</xsl:text>`
				`<xsl:value-of disable-output-escaping="yes" select="Color"></xsl:value-of>`
			`</xsl:attribute>`


# Background image XSLT
thêm vào ngay saou class muốn hiển thị bg

 	<xsl:apply-templates select="/NewsDetail/NewsImages" mode="ImageBG"></xsl:apply-templates>

Loop Get background ImageL:
 
	<xsl:template match="NewsImages" mode="ImageBg">
		<xsl:if test="position()=2">
			<xsl:attribute name="style">
				<xsl:text disable-output-escaping="yes">
					background-image: url(
				</xsl:text>
				<xsl:value-of select="ImageUrl"></xsl:value-of>
				<xsl:text disable-output-escaping="yes">
					);background-repeat: no-repeat;background-size:auto;background-position: right 20%;

				</xsl:text>
			</xsl:attribute>
		</xsl:if>
	</xsl:template>



Subscribe form 
 Resource
Setting key : NewsletterWatermarkTextSetting
control type text box 
false 
500
