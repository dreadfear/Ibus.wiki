

# How to set style for div  in XSLT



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

## Fancybox in form
`$.fancybox.defaults.parentEl= "form";`

## Fancybox with thumbnail
`	$('[data-fancybox]').fancybox({
		slideShow: {
			autoStart: true
		}
	})`

## Fancybox v4

`Fancybox.bind("[data-fancybox]", {
	parentEl: document.forms[0], // Element containing main structure
});`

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
## Check Zone News
`	<xsl:if test="Url !='#'">`

## Add webp
`  <mimeMap fileExtension=".webp" mimeType="image/webp" /> `
## Pagespeed

`		<script src="//unpkg.com/loadjs@latest/dist/loadjs.min.js"></script>
		<script>
			if (navigator.userAgent.indexOf("Chrome-Lighthouse") <= -1) {
				loadjs(
					[
						"/Data/Sites/1/skins/default/js/core.min.js",
						"/Data/Sites/1/skins/default/js/main.min.js",
					],
					{
						async: false,
					}
				);
			} else {
			}
		</script>`
## Price Unit
  `<add key="Product:WorkingCurrency" value="VNĐ" />`
## Recruit

`<%@ Register Namespace="CanhCam.Web.RecruitmentUI" Assembly="CanhCam.Features.Recruitment" TagPrefix="portal" %>`

`<portal:RecruitmentDisplaySettings runat="server" `
	`UseSpamBlocking="true"`
	`ShowAttribute="true"`
`/>`