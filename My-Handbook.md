# Something in my collections
## Overflow current chrome and firefox width
`				.over-flow-scollbar
					height: 500px
					overflow-y: scroll
					scrollbar-width: thin
					scrollbar-color: $main #b2b2b2
					&::-webkit-scrollbar
						background: #b2b2b2
						width: 5px
					&::-webkit-scrollbar-track
						-webkit-box-shadow: inset 0 0 6px #b2b2b2
						background-color: #b2b2b2
					&::-webkit-scrollbar-thumb
						background-color: $main`

## Fancy box close
`button.btn.btn-modal-close(data-fancybox-close='')`
## Select background
`		select
			-webkit-appearance: none
			-moz-appearance: none
			background: url('../img/icon/chevron.png') no-repeat calc(100% - 15px)  #ffffff !important
			background-position: 95% 50%`
## Spotify Background make text readable
`background: linear-gradient(0deg, #00000038 30%, #ffffff44 100%)`