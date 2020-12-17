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
### Sass 
`
.read-more-wrapper
	@apply pt-8
	.content-text
		.row
			display: flex
		img
			&:nth-child(1),
			&:nth-child(2)
				@apply block
		p
			display: none
			@apply mb-2
			&:nth-child(1),
			&:nth-child(2),
			&:nth-child(3)
				@apply block
				
		.btn-view-more
			@apply mt-4

			.text-2
				@apply hidden
			&:hover
				em
					transform: translateX(0)
	
		&.active
			p
				@apply block
		
			.btn-view-more
				span
					&:first-child
						display: none
					&:last-child
						display: block
				.text-1
					@apply hidden
				.text-2
					@apply block
				em
					&:after
						transition: .3s all ease-in-out
						opacity: 0`
### Mock up
`
.read-more-wrapper
	.content-text
		p Lorem ipsum dolor sit amet consectetur adipisicing elit. Et voluptatum modi perferendis debitis cum quas in nesciunt, quod autem aut fugiat id at doloremque sapiente, recusandae optio! Dicta, quae vitae!
		.btn-center
			.btn.btn-view-more
				span.text-1 Read more
				span.text-2 Return
				em.mdi.mdi-chevron-down`
### Javascript
`
function toggleWatchMore() {

	let button = $(".read-more-wrapper .btn-view-more");
	let content = $(".read-more-wrapper .content-text ");
	button.on("click", function () {
		content.toggleClass('active')
	});

}`