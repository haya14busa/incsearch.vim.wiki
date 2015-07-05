Module extensions
-----------------
- https://github.com/haya14busa/incsearch-easymotion.vim

Converter extensions
--------------------
- https://github.com/haya14busa/incsearch-fuzzy.vim
- https://github.com/haya14busa/incsearch-migemo.vim

Example of composing extensions
-------------------------------

### incsearch-easymotion x incsearch-fuzzy

```vim
" incsearch.vim x fuzzy x vim-easymotion

function! s:config_easyfuzzymotion(...) abort
  return extend(copy({
  \   'converters': [incsearch#config#fuzzy#converter()],
  \   'modules': [incsearch#config#easymotion#module()],
  \   'keymap': {"\<CR>": '<Over>(easymotion)'},
  \   'is_expr': 0,
  \   'is_stay': 1
  \ }), get(a:, 1, {}))
endfunction

noremap <silent><expr> <Space>/ incsearch#go(<SID>config_easyfuzzymotion())
```
