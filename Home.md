Welcome to the B13Markup wiki!
# now what?

## syntax 

headings
- `#` number sign 
- space
- anything until end of line

`^#{1,6}[ ].+$`: h1-6

paragraphs
- blank_line
- anything until another blank_line

`^\s*?\n.+?\n\s*$`

code blocks
- `\`\`\`` three backticks
- anything until new_line with three backticks