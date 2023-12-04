# Advanced CSS selector with attribute
## Select specific contain value 
 `.class[title~="test"]`
## Select Start with
`[href^="https"]`
## Select End with
`[href$=".pdf"]`
## Max with character
`max-width:8ch`
## Lamp with elipis
`overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;`
## Change color of text when select
`::selection
  background: blue`
## background gradient icon

	`	.fa-gradient

						&:before
							color: transparent
							position: relative
							background-clip: text
							-webkit-background-clip: text
							background-image: linear-gradient(45deg, #405de6, #5851db, #833ab4, #c13584, #e1306c, #fd1d1d)`

## Spotify Background make text readable
`background: linear-gradient(0deg, #00000038 30%, #ffffff44 100%)`
# Trick for Font awesome and Material Design Icon
## Background gradient
`&:before
   display: inline-block
  -webkit-background-clip: text
  -webkit-text-fill-color: transparent`



# Custom scroll bar
`			&::-webkit-scrollbar
				background: #b2b2b2
				width: 10px
			&::-webkit-scrollbar-track
				-webkit-box-shadow: inset 0 0 6px rgba(0,0,0,0.3)
				background-color: #F5F5F5
			&::-webkit-scrollbar-thumb
				background-color: #171e26
				border: 2px solid  #b2b2b2`



# Border Gradient with radius

`	
background-clip: border-box;
background: linear-gradient(white, white) padding-box, linear-gradient(180deg, #00CE78 -19.33%, #009556 140.03%) border-box;
border: 1px solid transparent;
`
# Iframe


`
	a
		@apply overflow-hidden
		display: block
		width: auto
		height: 100% !important
		iframe
			width: 100%
			height: 100%
		@media screen and ( max-width: 1024px)
			height: 400px
		@media screen and ( max-width: 576px)
			height: 300px
			iframe,object,embed
				max-width: 100%
`
# gradient border radius
`	border: 1.5px solid transparent
	background-image: linear-gradient(#ffffff, #ffffff), linear-gradient(to right, green, gold)
	background-origin: border-box
	background-clip: content-box, border-box`
#   gradient border 
`border: 1px solid
border-image-slice: 1
border-image-source: linear-gradient(270deg, #CFA462 1.1%, #FBCB80 52.1%, #FFD087 100%)`
## 3D Flip book
CSS
`
	<link href="https://cdn.jsdelivr.net/npm/@dearhive/dearflip-jquery-flipbook@1.7.3/dflip/css/dflip.min.css" rel="stylesheet" type="text/css">
	<link href="https://cdn.jsdelivr.net/npm/@dearhive/dearflip-jquery-flipbook@1.7.3/dflip/css/themify-icons.min.css" rel="stylesheet" type="text/css">
`
JS
`
<script src="https://cdn.jsdelivr.net/npm/@dearhive/dearflip-jquery-flipbook@1.7.3/dflip/js/dflip.min.js" type="text/javascript"></script>
`
HTML 
`
.wrap(class="_df_book" id="df_manual_book" height="500"   source="./img/pdf-sample.pdf" )
`