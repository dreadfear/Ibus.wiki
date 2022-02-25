## Remove active when click outside
 Remove when click outside the circle

`const $menu = $(".searchbox");`
`$(document).mouseup(e => {`
	`if (`
		`!$menu.is(e.target) && // if the target of the click isn't the container...`
		`$menu.has(e.target).length === 0`
	`) {`
		`// ... nor a descendant of the container`
		`$menu.removeClass("active");`
	`}`
`});`


## Load js file when body have specific class
`if ($("body").hasClass("news-display")) {
  
	var script = document.createElement('script'); 
			script.src =  
	"/Data/Sites/1/skins/default/js/app.js?v=1.0.0"; 
			document.head.appendChild(script) 
	  }`
## Smooth scroll shit
`  $(document).ready(function () {`
	`//Smooth scroll the whole HTMl`
	`if (window.location.hash) {`
		`var hash = window.location.hash;`
		`let offset = 150;`
		`$('html, body').animate({`
			`scrollTop: $(hash).offset().top - offset`
		`}, 800, 'swing');`
	`}`
`})`

## Fullpage
`
 $('#fullpage').fullpage({
		//Navigation
		licenseKey: 'A3DA879C-B1254377-8A906973-AAE812EA',
		bigSectionsDestination: top,
		menu: '#menu-parallax',
		lockAnchors: false,
		anchors: ['home', 'about','news','partner'],
		navigation: true,
		navigationPosition: 'right',
		navigationTooltips: ['Home', 'About','News','Partner'],
		showActiveTooltip: false,
		slidesNavigation: true,
		slidesNavPosition: 'bottom',

		//Scrolling
		css3: true,
		scrollingSpeed: 700,
		autoScrolling: true,
		fitToSection: true,
		fitToSectionDelay: 1000,
		scrollBar: false,
		easing: 'easeInOutCubic',
		easingcss3: 'ease',
		loopBottom: false,
		loopTop: false,
		loopHorizontal: true,
		continuousVertical: false,
		scrollOverflow: false,
		touchSensitivity: 15,
		normalScrollElementTouchThreshold: 5,

		//Accessibility
		keyboardScrolling: true,
		animateAnchor: true,
		recordHistory: true,

		//Design
		controlArrows: true,
		verticalCentered: true,
		resize: false,
		responsiveWidth: 0,
		responsiveHeight: 0,

		//Custom selectors
		sectionSelector: 'section',
		dragAndMove: true,
		//events
		afterLoad: function(){
			$('.fp-table.active .aos-init').addClass('aos-animate');
		},
	});`
## Disable right click
 `	document.addEventListener("contextmenu", event => event.preventDefault());`
## Read more
`
// //Toggle watch more
function toggleWatchMore() {
	if ($(".read-more-wrapper .content-text").outerHeight() < 400) {
		$('.read-more-wrapper').find('.btn-view-more').remove();
	} else {
		$(".read-more-wrapper .content-text").css({
			"height": "400"
		})

	}
	let button = $(".read-more-wrapper .btn-view-more");
	let content = $(".read-more-wrapper .content-text ");

	button.on("click", function () {
		content.toggleClass('active')
	});

}
`