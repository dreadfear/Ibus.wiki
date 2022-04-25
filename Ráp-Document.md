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





## Social network:

`<div class="social-network-wrapper">`
`<div class="social-network-button">`
`<div class="fb-share-button" data-layout="button_count" data-size="small">`
`<a target="_blank" href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fdevelopers.facebook.com%2Fdocs%2Fplugins%2F&amp;src=sdkpreparse" class="fb-xfbml-parse-ignore">`
`Share`
`<xsl:attribute name="data-href">`
`<xsl:value-of select="/NewsDetail/FullUrl"></xsl:value-of>`
`</xsl:attribute>`
`</a>`
`</div>`
`</div>`
`<div class="social-network-button">`
`<div class="fb-like" data-href="https://developers.facebook.com/docs/plugins/" data-width="" data-layout="button" data-action="like" data-size="small" data-show-faces="true" data-share="false"></div>`
`</div>`
`<div class="social-network-button">`
`<div class="fb-save" data-size="small">`
`<xsl:attribute name="data-uri">`
`<xsl:value-of select="/NewsDetail/FullUrl"></xsl:value-of>`
`</xsl:attribute>`
`</div>`
`</div>`
`</div>`


**Twitter Button **
``		<div class="social-network-button">`
								`<a class="twitter-share-button">`
									`<xsl:attribute name="href">`
										`<xsl:value-of select="/NewsDetail/FullUrl"></xsl:value-of>`
									`</xsl:attribute>`
									`Tweet`
								`</a>`
							`</div>``
Ráp Bannner get url thêm vào thẻ a

## Mở validation cho from Wizard
Thêm dòng  này vào user.config
 `<add key="FormWizard:EnableRegexValidation" value="true" />`
Sau đó qua web.config nhấn enter xuống 1 dòng
## CopyRight Code :
`<portal:CopyrightLabel ID="cl1" runat="server" ShowYear="true" BeginYear="2017" />`
## Regex phone

`^[0-9]{10}$`
## Regex Email


`[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}`
## Direct link to sub zone
`http://~/`


## Social with print
`	<div class="social-network-wrapper">
			<div class="social-button twitter"><a href="#">
					<em class="fab fa-twitter"></em>
				</a></div>
			<div class="social-button fb"><a href="#" target='_blank'>
					<xsl:attribute name='href'>
						<xsl:text>https://www.facebook.com/sharer/sharer.php?u=</xsl:text>
						<xsl:value-of select='/NewsDetail/FullUrl'></xsl:value-of>
					</xsl:attribute><em class="fab fa-facebook-f"></em>
				</a></div>
			<div class="social-button print"><a href="javascript:if(window.print)window.print()"><em
						class="mdi mdi-printer "></em></a></div>
		</div>`


## Fancy box XSLT GALLERY
`<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
	xmlns:msxsl="urn:schemas-microsoft-com:xslt" exclude-result-prefixes="msxsl">
	<xsl:output method="html" indent="yes" />
	<xsl:template match="/">

		<section class="dq-structure">
			<div class="container">
				<div class="row">
					<xsl:apply-templates select="/NewsList/News">

					</xsl:apply-templates>
				</div>
			</div>
		</section>
	</xsl:template>
	<xsl:template match="News">
		<div class="col-md-4">
			<div class="image">
				<a class="thumbnail">
					<xsl:attribute name="data-fancybox">
						<xsl:text>news-image-</xsl:text>
						<xsl:value-of disable-output-escaping="yes" select="position()"></xsl:value-of>
					</xsl:attribute>
					<xsl:attribute name="href">
						<xsl:value-of select="ImageUrl"></xsl:value-of>
					</xsl:attribute>
					<xsl:attribute name="Title">
						<xsl:value-of disable-output-escaping="yes" select="Title"></xsl:value-of>
					</xsl:attribute>

					<img>
					<xsl:attribute name="src">
						<xsl:value-of select="ImageUrl"></xsl:value-of>
					</xsl:attribute>
					<xsl:attribute name="alt">
						<xsl:value-of select="Title"></xsl:value-of>
					</xsl:attribute>
					</img>
				</a>
				<xsl:apply-templates select="NewsImages">
					<xsl:with-param select="position()" name="NewsPosition" />
				</xsl:apply-templates>

			</div>
		</div>
	</xsl:template>
	<xsl:template match="NewsImages">
		<xsl:param name="NewsPosition"></xsl:param>
		<xsl:if test="position()>1">
			<a style="display:none;">
				<xsl:attribute name="data-fancybox">
					<xsl:text>news-image-</xsl:text>
					<xsl:value-of disable-output-escaping="yes" select="$NewsPosition"></xsl:value-of>
				</xsl:attribute>
				<xsl:attribute name="href">
					<xsl:value-of select="ImageUrl"></xsl:value-of>
				</xsl:attribute>
				<xsl:attribute name="Title">
					<xsl:value-of disable-output-escaping="yes" select="Title"></xsl:value-of>
				</xsl:attribute>

				<img>
					<xsl:attribute name="src">
						<xsl:value-of select="ImageUrl"></xsl:value-of>
					</xsl:attribute>
					<xsl:attribute name="alt">
						<xsl:value-of select="Title"></xsl:value-of>
					</xsl:attribute>
				</img>
			</a>
		</xsl:if>
	</xsl:template>
</xsl:stylesheet>`


