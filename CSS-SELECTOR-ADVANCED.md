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