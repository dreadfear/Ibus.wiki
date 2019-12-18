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