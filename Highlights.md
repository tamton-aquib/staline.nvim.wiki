## Highlights

### The `-` in front of sections inverts the color of that section. </li>

Example:
```lua
sections = {
    mid = { 'file_name' }
}
```
will look like: <br />
![highilight_example](https://i.imgur.com/rp0Vei4.png)

now, adding `-` at the beginning:
```lua
sections = {
    mid = { '-file_name' }
}
```
will look like: <br />
![highlight_example2](https://i.imgur.com/mhXa9Ku.png)

---

### If you want a specific highlight for a single section, specify it as a table like { highlight, section } </li>

```lua
sections = {
    mid = { { 'RandomHighlight', '-file_name' } }
}
```

And then later specify this somewhere else:
```lua
vim.cmd('highlight RandomHighlight guifg=#000000 guibg=#ffffff')
```
or provide an already defined highlight like `LspDiagnosticsError`, `Visual`, etc