## Fancybox Gallery
	`	<div class="hidden">`
							`<xsl:if test="count(NewsImages)>1">`
								`<xsl:apply-templates select="NewsImages">`
									`<xsl:with-param name="position" select="position()"></xsl:with-param>`
								`</xsl:apply-templates>`
							`</xsl:if>`
						`</div>`


## Get FileName form FileUrl
### Put this at the end

`<xsl:template name="get-file-name">`
`<xsl:param name="input" />`
`<xsl:choose>`
`<xsl:when test="contains($input, '/')">`
`<xsl:call-template name="get-file-name">`
`<xsl:with-param name="input" select="substring-after($input, '/')" />`
`</xsl:call-template>`
`</xsl:when>`
`<xsl:otherwise>`
`<xsl:value-of select="$input" />`
`</xsl:otherwise>`
`</xsl:choose>`
`</xsl:template>`

### Get the value to pass to parameter
`<xsl:variable name="url">`
`<xsl:value-of disable-output-escaping="yes" select="/ProductDetail/FileUrl">`
`</xsl:value-of>`
`</xsl:variable>`
`<xsl:call-template name="get-file-name">`
`<xsl:with-param name="input" select="$url" />`
`</xsl:call-template>`


## Remove captcha
`$(window).bind("load", function () {`
	`$('.rcRefreshImage').html('');`
	`$('.rcRefreshImage').on('click', function () {`
		`$(this).html('')`
	`});`
`});`

##Dealer
 Copy file edit in file js:
`
`
                if (obj.find('option').length == 3) {
                    obj.addClass('hidden');
                    obj.find('option').eq(2).prop('selected', true);
                    $('#ddlCountry').trigger('change');
                    console.log(23123123)
                }`


$('li').html('<address><p class="name">' + v.getAttribute('name') + '</p><p><em class="mdi mdi-map-marker"></em><span>' + v.getAttribute('address') + '</span></p><p><em class="mdi mdi-phone"></em><span> Tel: ' + v.getAttribute('phone') + '</span></p></address></li>').attr('id', "l_" + marker['__gm_id']).attr('data-map', v.getAttribute('des'))
`![](https://imgur.com/AfNINAH)
Edit file fine #list change HTML remember to add #address and #distance to make the button work
## h2
``
## Fancybox in form
`$.fancybox.defaults.parentEl= "form";`
## Fancybox with thumbnail
`	$('[data-fancybox]').fancybox({
		slideShow: {
			autoStart: true
		}
	})`
## Address list Status
`  <div runat="server" visible='<%#Convert.ToBoolean(Eval("IsDefault"))%>'> 
                            <div class="type">
                              <%# CanhCam.Web.AccountUI.AccountHelper.GetIsDefaultText(Convert.ToBoolean(Eval("IsDefault")))%>
                            </div>
                          </div>`
## Graident text
`			background-size: 100%
			background-repeat: repeat
			-webkit-background-clip: text
			-webkit-text-fill-color: transparent 
			-moz-background-clip: text
			-moz-text-fill-color: transparent
			background-image: #9f0000
			background-image: -moz-linear-gradient(left,  #9f0000 7%, #e51c1c 34%, #960000 59%, #e51c1c 86%)
			background-image: -webkit-linear-gradient(left,  #9f0000 7%,#e51c1c 34%,#960000 59%,#e51c1c 86%)
			background-image: linear-gradient(to right,  #9f0000 7%,#e51c1c 34%,#960000 59%,#e51c1c 86%)
`
## Filter with select
### SCript
`	/****************/
	/* Ajax process */
	/****************/
	$("body").on("change", '.ajaxsort', function () {
		ProcessAjax($(this).val());

	});

	$("body").on("click", 'a.ajaxlink', function (e) {
		e.preventDefault();
		/*	
		if uncomment the above line, html5 nonsupported browers won't change the url but will display the ajax content;
		if commented, html5 nonsupported browers will reload the page to the specified link. 
		*/

		ProcessAjax($(this).attr('href'));

		//window.scrollTo(0, 0);
		if ($(this).parent().hasClass('reset_wrap'))
			initSlider();

		return false;
	});

	function ProcessAjax(pageurl) {
		//to get the ajax content and display in div with id 'content'
		$.ajax({
			url: pageurl,
			data: {
				isajax: true
			},
			success: function (data) {
				$('.ajaxresponse').html($(data).find('.ajaxresponse').html());
				$('.ajaxfilterresponse').html($(data).find('.ajaxfilterresponse').html());
				$('.ajaxbrandresponse').html($(data).find('.ajaxbrandresponse').html());
				$('.productpager').remove();
				$(data).find('.productpager').insertAfter($('.ajaxresponse'));
				if ($("body").hasClass("product-display-page")) {
					if ($(".type-sort-wrapper").length) {
						$('.type-sort-wrapper').appendTo('.product-list-wrapper .product-filter-wrap')
					}
				}
			}
		});

		//to change the browser URL to 'pageurl'
		if (pageurl != window.location) {
			window.history.pushState({
				path: pageurl
			}, '', pageurl);
		}
	}
`
### XSLT
`<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
	xmlns:msxsl="urn:schemas-microsoft-com:xslt" exclude-result-prefixes="msxsl">
	<xsl:output method="html" indent="yes" />

	<xsl:template match="/">
		<div class="btn-gap">
			<div class="block-title">
				<xsl:value-of disable-output-escaping="yes" select="/ProductFilter/ZoneTitle"></xsl:value-of>
			</div>
			<div class="project-filter-wrap ajaxfilterresponse">
				<xsl:apply-templates select="/ProductFilter/Group"></xsl:apply-templates>


			</div>
		</div>
	</xsl:template>
	<xsl:template match="Group">
		<div class="project-filter">
			<select class="ajaxsort">
				<option>
					<xsl:attribute name="value">
						<xsl:value-of select="ClearUrl"></xsl:value-of>
					</xsl:attribute>
					<xsl:value-of disable-output-escaping="yes" select="Title"></xsl:value-of>
				</option>
				<xsl:apply-templates select="Option"></xsl:apply-templates>
			</select>
		</div>
	</xsl:template>
	<xsl:template match="Option">
		<option>
			<xsl:if test="IsActive='true'">
				<xsl:attribute name="selected">
					<xsl:text>selected</xsl:text>
				</xsl:attribute>
			</xsl:if>
			<xsl:attribute name="value">
				<xsl:value-of select="Url"></xsl:value-of>
			</xsl:attribute>
			<xsl:value-of select="Title"></xsl:value-of>
		</option>
	</xsl:template>
</xsl:stylesheet>
`
## Next section
`	$(".arrow-down").click(function () {
		var $nextElement = $(this).parent().next();
		// Check if next element actually exists
		if ($nextElement.length) {
			// If yes, update:
			// 1. $currentElement
			// 2. Scroll position
			$('html, body').stop(true).animate({
				scrollTop: $nextElement.offset().top
			}, 600);
		}
		return false;
	});`


`    <add key="UseLegacyCryptoHelper" value="false" />
`
## Fancybox location
`
Fancybox.bind("[data-fancybox]", {
	parentEl: document.forms[0], // Element containing main structure
});

`